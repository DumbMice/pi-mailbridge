# Changelog

## 0.3.3 — 2026-11-30

The README records the compatibility check of Mailbridge `0.3.2` with pi `1.6.1` and distinguishes their Node.js requirements. No runtime code or dependency requirements changed.

## 0.3.2 — 2026-11-19

The README now walks through connecting a mailbox and replying to your first notification. Settings and commands, the optional session starter, and troubleshooting have separate guides. No runtime behaviour or configuration defaults changed.

## 0.3.1 — 2026-11-19

### A referenced SVG can be inlined

`![](diagram.svg)` used to be reported as "not attached, not an image": SVG has no magic-byte signature, so
the sniffing refused it. It is now recognised by its root element and inlined as a cid image with
`image/svg+xml`, controlled by `notify.inlineSvg` (default true). Whether it displays depends on CID-SVG
support: Gmail rasterises it and Outlook desktop 2007-2019 renders nothing. Setting it to false drops the
reference with a note; link the file instead to attach it. The root element is tokenized quote-aware, so a
`>` inside an attribute or a name like `svgé` cannot be mistaken for an SVG. XML strictness applies: quoted
values, whitespace between attributes, unique names, XML whitespace only, no raw `<` or bare `&` in a value,
and no reserved `xml` prefix. Only a simple shape is inlined: no doctype at all, no processing instruction
other than a UTF-8 XML declaration, and at most one declaration. A DTD-bearing SVG (Illustrator writes one) is
attached rather than inlined; linking it still delivers it. Inbound SVG is unchanged: a reply's SVG is still delivered as a file on disk.

### An SVG reference is sent as a PNG when it can be

Mobile Outlook and most Android galleries render no SVG, so a cid SVG arrived as a broken image. With
`notify.rasteriseSvg` (default true) the referenced file is converted to PNG first, using `rsvg-convert`,
ImageMagick `convert` or `inkscape` when one is on `PATH`; without a converter the SVG is inlined as before.
`PI_MAILBRIDGE_SVG_RASTERISER=0` or the config switch turns it off. A plain link still attaches the SVG as a
file, which is the reliable route when a client cannot display either form.

## 0.3.0 — 2026-11-19

### Start a session by mail

An optional, separate process — `pi-mailbridge starter run` — watches a channel (by default the mailbox the
bridge already watches, subject `[pi-start] …`) and starts a **detached pi session in tmux**. `cwd`,
`model`, `thinking`, `name` and the first prompt come from the mail; the prompt defaults to `hi`. `stop:`
and `list:` are the same channel. A request normally gets one reply — started or refused — subject to the
hourly confirmation budget and to SMTP. A *started* result that fails to send stays owed and is retried on a
later scan; a refusal or a command reply that the budget swallows is not retried.

The parts that make this safe rather than alarming: a session's cwd must be **inside** a configured root
(realpath, hidden segments refused); the prompt never travels in argv (pi would parse `--continue`, read
`@file`, or dispatch `/cmd`) but in a per-request `0600` file read by a shipped bootstrap extension; the
session identity is reserved in a durable journal **before** the spawn, so a crash adopts or refuses rather
than double-starting; `stop` kills by immutable tmux session id; and unauthenticated mail gets no reply at
all. Optional stage B runs one isolated, read-only pi to fill a missing `cwd`, and its answer is validated
like a human's.

### Changed (behaviour that can affect an existing install)

- **A stale `daemon.lock` is no longer stolen.** A lock left by a `SIGKILL`ed process used to be taken over
  by atomic rename; it is now reported, and an operator removes the file after confirming the pid is gone
  (`pi-mailbridge starter locks` prints the path and holder and removes nothing). Renaming another process's
  lock cannot be made race-free in user space, and the takeover could let two processes both believe they
  held it. **Migration:** after an unclean daemon kill, remove `<state>/pi-mailbridge/daemon.lock` once.
- **`security.requireDmarcPass` and `security.allowSelfReplies` must be real booleans.** `null`, `0`, `""`
  and the truthy string `"false"` used to survive resolution — `0` disabled DMARC, and `"false"` *enabled*
  self-replies. Malformed values now resolve to the safe default (`true` / `false`) and add a warning naming
  the key. **Migration:** write `true`/`false`, and re-run `starter check` (or the daemon) to see the warning.
- **`starter check` prints one extra line** after its result: that it is an offline configuration check and
  does not log in, pointing at `--smoke` for credentials. "check: ok" with a wrong authorisation code was
  read as success; the exit status is unchanged.
- **`list-sessions` parsing no longer loses session names.** The old format asked tmux for
  `#{session_id}\t#{session_name}`, but tmux does not emit a tab there — it renders the separator as `_` on
  tmux 3.3 (a literal `\t` in the format comes back as the two characters `\` `t`). Either way the parser,
  which split on a tab, produced an id like `$0_probe one` with an **empty name**; the sweep then failed to
  match a running session and marked it ended. The separator is now a literal space, split at the first one
  so a name containing spaces survives.
- **An ignored mail is logged with its reason** (`ignored uid N: …`, including `unauthenticated:self` and
  `dmarc-missing`). These paths stay silent on the wire — no reply is sent — but a gate nobody can observe is
  a gate nobody can debug.

### DMARC pinning no longer needs a human to read headers

`security.trustedAuthservId` is the receiving provider's own `authserv-id`, and it exists only in a
delivered message - so asking a person to copy it out of an `Authentication-Results` header was the
weakest link in the gate. `pi-mailbridge --smoke` (and `/mailbridge smoke`) now reads it from the copy
of the mail it just sent itself - the one place the value is observable and is the provider's work
rather than a sender's - and writes it once, when the field is unset and DMARC is required. An
explicit pin is never overwritten.

## 0.2.2 — 2026-11-17

### Tab completion could rewrite the command

- **`/mailbridge on` + Tab, after a dash, pasted `/mailbridge --all`** - a different command, which then
  parsed as `help`. pi replaces the whole argument with a completion's value, so a completion has to
  return the whole argument and not just the fragment. `on -`, `on --` and `on -a` now offer
  `on --all`; a bare `on` still offers `on`, and nothing is offered before the dash, so a habitual Tab
  cannot change a session command into a machine-wide one. A test now asserts that no completion can
  change which subcommand runs.

### A dropped attachment reached nobody

- **"Here is the screen recording" plus a `.mov`** arrived as the sentence, with nothing attached and no
  indication that anything was lost: the drop note only existed for replies with no text at all. The
  note now rides in the body whenever something was delivered, including a textless reply whose only
  surviving part was an image.
- **An attachment drop is a partial loss, not a refusal** - one predicate now classifies reasons for the
  panel, the docs guard and the troubleshooting table alike, and `pending-full` is no longer counted in
  `rejected` (the panel printed `rejected 1` beside `rejections: none`).

### A renumbering on a live connection was invisible

- **`UIDVALIDITY` was compared only on connect**, so a provider that renumbered a folder without
  dropping the session left a stale high-water cursor that filtered out every message - `examined 0` for
  ever, with the reset machinery sitting unused one level up. The check now runs on every scan, through
  a seam that a test can drive, and a scan that drops queued records from an old UID space says so even
  when it saw no mail.

### Documentation

- The inbound document list names every type the code accepts (SVG, HEIC/HEIF were missing, and a test
  now derives the list from the code); `setup`'s discovery claim is qualified for domains the autoconfig
  database does not know; `/ack`'s order is written as it runs; `html.ts` is described as the HTML part
  of `multipart/alternative` rather than as folding the quote; `send_budget` and `expired` are marked as
  never appearing under `rejections:`; the MAPPING sample matches the shipped description; UIDVALIDITY
  is documented as checked on every scan, not every connect.

## 0.2.1 — 2026-11-17

### Storage faults stopped costing mail, and one of them cost a notification

- **A queue file that could not be read was treated as corrupt.** Every store renamed the file aside and
  returned an empty state for *any* error, not only a parse failure - so a transient `EACCES`/`EMFILE`
  on `pending.json` discarded a queue whose replies the cursor had already passed, and an unreadable
  `uid-cursor.json` reset the cursor to UID 1. Only unparsable content takes the recovery path now;
  anything else is reported, and the scan stops with the cursor where it was.
- **A thread-store fault stopped the notification.** The send path looked up the thread and recorded
  its id before sending, unguarded, so a fault in that file turned the one mail that says "the agent is
  waiting" into a 500 and nothing was sent. Threading is an optimisation: it is logged and skipped.
- **`/ack` reported failure for an ack that had succeeded**, when the journal could not be written
  afterwards - and skipped releasing the session's decision slot, which then refused every later
  `request_decision` for 24 hours. The journal write is logged; the slot is released.
- **`/health` answered 500 when the queue could not be read**, which the client reports as "no daemon":
  a session would refuse to change its mode ("could not confirm") and try to replace a daemon that was
  fine. Liveness no longer depends on the queue being readable.
- **A read fault in `config.json` echoed the file into the log.** V8's parse message quotes the input,
  and that input holds the password. The warning now says `not valid JSON (at position N)` - the offset
  survives, the bytes do not.

### An override could outlive its session

- **The session's daemon-facing id was the pid**, and a session's email-mode override is keyed on it. A
  pid is recycled, and a session killed without `/bye` leaves its override for 24 hours - so a later
  process handed that pid inherited a decision it never made (quiet without asking, or mailing without
  asking). The id now carries four random bytes.
- **An unknowable stamp no longer counts as evidence.** After a runtime is re-created the session
  re-applies its override only if the persisted switch has not moved; a missing stamp on either side
  was read as "it moved", which silently un-muted a session that had asked to be quiet.

### Smaller

- The attachment-only stub record re-reads the mailbox's UID space like every other record.
- `/pending` uses the store's own device filter instead of a duplicated copy.
- A store fault during connect is logged instead of tearing down a healthy IMAP connection.

## 0.2.0 — 2026-11-17

### `off` is now this session, and `--all` is the machine

- **A bare `/mailbridge off` no longer disarms every agent on the machine.** It quiets the session
  you typed it in - the one whose mail you are currently ignoring - and leaves the others mailing.
  `/mailbridge on` turns mail back on for that session, even while the machine switch is off. `--all`
  is the machine-wide one and is what persists: `/mailbridge off --all` stops every session now and
  every session started later, and `/mailbridge on --all` revives one that had silenced itself.
  The default is still off, so installing still never mails you unprompted.
- **`/mailbridge status` says which** (`mode: off (this session) · global on`) instead of one
  ambiguous word, and the panel's capability warning names `/mailbridge restart` on a daemon that
  predates the split (such a daemon has only the global switch, and the command says so rather than
  pretending to be local).
- **The daemon scans if any attached session wants mail.** One mailbox, one watcher: with the global
  switch off, an override from a session that is currently attached keeps scanning for it; nobody
  attached and global off means the daemon stays idle.

## 0.1.8 — 2026-11-16

### The daemon was unreachable from any session with `HTTP_PROXY` set

- **pi installs `undici.EnvHttpProxyAgent` as the global fetch dispatcher**, so with `HTTP_PROXY`
  set - the default on many machines, and the one a live session had (`HTTP_PROXY=socks5://…`, no
  `NO_PROXY`) - every request from the extension, including `http://127.0.0.1:4177`, was tunnelled
  to the proxy and timed out. The panel said "daemon: unreachable" while the daemon answered in
  half a millisecond, and every mailbox tool refused to work. The daemon client now uses its own
  `node:http` transport, which has no proxy semantics, so the fix is scoped to this package: no
  environment variable is written and no other extension or child process is affected.

### An older pi no longer kills a newer daemon

- **After `pi update`, the direction is now decided before anything is stopped.** An *older* daemon
  is replaced as before — this session is current, and the spawn brings the package's code up. A
  *newer* one means this session is the stale half: it is left alone, the latch noted in the release
  notes for `0.1.x` finally fires on the path that actually runs, the session drops its client and
  runner so it cannot drain a queue it cannot resolve, and it asks for a restart of pi. Previously
  the latch was unreachable, so a stale session shut the newer daemon down and respawned it once a
  minute, indefinitely, while advising a command that ends in the same mismatch.

### A wrong `daemon.port` now says so

- **Something else answering on the port is named as such.** A dev server squatting
  `daemon.port` used to look like "the daemon is on protocol 0": the session announced a protocol
  mismatch and POSTed `/shutdown` at the stranger once a minute. The probe now distinguishes
  "nothing answered", "our daemon, another protocol" and "something answered but it is not the
  daemon" — a body must carry `ok: true` *and* one of `mode`/`apiVersion`/`capabilities`, so a
  stranger's bare `{"ok":true}` is not mistaken for an old daemon; a non-2xx answer other than `500`
  counts as a stranger too. The panel names it on startup, on respawn and on `/mailbridge restart`, and no daemon is spawned
  onto a port that answers as somebody else's service — with one deliberate exception: a `500` is
  treated as our own failing handler, so a spawn is still attempted there. **Known residue**: if the stranger's port is
  `daemon.port` and it later disappears, the next probe finds nothing and spawning resumes (tested);
  changing `daemon.port` is still the fix.
- **A non-JSON or empty `200` is `bad_response`, not `network`** — the previous wording pointed at
  `pi update` for a daemon that was up, and an empty `200` even counted as success, letting
  `claim`/`ack`/`send` report done with nothing done. A reply too large to be ours is classified the
  same way, and the client stops reading at 16 MiB instead of buffering without a ceiling.
- **`daemon.host` is normalised**: trimmed, brackets stripped (`[::1]` → `::1`), empty becomes
  `127.0.0.1`. Previously `""` built `http://:4177`, which does not parse, while the daemon bound
  `127.0.0.1` — permanently unreachable with `--check` green. The loopback check is a value test,
  so `127.0.0.1.attacker.example` and `127.0.0.1/x` (whose URL sends the bearer token to port 80)
  now warn, and `pi.localhost` is no longer treated as loopback — which also fails
  `pi-mailbridge --check`, since warnings are folded into problems. On a system whose resolver
  special-cases `*.localhost` (systemd-resolved does) that is a false positive for a working setup:
  use `localhost` itself instead. The shorter decimal forms `127.1` and `127.0.1` are
  accepted - verified by binding them, not assumed. Bare `127` is not: inet_aton's single-part form
  is the whole 32-bit address, so `127` is `0.0.0.127` and `listen` fails with `EADDRNOTAVAIL`.

### Two answers from one session's real mail

- **A review video was not attached.** The outbound allowlist had no video types, so a session that
  linked three `.mp4` review clips mailed three sentences reading "not attached: this file type is
  not attached". `mp4 m4v mov webm` are now attached as files under the same 15 MB per-file and
  `notify.maxAttachmentMb` total as everything else - a mail client plays or saves them; it does not
  inline them.
- **Video attachments need the new daemon, and the release says so.** The allowlist is read inside
  the daemon, so `CAPABILITIES` gains `video` and a session that finds a daemon from before it warns
  once and names `/mailbridge restart` - the same treatment `files` and `attachments` get.
- **A settlement could re-mail the previous answer.** The notification quotes the last assistant
  message in the branch, so a turn that ended without producing text - a dropped model stream, the
  user stopping it - settled with the answer that had already been mailed. Observed live: 2915
  characters at 08:14 and the identical 2915 at 09:52 after a connection error. A settle whose
  answer has already been sent is now skipped, keyed on the answer *and* the count of assistant
  messages that actually contained text - so a real turn that repeats the same sentence ("Done.") is
  still mailed, while a turn that only called a tool is not. The record is updated only after a
  successful send, so a transient failure still lets the next settle through, and dropped on
  shutdown, so a restarted session is never silenced by it.

## 0.1.7 — 2026-11-14

### The README says nothing about the package itself

- **No badges.** Version, downloads, licence, the Node floor, the publish workflow and the
  provenance attestation are now badges at the top. All six are absolute URLs (shields.io for the
  live numbers, the GitHub Actions badge for the workflow), because a relative image or link is
  invisible on the npm page while looking fine on GitHub; a test enforces that and that the version
  badge names the published package.

## 0.1.6 — 2026-11-14

The wire gains one capability, `attachments`: the mail rendering and the attachment boundary
changed in this release and both run inside the **daemon** process, so a session that reuses a
daemon from before it silently keeps the old behaviour. Such a session now says so once and names
`/mailbridge restart`; one older still - before capability reporting existed at all - gets its own
wording, since it lacks `files` as well. (Additive work does not bump the protocol, so nothing else would replace it -
that is what the capability marker is for.)

### Attachments from a home-rooted session, and links the agent made up

- **An agent working in `~` could not attach anything.** The guard refused every file when the
  session's cwd was the home directory - which is where a fresh `pi` starts, and where an agent
  asked to "make a PPT" puts it. Home is a valid root now; what still refuses is a hidden path
  segment (`.ssh`, `.config`, `.local`, `.env`) and, by name, the daemon's own config and state.
  The dot rule applies to every root, not only `~` - so a project that used to attach
  `.github/banner.png` no longer does. That is deliberate: the same rule keeps `.env` and `.venv`
  out, and a hidden path is the one shape a secret almost always has.
- **A link the model invented was silently dropped.** `sandbox:/home/me/report.pptx` was treated as
  a relative path (so "file not found"), and markdown-it percent-encodes a non-ASCII name - a
  Chinese title is long enough that truncating the filename at 120 characters removed `.pptx`, and
  the allowlist then refused it as "this file type is not attached". Link targets are decoded
  before use, an invented scheme in front of an absolute path is stripped, and truncation now
  keeps the extension.

### The notification names the model

- **The settle mail said which session and project, not which model answered it.** The same
  session can be resumed on a different model, or at a different thinking level, and "why is this
  answer worse than before" is unanswerable without that. The footer now carries
  `model: provider/id • thinking` between the session id and the project, and omits the line when
  the runtime does not expose a model (older pi). The label is read from pi's live `model` getter
  when the settle is captured, so a mid-session model or thinking-level change is reported as it
  is (pi builds a fresh context per event, and the getters read the live runtime). A reload during
  the debounce used to make the send re-read a context whose getters then throw; the send now uses
  the captured context, so the mail still goes out under the session its subject refers to. A
  context whose **session id, cwd or branch** cannot be read sends nothing - it could not be routed
  - and says so with a warning; the model label is optional and is simply omitted.

### Command completion, and one list behind it

- **`/mailbridge` offered nothing on `Tab`.** The subcommands were three hand-written lists — the
  usage text, the parse whitelist and (missing entirely) completion. pi's command API has
  `getArgumentCompletions`, so the argument position now lists `on`, `off`, `status`, `setup`,
  `check`, `auth`, `smoke`, `prime`, `restart` and `help` with their one-line descriptions, filtered
  by what has been typed. All three now read one table, so a subcommand cannot be documented but
  unparseable, or parseable but unmentionable.

### A mail that could be widened by one long line

- **A rule-like line inside a code block stretched the whole message.** The fence carried
  `overflow:auto`, which browsers honour and Gmail and Outlook do not: a 180-character line - a
  terminal capture's `────` rule, a long command - did not scroll inside the block, it widened the
  mail and every line after it had to be scrolled sideways. Fences now wrap (`pre-wrap` plus the
  break-anywhere properties and the legacy `word-wrap` alias), so do table cells, inline code, the
  signature footer, and the wrapper div that every paragraph and heading inherits from. `overflow`
  stays as the last resort for an engine that honours none of them.
- **A right-aligned column header rendered left-aligned.** Our `text-align:left` was appended after
  markdown-it's own alignment and won; our style now comes first, so the column's alignment stands.

## 0.1.5 — 2026-11-13

- **A reply can carry a PDF, a presentation or a spreadsheet.** These cannot be message parts, so
  the daemon writes them under `~/.local/state/pi-mailbridge/attachments/` (0700/0600, 7-day
  retention, 200 MB cap) and the message names the absolute path; the agent opens it with its own
  tools. 20 MB per file, 10 files and 25 MB per reply, and the mail itself may now be 40 MB instead
  of 8 (base64 inflates a third). A document that cannot be written is named in the reply. A JPEG or
  a screenshot the model cannot read is still an image part; a HEIC photo is a file. The wire gains a
  `files` capability, so a session that finds a daemon from before this release says so instead of
  silently dropping every attachment. An image too big to inline (a 5 MB phone photo) takes the same route instead of being
  dropped. The document list is by extension: pdf, ppt/pptx, doc/docx, xls/xlsx, odt/odp, csv, zip,
  gz, tar, md, txt, log, json and the four image types.

## 0.1.4 — 2026-11-13

- **`/mailbridge` no longer freezes the agent process on a lock.** `ensureRouteForSession` ran under
  `routes.lock` for every notification, and the wait sleeps the calling thread - measured at 3012 ms
  with the lock held, on the pi main thread. A session with a live route now returns it without
  taking the lock, and the route is only refreshed (or re-pointed at a renamed device) when needed.
- **The pending queue is bounded in bytes, not only in records.** 1 000 records at the 100k-char
  body cap was a ~100 MB file rewritten on every claim and ack; the ceiling is now 8 MB of stored
  records as well. Refusal is a stall, not a drop: the cursor holds and the reply is retried, and a
  queue inherited from an earlier version that is already over 8 MB simply defers *new* mail until
  it drains - nothing is discarded, and the seven-day pressure expiry still frees an abandoned
  backlog.
- **The stored subject is capped at 300 characters.** It is display only (routing read the raw
  header), and it was the one field the scanner did not bound: a multi-megabyte `Subject:` header
  produced a record bigger than the queue's ceiling, which would then be refused on every scan with
  nothing to expire.

- **The persisted subject and attachment filenames are capped** (300 and 200 characters). Both are
  mail-controlled and were unbounded; a multi-megabyte header or MIME filename produced a record
  larger than the queue's new ceiling, which would then be refused on every scan with nothing to
  expire - a permanent stall. Bodies were already capped; the display fields were not.
- **The attachment-only path can now dig itself out of a full queue.** It skipped the age-expiry
  that the record path runs, so it stalled where a reply with a body would have recovered.

Also: a non-loopback `daemon.host` is now reported by `/mailbridge check` and fails
`pi-mailbridge --check` (it was silent), and the panel names both queue bounds instead of a count
that could not explain a byte-full queue; an expiry is listed as its own line rather than under
"rejections" beside `rejected 0`.

## 0.1.3 — 2026-11-13

- **The package page showed alt text instead of the images.** The README's markup was fixed to
  absolute URLs in 0.1.2, which npm requires - but `raw.githubusercontent.com` is unreachable on
  many mainland networks (GitHub has no CDN there), so the reader saw red alt text while the
  server answered 200 elsewhere. Both images now come from jsDelivr's npm mirror
  (`cdn.jsdelivr.net/npm/@dumbmice/pi-mailbridge@latest/docs/images/…`): byte-identical files,
  served out of the published package, on a CDN that is reachable where raw is not, and `@latest`
  so the URL follows the release instead of rotting.

## 0.1.2 — 2026-11-13

The release that fixes the ways this package could quietly do the wrong thing.

- **A renamed file could be mailed as an image.** `![shot](./x.png)` checked magic bytes;
  `[notes](./x.png)` checked only the extension, so any file called `.png` went out labelled
  `image/png` - a config, a key. The link path now sniffs too, refuses a mismatch, and labels the
  part with the type the bytes actually are.
- **A checkout ran the previous build.** Both the daemon a session spawns and the `pi-mailbridge`
  CLI preferred `dist/` whenever it existed, and `dist/` is only rebuilt by `pretest`
  /`prepublishOnly` - so an edit to `src/daemon/*` ran old code with an unchanged `API_VERSION`
  and no warning. A checkout now runs its sources; an installed package still runs the build.
- **An incomplete install said the wrong thing.** With no `dist/`, the CLI spawned the TypeScript
  entry from inside `node_modules` and died on Node's `ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`
  instead of saying "reinstall the package".
- **`main` named a file plain Node cannot import.** It points at `dist/extension.js` now; pi never
  read `main` (it uses `pi.extensions`), so the field only misled other tools.
- **`daemon.host` was never validated** - the one setting that removes the loopback assumption.
  A non-loopback host is now reported by `/mailbridge check` and fails `pi-mailbridge --check`,
  the same way an `allowSelfReplies` + DMARC combination already does.
- **The package page showed alt text instead of the diagram.** npm renders the README out of the
  tarball, where a relative `src` has no base; the images and the ten doc links are absolute now,
  and a test keeps them that way.
- SECURITY.md §2.1 states the assumption the DMARC check rests on (the topmost
  `Authentication-Results` is your provider's only if your provider writes one), with the measured
  both-directions failure and the two responses that work.

## 0.1.1 — 2026-11-13

No behaviour change. This is the release that proves the pipeline: publishing now happens in CI
with npm trusted publishing (OIDC), so the tarball is signed with a provenance attestation tying it
to this repository and this tag. Nothing to upgrade for, unless you want that attestation.

- `.github/workflows/publish.yml`: publishes on a `v*` tag over OIDC (no stored token), runs the
  same build/typecheck/test gate a local `npm publish` runs, refuses a version that is already on
  the registry, and validates the tarball without touching the registry on a manual dry run.
- `repository` now uses GitHub's canonical case (`DumbMice`), which trusted publishing compares
  against the OIDC claim.

## 0.1.0 — 2026-11-13

### A crash, a vanished reply, and a corrupt queue

- **A fork failure crashed pi.** `spawn()` reports `EAGAIN`/`EMFILE`/a sandbox refusing `exec` as
  an `error` event; with no listener Node rethrows it in the caller - the pi session - while no
  daemon existed. The spawn now listens and reports `{started:true, healthy:false}`.
- **A reply whose only content was an over-cap attachment vanished.** A phone photo above the
  1 MB inbound total, sent with no text, was rejected `empty-body` with the cursor advanced past
  it: nothing persisted, nothing delivered, no way to ask again. Such a reply is now persisted
  with a note naming the drop, so the agent can ask for the text.
- **A corrupt `pending.json` was replaced by the next write.** Only a schema-version refusal was
  rethrown; other parse errors returned `[]` and the next `addPending` rewrote the file with one
  record. The bytes are now moved to `pending.json.corrupt-<ts>` and the queue starts clean.
- **A 401 read as "mode off".** A rotated `secret.key` made every call fail; the session silently
  stopped notifying and draining while the panel said "daemon: healthy". It now says the bearer was
  rejected, once, and leaves the mode alone.
- **The frozen endpoint list missed `DELETE /register`** (the call that frees a decision slot), so
  a change to it needed no protocol bump; the snapshot regex now covers `DELETE`.

### A restart that reported the attempt, not the outcome

- **`/mailbridge restart` could not tell five outcomes apart.** It skipped the stop entirely when
  the session had no client (then advised running it again); an `ok` reply from `/shutdown`, a
  refusal, and a timeout all read as "restarted" even though `/shutdown` answers *before* it
  closes the listener, so a daemon still logging out of IMAP keeps `/health` alive; a daemon that
  had already exited read as "could not stop the old one"; and the protocol-replacement path it
  shares said "retrying" after a failure that had left no poll loop to retry with. The port is now
  the authority for every outcome, each one carries the level it deserves, and the loop is parked
  and re-armed around the stop - joining a tick that is already in flight, since one of its awaits
  can spawn the very daemon the restart is about to measure.


### Four bug classes fixed at the root, not at the symptom

**Runtime replacement.** Three paths (dead daemon, protocol mismatch, `/mailbridge restart`) each
re-created the client/notifier/runner themselves, and each dropped a debounced settle in its own way -
the same bug had to be fixed three times. One helper (`replaceRuntime`) now owns the sequence, so a
new replacement path cannot forget it.

**Mail for another machine.** A pending record now carries the device that scanned it, `/pending`
returns only this device's (plus untagged, from before the field), and `/claim` refuses a record
another device scanned (`409 foreign-device`). Two machines sharing a state directory, or two hosts
that happen to share a `device.name`, no longer hand each other's replies around - and `/pending`
stops shipping the whole queue over loopback every 10 s.

**Unbounded sending.** `/send` has a one-minute budget of ten mails, refused with `429
send_budget`. A model-driven `notify_user` loop can no longer mail without bound in a minute - the eleventh is
refused, not queued, so the agent sees the error and no stale backlog is mailed later. A settle
notification is exempt: the burst must not be able to silence "your agent is waiting". A sustained
loop can still reach a daily cap (ten a minute is 600 an hour), so tool scoping remains the
defence.


### The daemon always exits when idle; no residency switch

(0.1.0 is unreleased, so removing a `/health` field does not bump `API_VERSION`: no client ever
saw protocol 1 with it. A released protocol would have needed the bump, per AGENTS.md.)

`daemon.exitWhenIdle` is gone, along with `PI_MAILBRIDGE_EXIT_WHEN_IDLE` and the `/health`
field that reported it. The design has one rule: the daemon is pi's child, it serves sessions,
and it stops when the last one has been quiet for `daemon.idleTimeoutSecs`. A "stay resident"
option only ever existed to work around systemd, and it invited the reading that a sessionless
daemon is useful - it is not: it scans but cannot deliver.

Idleness is measured from the daemon's own start until a session pings, then from the last ping.
So a hand-started daemon with no pi attached now exits one `daemon.idleTimeoutSecs` after it
starts; there is no supported way to keep it running on its own. The timeout's floor is 30 s
(three poll intervals), because a shorter one reaps the daemon between pings.

### The systemd unit is gone

It was never required, and framing it as a way to keep watching mail when nobody was at pi
contradicted the design: no session means no consumer, so a sessionless daemon scans for nobody.
Removed with it: the unit, its documentation, the `PI_MAILBRIDGE_DIR` variable it introduced, and
every "three things the unit cannot guess" instruction. If your environment cannot let pi own a
child (a sandbox, or a container whose process tree is replaced), there is now no supported way to
keep a daemon resident: it is pi's child and exits with the last session.

Feature-complete for the single-user, one-mailbox case. Exercised end to end against a live QQ
mailbox in both layouts (two addresses, and one address for both roles); personal Outlook was
tried and rejected IMAP/SMTP OAuth2 server-side, as docs/OAUTH.md describes. No automated
live-mailbox test exists.

### Core

- `core/token.ts` — HMAC-signed routing tokens (`[pi:<payload>.<mac>]`) with TTL,
  constant-time verification, prefix-tolerant subject extraction, and an
  optional **device claim** so replies route to the machine that owns the session.
- `core/authz.ts` — fail-closed chain: loop guard (pi account) → machine-generated
  → allowlist (empty denies all) → DMARC (`Authentication-Results`, optionally pinned
  to `security.trustedAuthservId` when set).
- `core/reply-parse.ts` — quote stripping that cuts at the first recognisable
  boundary, addr-spec normalization, auto-generated detection,
  `findTrustedAuthResults` (topmost matching `authserv-id` only).
- `core/attachments.ts` — MIME allowlist, 4 files / 1 MB caps, reasons for every
  drop; images become `ImageContent`, text is inlined.
- `core/mailer.ts` — SMTP send, `LOGIN` and `XOAUTH2`, injectable transport.
- `core/oauth.ts` — token from an argv command (argc-safe, `shell:false`), cached
  until TTL, one refresh on 401, disabled after three consecutive failing commands.
- `core/settle.ts` — `agent_settled`-only notifier, debounced, abort-aware,
  id-stamped subject naming the **device and session** (`pi: fix-login @ dev-box-7
  is waiting for you`), body with device/session id/project/turns/last text.
- `core/deliveries.ts` — claim → inject → ack runner; never acks a failed
  injection; absorbs replays after a failed ack.

### Single mailbox: safe to run, and no longer silently lossy

One address for both pi and the human is a first-class layout, so the guards around it are
now explicit and tested:

- every notification carries `X-Pi-Mailbridge: notification`, and inbound scanning refuses
  that marker before authorization - so our own mail cannot come back as an instruction even
  if the outbound id was never recorded;
- the outbound `Message-ID` is minted and recorded **before** the send, closing the window in
  which a notification could return before the guard knew about it;
- a message from your own address is accepted only with reply evidence (`In-Reply-To` or
  `References`), so a freshly composed mail is rejected instead of being injected;
- `/mailbridge setup` writes `requireDmarcPass: false` for this shape: providers that stamp
  no `Authentication-Results` on self-addressed mail (QQ) would otherwise reject every reply,
  and the rejection advanced the cursor past it.

**Upgrading a single-mailbox config:** if `security.allowSelfReplies` is already `true` and
every reply reports `dmarc-missing`, set `security.requireDmarcPass: false`. Setup writes that
for new configs; it never rewrites an existing one. `/mailbridge check` reports it, and
`pi-mailbridge --check` exits non-zero, so a CI job or a process manager can gate on it rather
than start a daemon that rejects every reply.

### A reply can no longer sit unscanned behind a silent IDLE

Live: a reply sat in INBOX for minutes while `/health` reported `imap: connected`. The daemon
only scanned on connect, on an IMAP `EXISTS` event, and on mode-on — and the provider stopped
pushing `EXISTS`. `daemon.scanIntervalSecs` (default 60, `0` disables) sweeps on a timer while
mode is on, and `/mailbridge status` now distinguishes "no mail yet — last checked …" from a
dead daemon. The smoke echo probe was fixed in the same pass: it finds the delivered copy by the stamped id
and retries instead of reading "the newest message" once (which reported a false alarm on a
live account), and it now classifies what actually survived — our marker, our `Message-ID`, or
neither (safe only with the Sent-folder read-back). It used to claim the `Message-ID` survived
without comparing it, which on QQ printed an assurance that was false.

### The reply chain can match providers that rewrite Message-ID

A live test against QQ showed our stamped `<uuid@qq.com>` replaced by `<tencent_…@qq.com>` on
delivery, with the human's reply referencing the tencent id. The reply-chain fallback matches
ids we recorded, so on such a provider it never matched and the subject tag was the only route.
Setting `mail.imap.sentFolder` makes the daemon read the just-sent copy and record the
delivered id too. `setup` writes that key for `qq.com` and `foxmail.com` — the one provider
measured doing this, and the one you cannot fix from the reply side. Elsewhere it stays opt-in.
The read-back is best-effort: six attempts over ~112 s, one short-lived IMAP connection per
notification, and a miss is logged rather than failing the send.

### A queued reply cannot be delivered against the wrong numbering

Pending records now carry the `UIDVALIDITY` they were scanned under. Records tagged with
another numbering are dropped on every connect, and untagged ones (written before the field
existed) on a detected renumbering — live, one of those was claimed in a new space and
delivered a different message's body. On an ordinary connect untagged records are kept, so an
upgrade does not discard a reply that was still waiting.

Daemon log lines carry a full UTC timestamp (`2026-11-12T16:56:56Z`), so lines from different
runs can be told apart — a live review had to read TCP counters to establish timing because the
log carried no dates. Note that an empty sweep still logs nothing, so the log cannot prove the
poll cadence; `/health`'s `lastScan.checkedAt` is the instrument for that. `/health` also
reports `registry` (the same number as `sessions`, which counts sessions with an **outstanding
decision request** — the `POST /register` registry — not connected clients; the raw payload read
wrong next to `clients: 2`). `/mailbridge status` shows *last checked* whenever the daemon has
checked more than a minute after the last scan that saw mail, so a poll loop that died at 10:05
is visible behind a scan at 10:00.

`/mailbridge status` distinguishes "no mail yet — last checked …" from a daemon that has never
scanned, and reports when the last scan that saw mail happened. `daemon.scanIntervalSecs` is
validated (`null`/negative/strings are refused rather than read as "0", which means off), and
`/reload` can now turn the sweep back on after it has been disabled.

`loadConfig` no longer throws or silently loses defaults on a null config section. Every
section (`daemon`, `mail`, `mail.imap`, `mail.smtp`, `security`, `notify`, `tuning`, `device`)
is repaired by filling the defaults underneath whatever survived, with a warning naming it, so
`{"mail": {"smtp": null}}` cannot throw and `{"notify": null}` cannot quietly disable settle
notifications. A *partial* section produced by the env merge is repaired the same way, which
matters because `{"daemon": null}` plus any daemon env var used to yield a daemon with no host
and no port.

### `prime` runs once, and refuses after that

Priming moves the UID cursor past everything already in the mailbox. That is a first-run
decision: the cursor is what makes mail visible, so moving it after the bridge has been watching
silently skips any reply that arrived unscanned (mode off, daemon down) — no ack, no `\Seen`, no
error, just a mail nobody answers. Both surfaces (`--prime` and `/mailbridge prime`) now refuse
once prime has run or the cursor has moved past mail, say which uid they are watching from, and point at `uid-cursor.json` for a
deliberate re-prime; `--prime` exits 2. The rule lives in `core/prime.ts` so the two cannot
disagree.

### `/afk` and `/back` are now `/mailbridge on` and `/mailbridge off`

Mode was two top-level commands in pi's global command namespace. `back` is generic enough to be
shadowed silently by another extension — pi resolves commands by first match and warns about
nothing — and neither name appeared in `/mailbridge help`. They are subcommands now, named for the mode they set, and the usage text lists them. Both still
work as a mail reply, except `/mailbridge on`: with the mode off nothing is scanned or drained, so
it can only be re-opened from the terminal. Nothing was published, so there is no alias to carry.

### A session settles before it lets go

Quitting pi inside `notify.debounceMs` of a settle used to drop the notification: the shutdown
handler cancelled the debounce and the `flush()` path had no caller. A one-shot run therefore
mailed nothing at all. Shutdown now flushes a pending settle before dropping the notifier; the
daemon outlives the session for the idle timeout, so the send can still land.

### The extension spawns the build, and a replacement checks what it got

The build shipped for `bin` and the unit, but the extension - the path `pi install` actually uses -
still resolved `src/daemon/main.ts` and spawned it with `--experimental-strip-types` from inside
`node_modules`, which Node refuses. It now resolves the compiled daemon through one pure function
(`daemon/script.ts`), preferring `dist/` whenever it exists, and both layouts (checkout, installed)
are unit-tested.

Replacement had two ways to lie: `/shutdown` answers before the listener closes, so an immediate
probe found the dying daemon and "reused" it - reporting success while the old protocol was still
served; and the reuse probe never looked at the protocol at all. The replacement now waits for the
port to stop answering (bounded), and `ensureDaemon` refuses to reuse a daemon on another protocol,
reporting `incompatible` so the caller replaces rather than adopts. `startRuntime` is unchanged in
spirit but a respawn that still speaks another protocol now latches and says "restart pi", instead
of killing the daemon once a minute forever.

A legacy state file is schema 1 by name (`LEGACY_SCHEMA`), not "whatever is current": mapping it to
`STATE_VERSION` would have labelled pre-versioning files as current and skipped their migration on
the day the constant moved. `checkStateVersion` also refuses an older file when no migration is
registered, so a version bump cannot ship without one.

### A protocol version, separate from the package version

The daemon and the extension now have a wire contract with its own number (`API_VERSION`, reported
as `apiVersion` on `/health`), and additive features are advertised as `capabilities`. Compatibility
is strict equality on the protocol - a mismatch replaces the daemon, never negotiates - while the
package version becomes diagnostic. Comparing package versions was the wrong knob: a harmless patch
bump would have restarted a working daemon, and the number would mean something different the day a
second client exists.

The files whose shape matters - `pending`, `journal`, `routes`, `threads`, `uid-cursor` - gained a
schema version (`v`) under the "refuse newer, migrate older" rule: a file
without one is schema 1 and is stamped on its next save; a file from a newer build is refused for
reading and writing. `mode.json` and the OAuth token cache are deliberately unversioned: both are
regenerable, and refusing to start over a cache would be worse than rebuilding it, with one clear message naming both versions, instead of having its
unrecognised records filtered out and the file rewritten without them.

### A session replaces a daemon left over from the previous build

`pi update` reloads the extension while the daemon keeps executing what it started with; it mints
and resolves routing ids from the old code, so replies after an upgrade could be rejected with the
cursor already past them. `/health` carries the daemon's protocol, and a session
compares it against its own once a minute: a daemon on another protocol (or one from before the
field existed) is shut down and respawned. A different package *version* on the same protocol is
left alone - that number is diagnostic. A replacement that cannot respawn no
longer stops the poll loop - it warns and retries - because the loop had been re-armed only while a
runner existed, and the replacement clears it.

### The package ships a build, because Node cannot strip types inside node_modules

`pi install npm:@dumbmice/pi-mailbridge` was broken in a way no local test could see: the extension loads
through jiti (so TypeScript works), but the daemon it spawns ran `node --experimental-strip-types`
on `src/daemon/main.ts` from inside `node_modules`, and Node refuses that with
`ERR_UNSUPPORTED_NODE_MODULES_TYPE_STRIPPING`. The first pi session after a usable config existed then showed "daemon not reachable;
replies will not arrive" and a stack trace in `daemon.log` (install itself starts nothing). Every live test until now ran from a checkout,
where the path has no `node_modules` segment.

`npm run build` now emits `dist/` (tsc with `rewriteRelativeImportExtensions`, so the `.ts` import
specifiers become `.js`), `prepublishOnly` builds first, the tarball ships `dist`, and `bin`, the
spawned daemon run plain `node` against the compiled entry. A packaging test
copies the built package into a temporary `node_modules` and starts it, so this cannot regress.

### One daemon per state directory, whatever port it thinks it owns

The port was the only single-instance guard, and `daemon.port` is a documented knob (plus a
per-process env override). Two processes that disagreed about it could each start a daemon on one
state directory — two IMAP watchers, and stores whose read-modify-write has no cross-process
lock, so a reply could be lost and another injected twice. A `daemon.lock` in the state directory
now decides: a live holder makes the newcomer exit 0, a dead one is stolen, and SIGTERM releases
it. A spawned daemon is also told the port the session probed (`--port`), so it cannot bind a
different one and leave the session reporting "unreachable".

### Smaller fixes from the same review

- `/mailbridge on` with no runtime (the "copy config.example.json yourself" path) now builds one
  before reporting ON; previously it wrote `mode.json`, toasted "ON", and nothing could mail or
  deliver until `setup`/`restart`.
- `daemon.idleTimeoutSecs` below 30 (three poll intervals) and `security.tokenTtlHours` below 1
  are refused with a warning. A timeout under the polling period reaps the daemon between pings,
  which looks like a crash loop; a NaN TTL made every route immortal.
- a journal written before `UIDVALIDITY` tagging no longer answers "already seen" once the live
  numbering is known — after a renumbering that could skip a new message whose UID was reused.
- a failed `/reload` restores the token provider as well as the config.
- a failing `tokenCommand` no longer puts its full argv and stderr into `daemon.log` and
  `--check` output; the args are what `describeCommand()` hides because they may hold a secret.
- expiry under queue pressure releases the dead session's decision slot, like the UID-space drop
  already did.
- `daemon.log` is created 0600 (an older build left it 0644, and it carries addresses and session
  names) and rotates once at 5 MB.
- docs: `/mailbridge on` by mail cannot re-open the channel (`off` is one-way, as §6a said);
  stopping the daemon while pi is open is undone by the poll tick's respawn; a refused command is
  still delivered to the agent as text, so "cannot reconfigure" was too strong; §4 now lists what
  the bearer token actually authorises, including discarding queued replies.

### Notifications attach the files they link to

A notification could inline images but a link to any other local file stayed a relative href no
mail client can follow. Links to local files are attachments now, named with the file's own
basename and listed in the body as "[attached: report.pdf]". Caps are up and provider-aware: images 5 MB,
files 15 MB each, 18 MB in total and 10 attachments by default - chosen because base64 costs
about a third and Gmail and Outlook.com both stop at 25 MB. `notify.maxAttachmentMb` raises the
budget where the provider allows more (QQ: 50 MB per message). A file type outside the allowlist (`id_rsa`, `.env`) is
refused rather than mailed, because the path comes from model output.

### `off` by mail stops the batch it arrived in

A drain takes a snapshot of pending records and delivers them in order. If the human's
`/mailbridge off` reply was in that snapshot, the records behind it were still claimed and
injected — the opposite of "leave me alone at the terminal". The runner re-checks the mode
between records now: the switch is delivered and acked, everything behind it stays pending and
unseen for the next `/mailbridge on`.

### Commands by mail, dispatched here

A command that throws is reported and the delivery is still acked: `deliveries` retries an inject
failure on every poll tick, so re-running a failing `/mailbridge smoke` would have re-sent a real
mail every ten seconds.

A reply whose entire body is one command line now runs that command:
`/mailbridge [on|off|status|check|smoke|help]`. `setup`, `auth`, `restart` and `prime` are refused and
delivered as text, and anything longer than a single line is a message (so a quoted
`/mailbridge off` cannot change your mode). Dispatch happens in `core/mail-command.ts`, not through pi's
`expandPromptTemplates`, because pi's dispatcher returns `void`: a caller cannot distinguish a
command that ran from a prompt pi rejected, and this package acks and marks `\Seen` after the
call returns. Sending mail through that dispatcher would have consumed a reply the agent never
saw — which is also the failure this replaces, since pi can reject a plain-text prompt the same
way (no model, expired credentials, compaction).

### Daemon

- A session that attaches to an already-running daemon now reloads it when `config.json` is
  newer than the config the daemon read (`/health` carries `configLoadedAt`). Without this a
  hand-edited config or a headless `--setup` kept mailing the replaced address. The reload is
  fire-and-forget, single-flight, and its failure is reported rather than swallowed.

- `daemon/process.ts` — UID-cursor scan → authorize → route (short id / token / chain) → strip quotes
  → filter attachments → persist → advance. Ordering is the correctness property.
- `daemon/watcher.ts` — IMAP IDLE over an injectable client factory; renews under
  the ~29 min cutoff; bounded backoff; `start()` never throws on a dead server.
- `daemon/service.ts` — `/health`, `/events` (SSE), `/pending`, `/claim`, `/ack`,
  `/register`, `/ping`, `/bye`, `/mode`, `/send`, `/reload`, `/shutdown`;
  constant-time bearer auth; bounded bodies and streams. Ack removes the record, then
  journals it (the journal is consulted at scan time, so the reverse would open a
  double-injection window).
- `daemon/spawn.ts` — `probeHealth`, `ensureDaemon` (detached, unref'd), typed
  client.
- `daemon/main.ts` — server first, then catch-up scan, then watcher; SIGTERM
  handlers registered before dialling; `--check` (exit 2 config / 3 auth) and
  `--print-token`.

### Stores

- `pending-store` — durable deliveries with exclusive claim, same-instance
  re-claim, abandoned-claim TTL, claimant-only ack.
- `uid-cursor` — records the mailbox's UIDVALIDITY beside the cursor; a renumbering resets
  it (with `uidNext`-based detection for a cursor written by an older version), so a rebuilt
  folder is re-read instead of skipped.
- `journal` — capped acked-UID set for durable replay protection, tagged with the mailbox
  UIDVALIDITY so a renumbered folder is not treated as already-acked.
- `mode-store` — global on/off, default off, atomic replace.
- `registry` — one outstanding decision per session, TTL + hard cap.

### Extension

- Wires **`agent_settled` and never `agent_end`** (a test pins this).
- Mode mirror seeded from the daemon and refreshed each poll.
- `/mailbridge`; `request_decision`, `notify_user`.
- Reply deliveries drain on `session_start` and on a 10 s poll, injected as
  `followUp` with attachments as content blocks.

### Reply identification

A reply is identified by the first rule that succeeds: the **short route id**
(`[pi:f913c9]`, a lookup key in `store/routes.ts`), then a **legacy signed token**
(still verified, no longer minted), then the **reply chain** (`In-Reply-To` /
`References` matched against Message-IDs recorded at send time in
`store/threads.ts`), then rejected as `no-token` and left unread. All three age out
with `security.tokenTtlHours`, and none of them authorizes anything. The chain
fallback means editing the subject no longer loses a reply;
`security.allowHeaderThreading: false` disables that rule only.

### In-pi commands

`/mailbridge` now takes subcommands, so the whole user-facing flow is inside pi:
`setup`, `check`, `auth`, `smoke`, `prime`, `restart`, plus the existing status. Only the
daemon itself stays a process (it must outlive pi); its CLI entry is documented as
the headless path, sharing `core/setup.ts`, `core/smoke.ts` and
`core/token-source.ts` with the commands so behaviour cannot drift.

- daemon: `POST /reload` re-reads config and restarts the watcher, so `setup` and
  `auth` take effect without killing anything by hand.
- fixed: the extension resolved the daemon script with `URL.pathname` instead of
  `fileURLToPath`, which mangles paths containing spaces or non-ASCII.
- `/mailbridge check` now warns when `oauth` is configured but neither account
  uses `XOAUTH2`, which would otherwise be silently ignored.

### Lifetime: singleton, and it exits with the last session

The daemon was already a singleton (the port is the lock) and already started by pi
(`ensureDaemon` from `session_start`). What it did not do was stop.

It now exits once no pi session has pinged for `daemon.idleTimeoutSecs` (default 120).
Sessions ping on their poll tick and send `/bye` on shutdown. Motivated by a real
failure: a daemon started at 15:09 kept serving old code through several package
changes because nothing could replace a running process. Stopping also means no session
means no watcher - nothing fetches and parses every incoming message for a session that
cannot claim it. Mail that arrives meanwhile is covered by the catch-up scan.

idleness counts from the daemon's own start until a session pings, then from the last ping,
so a daemon nobody pings exits one grace period after it starts.

### Fixed: the catch-up scan never ran, and the daemon logged nothing

Found in a live `daemon.log` after a restart:

    imap ready; running catch-up scan
    catch-up: scan failed: pi-mailbridge: imap watcher not started

`start()` fires `onReady`, whose catch-up scan reads through the source proxy, but
`currentWatcher` was only assigned *after* `await watcher.start()`. Every catch-up scan
failed, so mail that arrived while the daemon was down was picked up only on the next
IDLE event - the opposite of what ARCHITECTURE.md promises.

- main.ts: assign `currentWatcher` before starting, with a packaging test that fails if
  the two statements are ever reordered
- spawn.ts: a detached daemon now appends to `daemon.log` instead of discarding stdio.
  `stdio: "ignore"` is why this failure was invisible; the log is what found it.

### Fixed: the daemon could die and nothing brought it back

Live symptom: a reply was received, injected and acked, then the bridge went silent.

The daemon's idle exit (added earlier this session) stopped the process 120s after the last
ping - correct - but nothing restarts it. The extension's poll tick only talked to a daemon
it assumed was alive, and `ensureDaemon` runs only on `session_start`. So once the daemon
exited, the session polled a dead port until a manual reload.

- the poll tick now treats a failed `ping` as "the daemon is gone": it respawns through
  `ensureDaemon`, re-creates the client/notifier/runner, and resumes draining. Throttled to one
  attempt a minute so a dead daemon cannot cause a spawn storm. (A respawn starts the compiled
  `dist/` already on disk; nothing is built at runtime — `prepublishOnly` builds once and
  `pi install` receives that.)
- `session_start` and the recovery path share one `startRuntime()`, so they cannot drift.
- `/health` now reports `clients` and `lastPingAgoMs`, which is what
  made this diagnosable: `clients: 0` with a live session proves the poll is not running.

### All notifications for a session thread into one conversation

Each notification used to be its own thread: the route id changed per message, so no two
subjects matched, and no `In-Reply-To`/`References` were set.

Two changes make one conversation per session:

- **One route per session**, reused and refreshed, instead of one per message. The subject
  is then byte-identical across a session's notifications, which is what Outlook's
  conversation topic keys on.
- **RFC 5322 headers**: `In-Reply-To` is the session's previous outbound Message-ID and
  `References` is its root, both derived from the outbound id registry that already
  existed for reply routing.

The extension passes `sessionId` on `/send`; the daemon looks the thread up before
sending, so the ids are read before the new message is recorded.

Threading is worth it for more than tidiness: a reply is now `In-Reply-To` a message we
already recorded, so the reply-chain fallback and the subject route agree.

### The signature block no longer prints `--` twice

Reported from a rendered notification: the block showed a top border *and* the literal
`--` line, reading as a duplicate divider.

The `--` line is now dropped from the HTML part only - the border is the divider there.
It stays in the text part, where RFC 3676 needs it and where quote stripping relies on
it, and the metadata below it is untouched.

### Local images are inlined as cid attachments

A Markdown image pointing at a local file rendered as `<img src="./shot.png">`, which a
mail client cannot resolve - the reader saw a broken image. Local images are now read and
attached with `multipart/related`, referenced by `cid:`, so an image the agent
produced arrives as an actual picture.

Safety, because the src comes from model output and the result leaves the machine:

- the file must **sniff** as an image from magic bytes (PNG/JPEG/GIF/WebP), so a renamed
  text file or key is never attached
- 128 KB per image, 384 KB total, 4 images at the time (superseded: see the attachment-caps
  section below) - a notification cannot become a file transfer
- unreadable, oversized or non-image paths degrade to a short bracketed note, never a
  broken image
- cids are content-addressed, so one image referenced twice is attached once

Relative paths resolve against the sending session's project directory, which the
extension now passes to `/send` as `cwd`.

### Tables in mail need inline borders

Reported from a rendered notification: a Markdown table arrived as loose text. markdown-it
emits a bare <table>, and mail clients default to no borders, while a <style> block is
stripped by several of them.

The renderer rules for table_open/th_open/td_open now carry inline styles:
border-collapse, cellspacing/cellpadding attributes, and a 1px border plus padding on
every cell, with a shaded header row. Fenced blocks and inline code get monospace and a
background at the same time, since they had the same problem. Markdown column alignment
is preserved by merging with the attributes markdown-it already set.

### Fixed: the session name was never read

The notification printed `session:` and `session id:` with the same value, because the
code called `sessionManager.getName()` — which does not exist. The documented method is
`getSessionName()`, so the name was always undefined and fell back to the id. Naming a
session had no effect until now. The body also no longer repeats the id when a session is
unnamed.

### Fixed: the body collapsed onto one line

Reported after a live notification. The HTML part relied on `white-space: pre-wrap`
to preserve line breaks, and clients that sanitise inline styles - Outlook web does -
collapsed the whole body into a single line.

Newlines are now `<br>` in the markup, which survives sanitising. Structure belongs in
the markup, not in CSS.

### restart replaces the daemon process, not just its config

Found by testing short-id routing against a live daemon: the daemon was still running
the previous version, so it could not see `[pi:c05698]` and rejected the reply. A config
reload cannot swap running code, which means an updated package would also have kept
executing the old version after `pi update` until reboot.

- daemon: POST /shutdown, authenticated, acknowledges before exiting
- /mailbridge restart: stop the process, wait for the port, respawn through the
  supervisor, and report whether it came back

### Mail is now multipart: text plus HTML, and the HTML renders Markdown

The agent answers in Markdown, so the HTML part is rendered rather than escaped: the
reader sees headings, lists, tables, fenced code and clickable links instead of `**bold**`
and pipe tables.

Rendering is delegated to **markdown-it** (15.0.3) instead of the hand-rolled subset I
wrote first. The library earns its six small transitive dependencies:

- `html: false` escapes raw HTML by default, so there is no sanitiser to get wrong
- markdown-it's own `validateLink` refuses `javascript:`, `vbscript:` and `data:` hrefs
- `linkify` turns bare URLs into links, which is most of the value of a mail
- `breaks` keeps single newlines, matching how the body is written

The `--` signature block stays literal text (`<pre>`), because a line of `--` after text
is a setext heading underline and would swallow our metadata into an `<h2>`. It now
carries a top border so it reads as a divider rather than running into the answer.



### Multipart mail, so quoted history folds

Reported from a live reply: the quoted original did not fold away, it showed as raw
repeated text. Cause: every message was text/plain only, and clients collapse quoted
history only when the original is HTML (they quote as a <blockquote> they can fold).

- core/html.ts: escapeHtml + textToHtml, using white-space:pre-wrap so the layout
  survives without converting every newline to <br>
- mailer sends text and html, so it is multipart/alternative: plain clients and the
  scanner still get the text part unchanged
- escaping is mandatory, not cosmetic: the body is model output and an unescaped
  interpolation would inject markup into the recipient's mail client. Tested with
  <img onerror=...> and a javascript: link.

### Shorter subject: a local route id instead of a signed blob

The subject carried a signed token whose length dominated the line, so a notification preview showed
almost nothing but base64. New mail now carries a six-hex local route id:

    before  [pi:AgGhxFPy_HFpjIlpyT-hoVJRP2HY.e2uUO7fw] pi: fix-login @ ybc-linux is waiting for you   (87)
    after   [pi:f913c9] pi: fix-login @ ybc-linux is waiting for you                                    (56)

- store/routes.ts: id -> {sessionId, device, expiry}, capped at 2000, atomic, expired
  entries pruned on write. Routing only; authorization is still allowlist + DMARC.
- Routing preference is now: short id, then signed token (mail already in flight),
  then the reply chain.
- ids are local, so a route minted on one machine does not resolve on another - the
  behaviour we already wanted, now with no base64 in the subject.

### Fixed: the notification never contained the agent's answer

Every settle email said "(the agent produced no text this turn)". The extension never
populated `lastAssistantText`, so the body - the whole reason to read the mail from a
phone - was a placeholder.

It now reads the current session branch: the last assistant message whose `text` parts
are non-empty, ignoring thinking and tool calls, plus a turn count. Answer text is
capped at 4000 characters with an explicit truncation note, so a long response cannot
turn into a 200-line email.

### Fixed: /mailbridge reported a stale config

The extension loaded config once at startup and every command reused that snapshot.
A config written by `--setup` from a shell - or any hand edit - was therefore invisible
to `/mailbridge check` and `/mailbridge smoke`, which would keep reporting the previous
account. Commands now re-read config first; it is a small synchronous file read.

### Fixed: replies from real mail clients were rejected as no-token

Found by replying to a live test mail from Outlook. The subject came back as RFC 2047
encoded-words in gb2312:

    =?gb2312?B?UmU6IFtwaTpleUp6...?= =?gb2312?Q?ease_reply_to_this?=

Headers are read raw on purpose - Authentication-Results must keep its order and
multiplicity - so nothing decoded them and the routing token was unreadable. Every
reply from a client that encodes a subject (any non-ASCII character, including a
Chinese session name or an em dash) was rejected as no-token.

- core/header-encoding.ts: RFC 2047 decoder for B and Q words, dropping whitespace
  between adjacent encoded words per section 6.2, with a charset fallback instead of
  a throw
- watcher: From and Subject are decoded after extraction; Authentication-Results
  stays raw and ordered
- TextDecoder handles gb2312/gbk via Node's full ICU, so no new dependency
- reply-parse: strip the Outlook mobile signature, which the live reply carried into
  the body

Proof: rewinding the cursor and rescanning the same message turned
rejected/no-token into persisted/reasons {} with the correct session id.

### Verified: QQ attaches Authentication-Results

Checked a live QQ mailbox: external mail carries `Authentication-Results` with
authserv-id `mx.qq.com`, so the DMARC gate works there and needs no disabling. Mail
sent from QQ to QQ carries no header at all (nothing to authenticate on the same
server), so a self-addressed test never exercises that path - documented, because it
is an easy way to reach a false conclusion.

### prime: start watching from now

The first scan walks the entire existing mailbox to look for a routing token. On a
personal inbox that is slow and reads mail that was never addressed to pi (nothing
is stored or marked seen, but it is fetched and parsed).

`--prime` / `/mailbridge prime` sets the UID cursor to the newest message without
fetching anything, so watching begins at the next arrival.

### NetEase family added; QQ has a 14-day wait

QQ Mail refuses to enable IMAP/SMTP for accounts younger than 14 days
('你的QQ邮箱激活时间不满14天'), which blocks a freshly created mailbox outright.
NetEase has no such rule - only SMS verification - so 163, 126, yeah.net and 188.com
are added to the built-in provider table as the immediate-use option.

### check: an empty app password is now a reported problem

Running `--check` on a freshly written QQ config printed "config ok" while
`mail.imap.password` was still empty - which sends the user straight into a
confusing smoke failure. It now reports, per side, that the password is missing and
names the 授权码, because that is the string QQ's UI shows. Exit 2 instead of 0.

### Costs: Entra ID Free is enough

Documented that no paid Entra license is required. App registration, device-code
and PKCE OAuth2, and delegated IMAP/SMTP/Graph scopes all run on **Entra ID Free**,
included with any Azure subscription or Microsoft 365 tenant. P1/P2 buy Conditional
Access, PIM and Identity Protection, none of which this package touches - so the
'Entra ID P2, one month free then $10.50/user/month' offer should be declined.

Also recorded what happens when the Azure free trial ends without upgrading: the
subscription expires, the directory and app registration survive, and OAuth keeps
working. Nothing here consumes Azure resources, so there is nothing to bill.

### Correction: the Developer Program sandbox is gated

The E5 sandbox is only granted to Visual Studio Professional/Enterprise
subscribers, ISV Success members, AI Cloud Partner participants and Premier/Unified
Support customers. A personal account that joins gets the learning resources and a
Graph tutorial and **no option to provision a sandbox** - which is exactly what the
dashboard shows. docs/OAUTH.md no longer presents it as a route; the Azure free
account is the only way to a tenant for a personal mailbox.

### Microsoft 365 work/school tenants

A developer-sandbox or work mailbox has no ISPDB entry and an arbitrary subdomain.
Discovery now recognises the `*.onmicrosoft.com` suffix and resolves it to the work
preset: imap outlook.office365.com:993, smtp smtp.office365.com:587 (note the
different host from consumer mail), and the organizations authority rather than
consumers. A dev tenant therefore offers two usable mailboxes with different
trade-offs, documented in docs/OAUTH.md.

### China trap: Azure China cannot authenticate global Outlook

`azure.cn` (Azure operated by 21Vianet) is a physically isolated sovereign cloud
with its own identity endpoints (`login.partner.microsoftonline.cn`). An app
registered there cannot authenticate against global Outlook.com, so the device
flow against `login.microsoftonline.com` fails. config now warns when
`oauth.issuer` points at a sovereign-cloud domain.

docs/OAUTH.md gains the concrete steps for getting a tenant with a personal
Hotmail — global Azure free account (creates a default directory) or the
Microsoft 365 Developer Program (free sandbox tenant, no credit card) — **corrected below: the sandbox is now gated** — and the
note that an MSA already attached to a tenant joins that tenant instead of
getting a fresh directory.

### China: QQ Mail, Foxmail, 163 and 126 built in

Google is unreachable in mainland China, so the Gmail recommendation does not
apply there. Those providers authenticate with an app-specific code (授权码) used as
a password, which needs no OAuth app at all.

- KNOWN_PROVIDERS gains qq.com, foxmail.com, 163.com, 126.com — all LOGIN, over
  implicit TLS — so discovery works even when the autoconfig service is blocked
- verified from imapflow's source that it sends the IMAP `ID` command whenever the
  server advertises it, which is what 163/126 require ("Unsafe Login" otherwise)
- docs/OAUTH.md gains a mainland-China section including the `dmarc-missing`
  fallback (`requireDmarcPass: false`) for providers that emit no
  Authentication-Results header

### Setup: Gmail defaults to an app password

Corrected a wrong recommendation. Gmail *OAuth* is harder than Outlook's, not
easier: mail scopes are restricted (app verification plus an annual CASA
assessment to publish) and a consent screen in Testing issues refresh tokens that
expire after 7 days. Gmail's genuine advantage is the app password, which Microsoft
retired.

- discover: Google now resolves to `LOGIN`, Microsoft stays `XOAUTH2`
- buildSetupConfig: an OAuth preset is attached only when `XOAUTH2` is the chosen
  mode, so a Gmail app-password config no longer ships a clientId nobody needs
- docs/OAUTH.md and the README provider matrix carry the measured comparison,
  including the caveat that Google could retire app passwords

### Docs: personal Outlook needs an Entra tenant

Corrected a misleading instruction. A new Hotmail address is a Microsoft account,
not a tenant; signing in to the Entra admin centre lands in the shared "Microsoft
Services" tenant and reports "account does not exist". Registering an app requires
a directory (free Azure signup, or a work tenant). docs/OAUTH.md now explains the
distinction, the three routes, and recommends Gmail for a dedicated pi mailbox —
which needs no tenant and avoids the personal-Outlook IMAP/SMTP refusals too.

### DMARC: trust the delivering relay, pin only when possible

`trustedAuthservId` is now optional. Unset means the **topmost**
`Authentication-Results` header is used — correct because headers are prepended,
so the final hop's verdict is first and a sender's forged header ends up beneath
it. Pinning still works and still fails closed when the id is absent.

This was a real blocker rather than a refinement: Microsoft's consumer relay emits
bare `Authentication-Results` headers with no authserv-id, so requiring a pin
rejected every genuine Hotmail reply. `--check` now reports it as a note instead of
a config failure.

### Setup robustness

- Built-in provider table for the Microsoft and Google families (hotmail.com,
  outlook.com, live.com, msn.com, gmail.com, googlemail.com) as a fallback when
  ISPDB is unreachable or has no entry. ISPDB still wins when it answers, so the
  published document stays authoritative.
- A domain with no dot (e.g. someone typing `you@hotmail`) is now named as such
  and given the exact fix, instead of a generic "no published mail settings".
- Trailing dots on the domain are stripped (`hotmail.com.` works).

### Setup

- `pi-mailbridge --setup <address> [--to <your-address>]`: discovers the
  provider's IMAP/SMTP endpoints, ports and TLS mode from Thunderbird's
  autoconfig database, infers `LOGIN` vs `XOAUTH2` from the advertised
  authentication, attaches the Microsoft/Google OAuth preset when it recognises
  the provider, and writes `config.json`. Refuses to clobber without `--force`.
- Single-mailbox mode is chosen automatically when `--to` equals the address.

### Device identity

An idle notification identifies the machine as well as the session, and the
route record carries the device so several machines can share one mailbox
without competing for the same reply. `device.name` defaults to the first label
of `os.hostname()`; override with config or `PI_MAILBRIDGE_DEVICE`.

### Works from any device

No app, account, relay or push service. Any client that can read the mailbox —
another PC, a laptop, a tablet, a phone, webmail in a browser — can continue a
session, because replies carry the same short routing id whichever device answers —
routing never depends on the sender's device.

### Dependency upgrades

- `openid-client` 6.8.9 added — device-code OAuth2 for any provider.
- `imapflow` 1.7.8 → **2.11.0** (major), `nodemailer` 9.1.1 → **10.5.0** (major),
  `mailparser` → 3.14.3.
- The watcher and mailer now reach the real clients through **explicit adapters**
  instead of `as unknown as` casts, so every call is checked against the library's
  actual signature and a future major bump fails the build rather than the daemon.
- Fixed as a direct result: `imapflow.search()` can return `false`/`undefined` for
  an empty result set. The old cast hid it, so a quiet mailbox would have thrown
  inside the scan. The adapter normalizes to `[]` and a test pins it.

### Fixed during development

- Loop guard treated `mail.to` (the human) as "self", rejecting every genuine
  reply. Now uses the pi account only.
- `stripQuoted` fell back to the raw body, which would have replayed the agent's
  own quoted output back at it. A fully-quoted reply now yields empty and is
  rejected as `empty-body`.
- Settle gate consulted "client exists" instead of the daemon's mode.

### Known gaps

- **Microsoft Graph transport.** Personal `outlook.com` can reject IMAP/SMTP
  OAuth2 at the server (`User is authenticated but not connected`,
  `SmtpClientAuthentication is disabled`). Graph (`/me/sendMail`, `messages/delta`)
  avoids SMTP entirely and is the correct fix; it is not implemented yet. Paid
  turnkey alternative: EmailEngine (self-hosted) or Nylas (hosted).
- Creating a new session from mail (deliberately out of scope: `ctx.newSession()`
  replaces the active session).
- MIME/S-MIME signing and encryption.
- An automated live-mailbox test in CI. The harness in `scripts/live/` runs one real mail through Docker and is
  run by hand; the suite itself stays hermetic.
