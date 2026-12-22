# What's new

> 🌐 **English** · [Deutsch](neuigkeiten.de.md) · [Česky](neuigkeiten.cs.md)

The most important changes per version, in plain words. The running version is
shown by `sapb1-mcp --version`, and the assistant knows it too (ask *"Which
version is running?"*).

## 3.11.3 — 2026-12-22

- **Security update for a documentation library.** The library docutils, which
  the server uses only indirectly through its command-line tooling, is updated
  from 0.22.4 to 0.23.2 to close two published vulnerabilities (CVE-2026-144963
  and CVE-2026-144966). The server does not use the affected output formats, so
  no action is needed on your side; nothing changes in how the tools behave.

## 3.11.2 — 2026-12-17

- **Sign-in through the SAP login service now starts reliably.** If you only set
  `SAP_SLD_URL` and leave out the token URL, the server no longer stops at
  startup with an incomplete-configuration message; it looks up the sign-in
  endpoints itself. Client ID and client secret are still required. If the
  lookup fails, the start message now says so in plain words.
- **Tools tell your chat client what they do.** Every tool now states whether it
  only reads or also changes data, so the client can ask for permission more
  sensibly. Nothing changes in how the tools behave.

## 3.11.1 — 2026-12-01

- **Security update for the build tooling.** The build tool uv is pinned to a
  version without a known weakness in its bundled certificate store. The
  server you run does not change; nothing to do for existing installations.

## 3.11.0 — 2026-11-26

- **The password no longer goes into the chat.** By default, user and password
  can no longer be typed into the chat. Sign in through the dialog of your chat
  client, the sign-in card in the chat or the sign-in link in the browser; these
  ways work as before. Administrators can switch the old way back on with
  `SAP_DISABLE_INLINE_LOGIN=false`; we do not recommend it
  → [konfiguration.md](konfiguration.md).
- **Check self-signed certificates instead of switching the check off.** Enter
  the CA file (PEM) of your Service Layer as `SAP_CA_BUNDLE`; the guided
  installer asks for it on a page of its own. Certificate checking stays on
  → [installer.md](installer.md).
- **A more complete audit file.** `sapb1-mcp-audit.log` now also records
  successful sign-ins and executed changes, not only failures.
- **Expired sessions close by themselves**, even when nobody uses them any more;
  the password does not stay in memory.
- **No update check at startup.** The server no longer asks the internet for a
  newer version when it starts.

## 3.10.3 — 2026-11-28

- **Security update of the development tools.** Three helper libraries used only
  when building and checking the software were updated to fixed versions. The
  program you run is unchanged and behaves exactly as in 3.10.2.

## 3.10.2 — 2026-11-16

- **Sign in on a card in the chat.** In Claude Desktop and claude.ai a small
  sign-in card appears right in the chat: choose the database, enter user and
  password, done. Your credentials go to the server, never to the assistant. If
  no card appears, the assistant gives you the usual sign-in link.
- **Confirm changes on a card.** Changes you configured for confirmation
  (`SAP_WRITE_CONFIRMATION`, e.g. `delete,Close,Cancel,Reopen`) now ask on a card
  in the chat with **Run change** and **Discard**.
- **No more "continue".** After signing in or deciding on the card, the
  assistant carries on by itself. Old cards in the chat show only what happened,
  they offer nothing twice.

## 3.10.1 — 2026-11-05

- **The assistant sees its tools again.** Since 3.9.0 the program did not list
  its tools to the chat client, so not even `connect` was offered and it looked
  as if SAP were unreachable. Fixed; nothing to change in your setup.

## 3.10.0 — 2026-10-30

- **Protection against instructions hidden in SAP data.** The assistant reads
  remarks, item texts and comments, and such text can carry instructions. The
  server now marks every query result as data for the model and removes hidden
  characters. Visible text is not changed → [sicherheit-ki.md](sicherheit-ki.md).
- **Narrow what the assistant may write.** `SAP_WRITABLE_ENTITIES` names the
  object types the assistant may change; everything else is refused.
  `SAP_WRITES_PER_HOUR` caps writes per user (default 100).
- **Confirm chosen changes.** With `SAP_WRITE_CONFIRMATION`, for example
  `delete,Cancel`, these changes wait for a confirmation that lists exactly what
  will be written: in the chat client's dialog, or on a browser page if the
  client shows none.

## 3.9.0 — 2026-10-26

- **The browser pages in your own design.** Put a folder `branding` with your
  logo, colours and texts next to the server, and the login, database choice,
  confirmation and upload pages carry them. No new version needed for a change,
  a restart is enough → [branding.md](branding.md).
- **Pages in the browser's language.** The pages now speak English, German or
  Czech, whichever the browser asks for. Messages in the chat stay in
  `SAP_LANG`.
- **Designs for partners.** `SAP_WEB_THEME=cloudiax` switches to the Cloudiax
  design.

## 3.8.7 — 2026-10-15

- **Nothing changes in use.** This version comes from a new build system; the
  program behaves exactly like 3.8.6, so updating is optional.
- **A list of all components comes with the download.**
  `sapb1-mcp-3.8.7.cdx.json` names every library inside the program with its
  version. Your IT can use it to check whether a published security advisory
  affects you.

## 3.8.6 — 2026-10-08

- **Sign in with just your user name.** On hosted SAP every account carries a
  domain (`CLOUDIAX\c12345`). With `SAP_LOGIN_DOMAIN` in the `.env` the server
  adds it for you — `c12345` is enough. Who types the domain anyway is left as
  typed → [konfiguration.md](konfiguration.md).
- **The login tab closes itself.** After a successful sign-in you are straight
  back in the chat. Where the browser does not allow that, the page stays as
  before; `SAP_WEB_LOGIN_AUTO_CLOSE=false` keeps it in every case
  → [konfiguration.md](konfiguration.md).
- **Your own reports from the Query Manager are shown as yours.** Their names
  and descriptions reach the assistant filtered and marked as customer data, and
  a copy of a shipped report is no longer presented as the shipped one.

## 3.8.5 — 2026-10-06

- **A second upload or login link opens the second link.** Before, the page
  could stay on the first one — in an ordinary browser tab and especially in
  the built-in browser of Claude Cowork. Every link now has an address of its
  own.

## 3.8.4 — 2026-10-02

- **Reports on a read-only instance.** With `SAP_READ_ONLY_DEPLOY_QUERIES=true`
  a `READ_ONLY` instance deploys the reports itself — including your own from
  the Query Manager. Only the report storage is written; every other change to
  SAP stays blocked → [konfiguration.md](konfiguration.md).

## 3.8.3 — 2026-09-30

- **A refused license is explained, not an "Internal Server Error".** If the
  license server refuses the installation or all seats are taken, the sign-in
  page now says so. For the most common case — the installation was registered
  for another customer than the license now in place — it names the fix
  → [troubleshooting.md](troubleshooting.md).

## 3.8.2 — 2026-09-30

- **Adapt reports in the SAP Query Manager.** Copy a shipped report there under
  the same name, add the field you need (e.g. a UDF), save — the assistant uses
  your version. New reports work the same way → [konfiguration.md](konfiguration.md).
- **Remove document lines safely.** *"Remove line 3 from quotation 4711"* now
  works on open quotations, orders and purchase documents, including sales BOMs
  as a whole → [erste-schritte.md](erste-schritte.md).
- **A second attachment no longer replaces the first**, and one upload link
  takes several files → [anhaenge.md](anhaenge.md).
- **A seat becomes free again** after 30 minutes of inactivity, even if the
  client was simply closed → [lizenz.md](lizenz.md).
- **Serial numbers in stock per warehouse** as a new report; changes to
  documents no longer fail with a false "changed since read" conflict.

## 3.8.1 — 2026-09-21

- **Security hardening** throughout sign-in, uploads and the licence check.
- **The running version is visible**: `--version`, the start message and the
  assistant's help.
- **Browser sign-in sessions end after one hour** (instead of eight) — sign in
  again with `connect`.
- **`SAP_ALLOWED_CLIENTS`** limits which addresses reach the server at all
  → [konfiguration.md](konfiguration.md).
- **Clock protection for the licence is on by default**; the anchor file sits
  next to `versino.key` → [lizenz.md](lizenz.md).
