# Configuration (`.env`)

> 🌐 **English** · [Deutsch](konfiguration.de.md) · [Česky](konfiguration.cs.md)

The server reads its instance configuration from a `.env` next to the binary
(or via `--env-file`). It contains **no end-user credentials** — only the
instance settings. Every user signs in themselves at runtime.

## Minimal configuration
Comments belong on their **own line** — **never** behind the value on the same
line (inline comments can corrupt the value depending on the parser).
```ini
# Service Layer URL of your SAP B1 instance
SAP_BASE_URL=https://your-sap-host:50000/b1s/v2/

# Selectable CompanyDBs (one or more, comma-separated)
SAP_DATABASES=SBO_YourCompany

# Auth mode: "basic" (user/password) or "bearer" (browser SSO with active
# IAM) — setup see sso-keycloak.md
SAP_AUTH_MODE=basic

# Access mode: READ_ONLY or READ_WRITE
SAP_OPERATION_MODE=READ_ONLY

# Only with a self-signed or internal-CA SL certificate: its CA certificate
# (PEM); certificate verification stays on
# SAP_CA_BUNDLE=C:\sapb1-mcp\sap-ca.pem
# Fallback for test systems only, switches verification off:
# SAP_ALLOW_SELF_SIGNED_CERT=true

# Public address of this instance — needed for the browser login (Claude Desktop).
# Local: http://127.0.0.1:8000 (port must match the server start); on the network
# the HTTPS URL.
SAP_PUBLIC_URL=http://127.0.0.1:8000

# Phone-home / automatic subscription renewal runs automatically (the enrollment
# token is baked into versino.key — nothing needed here). Override only for
# test/staging:
# SAP_ENROLLMENT_TOKEN=<override-token>
```

## Service Layer
| Variable | Default | Meaning |
|---|---|---|
| `SAP_BASE_URL` | – | Service Layer URL, e.g. `https://host:50000/b1s/v2/` |
| `SAP_DATABASES` | – | selectable CompanyDBs (comma list) |
| `SAP_OPERATION_MODE` | `READ_ONLY` | `READ_ONLY` or `READ_WRITE`. In `READ_ONLY` the write tools (`sap_create`, `sap_update`, `sap_delete`, `sap_action`) are **not offered at all**; `sap_attachment` stays for `info`/`download` and refuses uploads, and `sap_deploy_queries` keeps its dry run (only the real rollout is refused). Restart the server after changing the mode (the LLM client re-reads the tool list on reconnect). Which tools exist also depends on the license edition → [lizenz.md](lizenz.md) |
| `SAP_ALLOW_SELF_SIGNED_CERT` | `false` | accept a self-signed SL/IdP certificate **unverified** (verification off, `doctor` warns). Better: `SAP_CA_BUNDLE` |
| `SAP_CA_BUNDLE` | – | CA file (PEM) that signed the SL/IdP/SLD certificates. Verification stays on and trusts this CA in addition to the system CAs. A missing or unreadable file stops the start |
| `SAP_MAX_PAGE_SIZE` | `200` | max. rows per page |
| `SAP_MAX_CONCURRENT_REQUESTS` | `10` | parallel SL requests |
| `SAP_TIMEOUT_SECONDS` | `60` | HTTP timeout for Service Layer requests |
| `SAP_IDLE_LOGOUT_SECONDS` | `1500` | idle time after which a user session is signed out automatically |
| `SAP_LOG_LEVEL` | `INFO` | level of the console / service log (`DEBUG`, `INFO`, `WARNING`, `ERROR`). Regardless of it, the log file keeps `WARNING` and above, the audit file `INFO` and above (successful sign-ins, writes and confirmations included). `DEBUG` applies to the server itself only; third-party libraries stay at `INFO` — their debug trace contains the SAP session cookie. `DEBUG` prints every Service Layer request URL to the console, including filter values (business data) — not for shared terminals. An unknown value falls back to `INFO` with a warning |
| `SAP_SESSION_MAX_SECONDS` | `28800` | absolute lifetime of a user session (8 h) on top of the idle logout; afterwards the assistant is told to run `connect` again. `0` = unlimited |
| `SAP_PHONE_HOME_INTERVAL_SECONDS` | `3600` | interval of the license phone-home check |
| `SAP_DB_SERVER_TYPE` | _auto_ | override the database type (`HANA` / `MSSQL`); normally detected automatically — set only if detection is wrong |
| `SAP_AUTO_DEPLOY_QUERIES` | `true` | deploy the bundled reports on first connect per CompanyDB |
| `SAP_READ_ONLY_DEPLOY_QUERIES` | `false` | deploy the reports in read-only mode as well (on connect and via `sap_deploy_queries`); only `SQLQueries` is written, every other write stays refused and the write tools stay hidden |

### Bundled reports
The server deploys its ready-made reports (`AI_*` queries in `SQLQueries`) on
the **first connect** per CompanyDB by itself — once per server run.
Prerequisites: `SAP_OPERATION_MODE=READ_WRITE`, a B1 user allowed to create
queries, and an edition that can run the reports. In read-only mode
(`READ_ONLY`) this is skipped, and with a master-data edition (BASIC) it is
skipped as well — `sap_curated_query` is not offered there, so the reports would
sit unusable in your `SQLQueries`. Everything else works unchanged. Self-written `AI_*` queries are never
overwritten — and neither is a shipped one you changed in SAP: the server
notices the change, leaves the query alone and reports it as *customized*. To
get the shipped version back, delete the query; the next connect restores it.
(A query changed before this version cannot be recognised and is updated one
last time if a release changes it.) If needed, trigger the deployment in the chat
(`sap_deploy_queries`) or disable it with `SAP_AUTO_DEPLOY_QUERIES=false`.

**Read-only instance:** with `SAP_READ_ONLY_DEPLOY_QUERIES=true` the reports are
deployed in `READ_ONLY` mode too. The deploy may write `SQLQueries` and nothing
else; the write tools stay hidden and every other write is refused. It also
deploys your own `AI_` reports from the Query Manager (see below) — still reads
only, but visible to every assistant user of the company database. The SAP user
who connects needs the right to create queries.

### Your own reports (SAP Query Manager)
You adapt or add reports in the **SAP B1 Query Manager** — no files, no
developer needed. Who may do that is decided by SAP's own Query Manager
authorisation; the chat tools cannot write there.

- **Adapt a shipped report:** save a copy in the Query Manager under exactly the
  same name (e.g. `AI_Vertrieb_umsatz_kunde`) and change it — add the UDF you
  need, for instance. Your version then replaces the shipped one. If a later
  release changes the shipped report, the server keeps your version and reports
  it as *outdated*, so you can compare and take over what you want.
- **New report:** save it in the Query Manager under a name starting with
  `AI_` (letters, digits, underscores). Any category works; queries without the
  prefix are ignored.
- **Back to the shipped version:** delete your copy in the Query Manager. A new
  report deleted there is removed as well.
- **Visible to everyone:** an `AI_` query in the Query Manager becomes a report
  every assistant user of this company database can run — keep the Query
  Manager authorisation accordingly narrow.
- **Takes effect** on the next server start, or immediately when you say in the
  chat "deploy the reports" (`sap_deploy_queries`; its preview shows what would
  change without writing anything).

Rules, checked per query — a refused query is reported with its reason, all
others still land:
- Parameters as `/*#Name#*/`, not `[%0]`.
- Name the columns — `SELECT *` is not allowed by the Service Layer.
- Only tables released for Service Layer SQL; user tables (`@…`) are not
  released by default.
- `TOP n` in your own report is honoured (e.g. "the 10 best customers" returns
  10 rows).

Verified on SAP HANA. On Microsoft SQL Server this way is not tested yet —
check a copied report once with a question in the chat before relying on it.

## Authentication
| Variable | Meaning |
|---|---|
| `SAP_AUTH_MODE` | `basic` (user/password straight to the SL) or `bearer` (browser SSO with PKCE, token on every call — from FP 2208 with tokens of the SAP Authentication Server; if your own identity provider issues the tokens itself, see the note in sso-keycloak.md) |
| `SAP_DISABLE_INLINE_LOGIN` | login only via dialog, sign-in card or web UI, never as a chat argument. **Default `true`** in every mode; `false` only as an explicit opt-in (`doctor` warns on network installs) |
| `SAP_LOGIN_DOMAIN` | domain prepended to a user name typed without a backslash at login, e.g. `CLOUDIAX` turns `c12345` into `CLOUDIAX\c12345` (hosted SAP, where every account carries the domain). Just the name, no backslash. A user who types a domain themselves is left as typed. Empty (default) = off |
| `SAP_WEB_LOGIN_AUTO_CLOSE` | after a successful browser login the page closes its own tab, so the user is straight back in the chat (default `true`). Works for the login link from the chat; where the browser refuses (SSO return, embedded browsers, a tab with history) the success page with the ticket stays as before. `false` keeps the page in every case, e.g. so a password manager can offer to save |
| `SAP_WEB_THEME` | look of the browser pages: `versino` (default) or `cloudiax` (partner design). An unknown value stops the start and lists the allowed ones. See branding.md |
| `SAP_WRITABLE_ENTITIES` | object types the assistant may write at all, comma-separated (e.g. `Orders,BusinessPartners`); `*unbound*` admits service actions, `Attachments2` attachment uploads. Empty (default) = all. A malformed entry stops the start. See sicherheit-ki.md |
| `SAP_WRITES_PER_HOUR` | writes per SAP user and hour through the assistant (default `100`, `0` = off). See sicherheit-ki.md |
| `SAP_WRITE_CONFIRMATION` | writes that run only after a confirmation: tool names (`delete`), actions (`Cancel`) or object types (`Invoices`), comma-separated. Asked in the chat client's dialog first, then on a card in the chat, otherwise on a browser page, which needs `SAP_PUBLIC_URL`. Empty (default) = no confirmation. See sicherheit-ki.md |
| `SAP_BRANDING_DIR` | folder with `branding.json` and/or a logo for the browser pages (colours, texts, footer). Unset: the folder `branding` next to the binary. Read at start; an error in it stops the start. See branding.md |
| `SAP_ALLOWED_CLIENTS` | addresses/networks (IPs/CIDRs, comma-separated) that may reach the server at all. Empty (default) = everyone who reaches the port. **Not authentication** — sign-in stays user/password/database; this only removes the open internet. A typo aborts start-up naming the entry |
| `SAP_TICKET_SESSION_MAX_SECONDS` | absolute lifetime of a session addressed by a browser-login handle, in seconds (default `3600`, `0` = off). That handle travelled through the chat transcript and is passed on every call, so it is bounded more tightly than `SAP_SESSION_MAX_SECONDS`; the shorter of the two applies. Users then sign in again via `connect` |
| `SAP_TRUSTED_PROXIES` | reverse-proxy addresses (IPs/CIDRs, comma-separated) whose `X-Forwarded-For` the server trusts for the login throttle and the audit log — e.g. `127.0.0.1` when nginx runs on the same machine. Empty = the socket peer counts as the client (behind a proxy that would be the proxy itself, so the whole office shares one counter). A catch-all entry (`0.0.0.0/0`, `::/0`) is refused at start-up: trusting everyone would let any client claim a fresh address per request and turn the throttle off |
| `SAP_LOGIN_MAX_FAILURES` | failed sign-ins per client address within `SAP_LOGIN_WINDOW_SECONDS` before the address is paused (default `10`); the pause starts at 30 s and doubles up to 15 min, a successful sign-in resets it |
| `SAP_LOGIN_WINDOW_SECONDS` | window for `SAP_LOGIN_MAX_FAILURES` (default `900`) |
| `SAP_TICKET_ISSUE_PER_MINUTE` | global cap on browser-login links minted per minute (default `60`) — protects the unauthenticated path against floods |
| `SAP_TLS_CERT_FILE` | server certificate (PEM) for inbound HTTPS — together with `SAP_TLS_KEY_FILE`; otherwise HTTP |
| `SAP_TLS_KEY_FILE` | private key (PEM) for inbound HTTPS |
| `SAP_TLS_KEY_PASSWORD` | password for an encrypted TLS key (optional) |
| `SAP_TLS_MIN_VERSION` | minimum TLS version for inbound HTTPS: `1.2` (default) or `1.3` |
| `SAP_TLS_CIPHERS` | pin an OpenSSL cipher string (TLS 1.2 only; empty = safe defaults) |
| `SAP_TLS_CLIENT_CA_FILE` | client CA (PEM) → requires client certificates (mTLS) |
| `SAP_BIND_HOSTS` | bind addresses, comma-separated (default: all interfaces/`0.0.0.0`; `--host` on the command line wins) |
| `SAP_LANG` | language of all server-side texts (exe startup, `doctor`, web login incl. result/error messages, auth errors): `de` (default), `en`, `cs`. The guided installer writes the language chosen in its dialog here. The assistant's chat replies automatically follow the user's language |
| `SAP_PUBLIC_URL` | public HTTPS URL of the instance (web-login fallback; **required with `bearer`** — redirect target `…/callback`) |
| `SAP_UPLOAD_MAX_MB` | max. file size per attachment upload in MB (default `25`; browser upload, `source_url`, `file_path`) — see [anhaenge.md](anhaenge.md) |
| `SAP_ATTACHMENT_URL_ALLOWLIST` | hosts `sap_attachment` may fetch a `source_url` from, comma-separated (`host` or `*.domain`; empty = off) |
| `SAP_ATTACHMENT_DIR` | directory below which `sap_attachment` may read a `file_path` (empty = off) |

### Only with `SAP_AUTH_MODE=bearer`

Browser SSO with PKCE — the password never reaches the MCP. Required are
`SAP_PUBLIC_URL` plus the client data from the Extension Single Sign-On Manager:

| Variable | Meaning |
|---|---|
| `SAP_IDP_CLIENT_ID` | client id of the registered web-app client (`b1-ext-…`) |
| `SAP_IDP_CLIENT_SECRET` | its client secret (shown only once) |
| `SAP_SLD_URL` | SLD address (e.g. `https://host:40000`) — **required** for CompanyID resolution in variant A; also discovers all IdP endpoints automatically |
| `SAP_COMPANY_IDS` | **Variant B** only (own identity provider): the CompanyID per database noted during tenant binding, format `DB:ID`, several comma-separated (`SBO_PROD:1,SBO_TEST:2`). Must cover **all** databases from `SAP_DATABASES`. Replaces the SLD lookup — port 40000 is then not needed |
| `SAP_IDP_TOKEN_URL` | token endpoint — only needed when no automatic discovery via `SAP_SLD_URL` should happen |
| `SAP_IDP_AUTHORIZE_URL` | optional; derived from the token URL. **Required** when the identity provider is not a Keycloak (Entra ID, Okta) |
| `SAP_IDP_SCOPE` | optional, default `openid`. Extended scopes only if assigned to the client |
| `SAP_IDP_END_SESSION_URL` / `SAP_IDP_JWKS_URL` | optional (sign-out/central logout); also come from the automatic discovery |
| `SAP_IDP_ISSUER` / `SAP_IDP_REVOCATION_URL` | optional (token issuer / token revocation); normally discovered automatically via `SAP_SLD_URL` — set only when the auto-discovery must be overridden |

The former `SAP_KEYCLOAK_*` names keep working (same meaning).
The redirect URI `<SAP_PUBLIC_URL>/callback` must be registered on the client
(Extension Single Sign-On Manager). Full guide incl. the SAP-side steps:
[sso-keycloak.md](sso-keycloak.md).

## License
| Variable | Meaning |
|---|---|
| `SAP_LICENSE_FILE` | path to the `versino.key` — **not needed** when the file sits next to the binary (auto-discovery) |
| `SAP_LICENSE` | license token inline (alternative to the file) |
| `SAP_LICENSE_CACHE_FILE` | path for renewed tokens (silent renewal cache); default `versino.renewed` next to the license/binary |
| `SAP_INSTALL_IDENTITY_PATH` | path of the installation identity (`install_identity.json`); default relative to the working directory — set a persistent path in containers (read-only rootfs) |
| `SAP_TIME_ANCHOR_PATH` | monotonic time anchor against clock roll-back. **On by default** since 3.8.1: the anchor file sits next to `versino.key`. Set a path to move it, or set it to an empty value to switch it off (read-only containers) |
| `SAP_ENROLLMENT_TOKEN` | phone-home/auto-renewal — **normally not needed** (the token is baked into `versino.key`). Only as an override for test/staging |
| `SAP_LICENSE_VALIDATION_URL` | override for the built-in validation endpoint (test/staging). **Must be `https`** — the request carries the customer id and the seat count, so plain `http` to a remote host is refused; only `127.0.0.1`, `::1` and `localhost` may be plain. The enrolment address is derived from this URL's directory, so keep the path intact |

Phone-home / automatic subscription renewal (the normal case): see
[lizenz.md](lizenz.md).

## Security notes
- `SAP_OPERATION_MODE=READ_ONLY` as the default; `READ_WRITE` only when write
  access is really wanted. A read-only instance does not even show the write
  tools to the LLM client, so the assistant cannot try them.
- `SAP_DISABLE_INLINE_LOGIN=true` makes sure SAP credentials never enter the
  LLM context (sign-in only via dialog, sign-in card or web UI). It is the
  default.
- The browser login is hardened out of the box: the sign-in link carries the
  ticket in the URL **fragment** (`…/login#t=…`, never in server or proxy logs);
  after `connect(ticket=…)` the ticket is retired and a fresh session value is
  returned; failed sign-ins are throttled per address and every attempt is
  written to the audit log (user, CompanyDB, source address, outcome — never
  the password); sessions end after `SAP_SESSION_MAX_SECONDS` (8 h), and a session
  addressed by a browser-login handle after `SAP_TICKET_SESSION_MAX_SECONDS` (1 h) —
  the shorter limit wins.
- Behind a reverse proxy set `SAP_TRUSTED_PROXIES` so the throttle sees real
  client addresses, and add the proxy-side limits from
  [installation-zentral.md](installation-zentral.md).
- `sapb1-mcp doctor` reads the test password from **`SAP_DOCTOR_PASSWORD`**, not
  from `--password`: a password on the command line is visible in the process list
  and, with command-line auditing on, in the Windows event log, where it outlives the
  installation. The flag still works but warns. The variable is meant for the single
  `doctor` call (the installer sets it for that child process only) — it does not
  belong in the `.env`.
- For network operation put TLS in front (native or reverse proxy).
- The bundled FastMCP library would otherwise ask pypi.org for a newer version at
  start. The server switches that check off: `FASTMCP_CHECK_FOR_UPDATES` counts as
  `off` unless the `.env` says otherwise (`stable` or `prerelease` switches it back
  on). An air-gapped install thus makes no network calls of its own; connections
  go only to the Service Layer, IdP/SLD and, where set up, the license endpoint
  (phone-home).

## Logging

The server logs to three places, all as JSON lines:

| Where | What | Level |
|---|---|---|
| **stderr** (console window; the journal under systemd) | every server event | `SAP_LOG_LEVEL` (default `INFO`) |
| `sapb1-mcp.log` | warnings and errors, failed sign-ins and refused writes included | always `WARNING` and above; 1 MB cap |
| `sapb1-mcp-audit.log` | the audit trail only: sign-ins, executed and refused writes, write confirmations — successful ones included | always `INFO` and above; 8 MB cap |

When a file reaches its cap the oldest entries are pruned automatically. Both
files live in `%APPDATA%\Versino\sapb1-mcp\` (Linux: `~/.config/Versino/sapb1-mcp/`);
under the Windows service in `<installation folder>\logs\Versino\sapb1-mcp\`. The
path is fixed so support always knows where to look. The Windows service does
not keep stderr, so there the two files are the only record.
