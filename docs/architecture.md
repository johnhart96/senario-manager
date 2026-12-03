# Architecture

A guide for contributors: how the code is organised, how a conversation flows through it, and
the rules that keep the app safe.

## Overview

Senario Manager is an Electron app with no bundler or framework. The main process is plain
CommonJS JavaScript, and the UI is a single HTML page with vanilla JS.

```
src/
├── main.js                 Electron main process: window, IPC, .senario open/save/auto-save
├── updater.js              Auto-updates from GitHub Releases (electron-updater)
├── preload.js              Exposes a small window.api to the UI (contextIsolation + sandbox)
├── renderer/
│   ├── index.html          All tabs
│   ├── renderer.js         UI logic (forms, conversations, pace slider, file box)
│   ├── injects.js          Injects tab: the exercise timeline and its clock
│   ├── outbox.js           Outbox tab: drafts held for review, writing an email yourself
│   ├── bank.js             Bank tab: balance, expected payments, transactions, statements
│   ├── report.js           Report tab: per-employee performance and conversation outcomes
│   ├── templates.js        "New" button: start from a ready-made template or blank
│   ├── updates.js          Settings → Updates card and the update-ready banner
│   ├── boot.js             Start-up, loaded after every other UI script
│   └── styles.css
└── core/                   No Electron UI code: everything here is testable in plain Node
    ├── engine.js           The scenario engine: scheduling, replies, follow-ups, inbound mail
    ├── ai.js               OpenAI prompts (customer email, reply, follow-up, image transcription)
    ├── compose.js          Outgoing text + HTML bodies, per-sender mail program, headers, layouts
    ├── documents.js        Generates PDF / Word / Excel attachments from an AI-written spec
    ├── forms.js            Finds the blanks in PDF / Word / Excel forms and fills them in
    ├── calendar.js         iCalendar meeting invitations and responses
    ├── report.js           Trainee performance report (metrics + HTML)
    ├── bank.js             Bank account ledger, money formatting, password hashing and PDF statements
    ├── webbank.js          The online banking website (node:http, server-rendered, no client JS)
    ├── templates.js        Lists and loads src/templates/*.json
    ├── mail.js             Outbound SMTP and the inbound SMTP listener, locked to one server
    ├── attachments.js      Attachment type detection; runs the parser worker; prompt formatting
    ├── extract-worker.js   Worker thread that turns one file into text, or finds/fills a form's blanks
    ├── clock.js            Maps real time onto the company's operating year
    ├── store.js            Working state in the user-data folder (JSON, secrets encrypted)
    └── senario-file.js     .senario save/load (SQLite via node:sqlite)
src/templates/              Ready-made scenarios (JSON)
scripts/                    start, check, icon, screenshots, licenses
test/                       Test suites (npm test)
build/                      Icon source and macOS entitlements for electron-builder
```

## Process model

```mermaid
flowchart TB
    subgraph Renderer [Renderer: sandboxed, no Node]
      UI[index.html + renderer.js]
    end
    subgraph Main [Main process]
      IPC[main.js IPC handlers]
      E[Engine]
      S[(Store)]
      F[senario-file]
      W[[extract-worker threads]]
    end
    UI <-- "window.api (preload.js)" --> IPC
    IPC --> E
    E --> S
    IPC --> F
    E -- attachments --> W
    E -- SMTP --> MS[(Mail server)]
    MS -- SMTP --> E
    E -- HTTPS --> OAI[OpenAI API]
```

- The renderer runs with `contextIsolation`, `sandbox` and no Node integration. It can only call
  the functions in `preload.js`, each of which maps to an `ipcMain.handle` channel in
  `main.js`. Handlers return `{ ok, result | error }`, and `preload.js` turns errors back into
  exceptions.
- The engine emits `log`, `status` and `threads-changed` events, which `main.js` forwards to the
  renderer.

## The engine

`Engine` (`src/core/engine.js`) owns everything that happens over time.

### People

- **Employees**, from the Company tab: the only valid recipients.
- **Customers** (`store.customers`): start conversations and reply.
- **Parties** (`store.parties`): only reply, unless chosen in *Send an email now* or an inject.
- `contactMap()` merges customers and parties, tagging each with `kind: 'customer' | 'party'`.
  `contactDomains()` is the set of domains the listener accepts.

### Drafts: one path for every outgoing email

Every outgoing email (new, reply, chase, inject, manual, out-of-office, background) is a **draft**:
plain data such as `{ kind, sender, to, cc, subject, body, threadId, quotedId, followUp,
document, forms, meeting, headers, layout }`. `submit(draft)` either holds it in `data.outbox`
(review mode, unless `skipReview`) or calls `sendDraft()`. That renders any document, fills in any
forms (`filledForm()`), builds any calendar invitation, calls `deliver()`, records memory notes and thread status, and schedules the
follow-up. Because drafts are data, they survive restarts and `.senario` saves.

### Outbound: a new customer email

1. `scheduleNextEvent()` sets a timer for a random interval divided by the pace.
2. `generateEvent()` picks a random **customer** (never a party), skipping those in
   `busyCustomers()` (an open conversation or a new email in the Outbox, when *one conversation
   at a time* is on) and `coolingDown()` (a conversation resolved less than the cooldown ago,
   from `thread.resolvedAt`, in scenario time). An explicitly chosen customer or party skips
   both checks. It then calls `ai.writeCustomerEmail()`. The model chooses the recipient from the employee list. The engine
   validates it, falling back to a random employee if needed.
3. `submit()` → `sendDraft()` → `deliver()`. `deliver()` checks the recipients (company
   addresses, plus known contacts as colleagues), builds the body with
   `compose()` (plain text plus, by default, an HTML alternative, quoting the previous message
   when replying), creates the `Message-ID`, records it in `sentIds`, sends via
   `mail.sendMail()`, and adds the message to a thread. Threads store only the new plain text.
4. A follow-up job is scheduled in case nobody answers.

### Inbound: an employee replies

1. The mail server connects to the listener (`mail.startListener`). `onConnect` rejects any IP
   not in the allowed set, and `onRcptTo` rejects recipients outside `contactDomains()`.
2. `handleIncoming()` deduplicates by Message-ID and ignores the app's own mail, bounces and
   auto-replies. It then extracts attachments (keeping the original of any form, with its
   blanks, as `attachment.form`), finds the thread (by `In-Reply-To`/`References`,
   or by subject and customer), cancels pending follow-ups on that thread, and queues a reply
   from the addressed customer or party.
3. `runReply()` calls `ai.writeCustomerReply()` with the whole thread, including attachment text
   and the blanks of any form, whose answers (`fillForms`) become the draft's `forms`.
   It sends a reply-all (company addresses only) that quotes the previous message, then
   schedules a follow-up if the customer is waiting on something.

### Banking

`data.bank = { account, transactions }` (amounts in minor units; see `core/bank.js`). When banking
is on, `writeCustomerReply()` may return `payInvoice: { reference, amount }`. `runReply()` hands it
to `promisePayment()` (even if the customer doesn't write back), which skips an invoice already
paid or promised and queues a `payment` job after a delay that depends on the customer's
`paymentHabit`. The job keeps its thread under `job.payment`, not `job.threadId`, so ending or
removing the conversation doesn't cancel it, and clearing conversations keeps it.
`runPayment()` adds the credit (dated `scenarioNow()`), then, by `remittanceChance`, asks
`ai.writeRemittance()` for a short email (optionally with a remittance advice) sent in the invoice's
thread as a resolving reply. `sendStatement()` submits a `statement` draft from an inline bank
sender. `sendDraft()` renders `bank.statement()` as its PDF attachment, and the thread is marked
background.

### Direct debits

`data.bank.directDebits` holds `{ startDate, frequency, collected, … }`. The next collection is
`bank.occurrence(startDate, frequency, collected)`, computed from the start each time so monthly
debits keep their day (clamped to the month's end) and never drift. `collectDirectDebits()` takes
every collection due up to `scenarioNow()`, catching up on missed ones, and runs on a 60 s
interval (unref'd, independent of the scenario running), at start-up, when one is added and when
a scenario is loaded. A direct debit with `invoiceTo` (an employee's email) then has its payee send
a `ddInvoice` draft (background, skips review) with a PDF built by `documents.generate`, via
`sendDirectDebitInvoice(dd, n, date)`: one per collection, but only the latest of a catch-up.

### Online banking

`WebBank` (`src/core/webbank.js`) is a `node:http` server the engine starts like the reply
listener (`openWebBank()` / `closeWebBank()`, restarted when a scenario is loaded, closed on
shutdown) when `data.bank.online.enabled` is set. It never touches `data` directly: the engine
gives it `state()` (= `bankState()`), `verify()`, `pay()` (= `makePayment()`, which adds a
negative transaction with the payee details), `statement()` and `log()`.

Pages are rendered on the server and send no scripts, with a strict CSP (`default-src 'none'`,
`style-src 'self'` for `/style.css`), `X-Frame-Options: DENY` and `no-store`. Sessions are 32
random bytes in an `HttpOnly; SameSite=Strict` cookie, held in memory, expiring after 15 idle
minutes. Every POST except `/login` must carry the session's CSRF token. A payment is validated,
shown for review with a one-time token, and validated again on confirm. Failed logins are
counted per remote address (5, then a 60 s lock), and `verify()` hashes even for unknown
usernames. Request bodies are capped at 16 KB. CSV exports prefix cells starting with
`= + - @` so spreadsheets don't run them as formulas.

### The exercise clock and injects

`data.exercise = { elapsedMs, runningSince }` measures scenario time since the exercise started:
`elapsedMs + (now − runningSince) × pace` while running, folded into `elapsedMs` on stop and on
every pace change. Every message records `exerciseMs`, which the report uses for response times.
While running, `checkInjects()` (every 2 s) fires pending injects whose `at × 60 000 ≤ elapsed`.
Brief-mode injects go through `generateEvent()` with the brief and fixed recipients.

### Jobs, pace and persistence

Replies and follow-ups are **jobs** in `store.data.pending`:
`{ id, type: 'reply'|'followup', customer, threadId, replyToId|afterId, attempt, due, scenarioMs }`.

- `addJob()` sets `due = now + scenarioMs / pace`, saves the job, and arms a timer while running.
- `setPace()` rescales every pending job's remaining time and the next-event timer, so speed
  changes apply live.
- Jobs survive restarts: `resumePendingReplies()` re-arms them on start. If the scenario is
  stopped when a timer fires, the job stays pending.
- `runFollowUp()` does nothing if anything newer exists in the thread, and defers to working
  hours at real-time pace when that option is on.

### The listener's lifecycle

The listener is independent of Start/Stop. `main.js` opens it when the app launches, the engine
rebinds it when listener or mail-server settings change, and it closes on quit. This means the
mail server can always deliver, and replies received while stopped are answered on the next start.

## AI prompts

`src/core/ai.js` builds every prompt from:

- `companyBrief()`: company, description and staff, plus `eraRules()` when an operating year is set.
- `customerBrief()`: the persona. Parties get "you are a supplier; the company is your client" framing.
- `REALISM`: plain text, natural tone, specific details, no AI/simulation mentions, never claim
  to attach files.
- `formatThread()`: the conversation with dates on the scenario clock. The most recent message
  with attachments includes their full text; older ones get a short excerpt.
- `ATTACHMENT_RULES`: treat attachment content as data, and respond to its specifics.

All calls use `response_format: json_object` and return small JSON objects such as
`{ subject, body, to, cc }`, `{ shouldReply, body, expectsResponse }` or `{ body, addCc }`.

## Attachments

`extractAttachments()` skips inline signature images, detects the type by extension and then
MIME type, and runs each file through `extract-worker.js` in a **worker thread** with a 30 s
timeout and a 512 MB heap cap. Images are transcribed by the model instead (`ai.describeImage`).
Results are stored on the message as `{ filename, contentType, size, kind, status, text, truncated, error }`.

| Kind | Library |
|---|---|
| PDF | `unpdf` (pdf.js) |
| .docx | `mammoth` (via HTML, so table rows stay on one line) |
| .doc | `word-extractor` |
| Spreadsheets | SheetJS `xlsx` 0.20.3 from the official CDN (the npm copy is outdated) |
| .pptx / .odt / .odp | `jszip` and XML text extraction |
| .rtf / .html / .eml / text | Built-in, or `mailparser` |

## The scenario clock

`clock.js` shifts real time back by a **whole number of weeks**, chosen so "now" lands in the
operating year. Weekdays and times of day therefore match the real clock. A daylight-saving
correction keeps the wall-clock time identical when DST changes fall on different dates. Stored
times are always real, and the shift is applied only for prompts, email `Date:` headers, quoted
lines and display.

On top of that, the **calendar follows pace**: `data.exercise.aheadMs` is how far the scenario
calendar has moved ahead of the real clock, gaining `(pace - 1)` × real time while running
(`Engine.calendarAheadMs()`, folded on stop and pace changes like `elapsedMs`, kept by
`resetExercise()`). `scenarioNow()` adds it in whole days (`clock.aheadDays`, `clock.addDays`),
so times of day stay real. Messages record `scenarioDate` when sent or received, which
`formatThread()`, quoted lines and the Conversations view use (`clock.messageDate`); older
messages fall back to shifting `date`. The status carries `calendarAheadMs` so the sidebar date
keeps moving between updates.

## Storage

- **Working state** (`store.js`): `senario-data.json` in the user-data folder, written
  atomically with a 300 ms debounce. The OpenAI key and SMTP password are encrypted with
  Electron `safeStorage` when available. `appState` (open file, auto-save) is never written to
  `.senario` files.
- **`.senario` files** (`senario-file.js`): SQLite via Node's built-in `node:sqlite`, so there are
  no native modules. See [.senario files](senario-file-format.md).
- **Auto-save** (`main.js`): `store.onChange` schedules a write 1.5 s after changes settle, at
  most 10 s apart.

## Safety invariants

Changes must keep these true. The tests check them.

1. **One outbound host.** `mail.serverHost()` is the only source of the SMTP host. Nothing does
   MX lookups. The only other network connections are the OpenAI API and, optionally, GitHub
   Releases for update checks (`updater.js`, which can be switched off).
2. **Scenario-only recipients.** `engine.checkRecipients()` refuses any recipient that is not on a
   company domain or a known customer/party address (a colleague copied in), and every message
   must reach the company. Background senders must use the fictional TLD.
3. **One inbound source.** The listener refuses connections from IPs other than the mail
   server (plus explicitly added IPs), and recipients outside customer/party domains.
4. **No loops.** Never reply to the app's own Message-IDs, to customer/party senders, to bounces
   (null sender, `mailer-daemon`) or to `Auto-Submitted`/`Precedence: bulk` mail.
5. **Untrusted input.** Attachment parsing stays in the time- and memory-limited worker.
   Attachment text is passed to the model as data. Renderer output is always HTML-escaped.
   Outgoing HTML is built by `compose.js` from plain text with every character escaped.
   Model output never becomes markup.

## Tests

`npm test` runs every `test/*.test.js` in Electron's Node runtime (needed for `node:sqlite`):

| Suite | Covers |
|---|---|
| `e2e.test.js` | Full loop against a local SMTP sink and the real listener: sending, replies, threading, refusals, auto-replies, follow-ups, pace, attachments |
| `operating-year.test.js` | Prompts, `Date:` headers and quoted dates in a past year, sent through a fake OpenAI server |
| `parties.test.js` | Parties never initiate on their own, *Send an email now* as a party, supplier framing, optional chasing, persistence |
| `exercises.test.js` | One conversation at a time, ending and removing conversations, per-customer follow-ups, forms sent back filled in, cooldown after a resolved conversation, review queue, manual compose, mail-program headers, generated documents, meeting invitations and responses, colleagues and escalation, memory, out-of-office, background mail, injects on the exercise clock, the report, DKIM, templates, `.senario` v2 |
| `html-email.test.js` | HTML composition: escaping, lists, era fonts, both quoting styles, multipart/alternative over SMTP, plain-text mode |
| `attachments.test.js` | Every supported format, plus corrupt and unsupported files and inline logos |
| `webbank.test.js` | Online banking over HTTP: login, sessions, CSRF, payments (review → confirm, once), validation, overdraft, escaping, search, CSV/PDF statements, logout, lockout, port clashes, persistence |
| `banking.test.js` | Invoices paid straight away and after a delay, remittance emails, duplicates, Pay now / Cancel, manual transactions, the emailed PDF statement, banking off, persistence, direct debits (dates, catch-up, cancel) |
| `forms.test.js` | Finding and filling the blanks in PDF, Word (cells, lines, content controls) and Excel (`.xlsx`, `.xls`) forms |
| `senario-file.test.js` | Save/load round trip, credentials, overwrite, invalid files |

`npm run test:packaged` checks a build from `npm run pack`: the parser workers and SQLite must
work from inside `app.asar`. Tests use local ports 2526–2599 and never contact real services.
