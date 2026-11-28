<!-- translation-of: konfiguration.md@ec10e085948f -->

# Konfigurace (`.env`)

> 🌐 [English](konfiguration.md) · [Deutsch](konfiguration.de.md) · **Česky**

Server čte konfiguraci instance ze souboru `.env` vedle binárky
(nebo přes `--env-file`). Nepatří sem **žádné přihlašovací údaje koncových
uživatelů** — jen nastavení instance. Každý uživatel se přihlašuje sám za běhu.

## Minimální konfigurace
Komentáře patří na **vlastní řádek** — **nikdy** za hodnotu na stejný řádek
(inline komentáře mohou podle parseru hodnotu zkomolit).
```ini
# URL Service Layeru vaší instance SAP B1
SAP_BASE_URL=https://vas-sap-host:50000/b1s/v2/

# Vybíratelné CompanyDB (jedna nebo více, oddělené čárkou)
SAP_DATABASES=SBO_VaseFirma

# Přihlašovací režim: "basic" (uživatel/heslo) nebo "bearer" (browser SSO při
# aktivním IAM) — nastavení viz sso-keycloak.cs.md
SAP_AUTH_MODE=basic

# Přístupový režim: READ_ONLY nebo READ_WRITE
SAP_OPERATION_MODE=READ_ONLY

# Jen při self-signed SL certifikátu nebo vlastní CA: její certifikát CA
# (PEM); ověřování certifikátu zůstane zapnuté
# SAP_CA_BUNDLE=C:\sapb1-mcp\sap-ca.pem
# Nouzové řešení jen pro testovací systémy, vypíná ověřování:
# SAP_ALLOW_SELF_SIGNED_CERT=true

# Veřejná adresa této instance — potřebná pro browser-login (Claude Desktop).
# Lokálně: http://127.0.0.1:8000 (port musí sedět se spuštěním serveru); v síti HTTPS URL.
SAP_PUBLIC_URL=http://127.0.0.1:8000

# Phone-Home / automatické obnovení předplatného běží automaticky (enrollment token
# je zapečený ve versino.key — sem se nic nezadává). Override jen pro test/staging:
# SAP_ENROLLMENT_TOKEN=<override-token>
```

## Service Layer
| Proměnná | Výchozí | Význam |
|---|---|---|
| `SAP_BASE_URL` | – | URL Service Layeru, např. `https://host:50000/b1s/v2/` |
| `SAP_DATABASES` | – | Vybíratelné CompanyDB (seznam oddělený čárkou) |
| `SAP_OPERATION_MODE` | `READ_ONLY` | `READ_ONLY` nebo `READ_WRITE`. V režimu `READ_ONLY` se zápisové nástroje (`sap_create`, `sap_update`, `sap_delete`, `sap_action`) **vůbec nenabízejí**; `sap_attachment` zůstává pro `info`/`download` a nahrávání odmítá a `sap_deploy_queries` si ponechá zkušební běh (odmítne se jen skutečné nasazení). Po změně režimu server restartujte (LLM klient načte seznam nástrojů znovu při dalším připojení). Které nástroje existují, závisí navíc na edici licence → [lizenz.cs.md](lizenz.cs.md) |
| `SAP_ALLOW_SELF_SIGNED_CERT` | `false` | akceptovat self-signed certifikát SL/IdP **bez ověření** (ověřování vypnuté, `doctor` varuje). Lépe: `SAP_CA_BUNDLE` |
| `SAP_CA_BUNDLE` | – | soubor CA (PEM), který podepsal certifikáty SL/IdP/SLD. Ověřování zůstává zapnuté a této CA důvěřuje navíc k systémovým CA. Chybějící nebo nečitelný soubor zastaví start |
| `SAP_MAX_PAGE_SIZE` | `200` | max. řádků na stránku |
| `SAP_MAX_CONCURRENT_REQUESTS` | `10` | paralelní SL požadavky |
| `SAP_TIMEOUT_SECONDS` | `60` | HTTP timeout požadavků na Service Layer |
| `SAP_IDLE_LOGOUT_SECONDS` | `1500` | nečinnost, po které se uživatelská relace automaticky odhlásí |
| `SAP_LOG_LEVEL` | `INFO` | úroveň logu konzole / protokolu služby (`DEBUG`, `INFO`, `WARNING`, `ERROR`). Nezávisle na tom si soubor logu ponechává `WARNING` a výše, auditní soubor `INFO` a výše (včetně úspěšných přihlášení, zápisů a potvrzení). `DEBUG` platí jen pro server samotný; knihovny třetích stran zůstávají na `INFO` — jejich debug trace obsahuje cookie relace SAP. `DEBUG` vypisuje na konzoli každý požadavek na Service Layer včetně URL a hodnot filtrů (obchodní data) — ne pro sdílené terminály. Neznámá hodnota se s varováním vrátí na `INFO` |
| `SAP_SESSION_MAX_SECONDS` | `28800` | absolutní délka uživatelské relace (8 h) navíc k odhlášení při nečinnosti; poté je asistent vyzván znovu zavolat `connect`. `0` = bez omezení |
| `SAP_PHONE_HOME_INTERVAL_SECONDS` | `3600` | interval licenční kontroly phone-home |
| `SAP_DB_SERVER_TYPE` | _auto_ | přepsat typ databáze (`HANA` / `MSSQL`); běžně rozpoznán automaticky — nastavte jen při chybné detekci |
| `SAP_AUTO_DEPLOY_QUERIES` | `true` | nasadit dodávané reporty při prvním připojení dané CompanyDB |
| `SAP_READ_ONLY_DEPLOY_QUERIES` | `false` | nasadit reporty i v režimu čtení (při připojení a přes `sap_deploy_queries`); zapisuje se jen do `SQLQueries`, všechny ostatní zápisy zůstávají zakázané a zápisové nástroje skryté |

### Dodávané reporty
Server při **prvním připojení** dané CompanyDB sám nasadí své hotové reporty
(dotazy `AI_*` v `SQLQueries`) — jednou za běh serveru. Předpoklady:
`SAP_OPERATION_MODE=READ_WRITE`, B1 uživatel, který smí vytvářet dotazy, a edice,
která reporty umí spustit. V režimu čtení (`READ_ONLY`) se to přeskočí a u edice
pro kmenová data (BASIC) také — `sap_curated_query` tam není k dispozici, reporty
by tedy ležely nepoužitelné ve vašich `SQLQueries`. Vše ostatní funguje beze
změny. Vlastní napsané dotazy `AI_*` se nikdy nepřepíší —
a ani dodaný dotaz, který jste v SAP změnili: server změnu pozná, dotaz nechá
být a nahlásí ho jako *upravený*. Chcete-li dodanou verzi zpět, dotaz smažte;
nejbližší připojení ho obnoví. (Dotaz změněný před touto verzí nelze poznat a
při změně v novém vydání se naposledy aktualizuje.) V případě potřeby lze
nasazení v chatu cíleně spustit (`sap_deploy_queries`) nebo vypnout přes
`SAP_AUTO_DEPLOY_QUERIES=false`.

**Instance v režimu čtení:** s `SAP_READ_ONLY_DEPLOY_QUERIES=true` se reporty
nasadí i v režimu `READ_ONLY`. Zapisovat se smí jen do `SQLQueries`; zápisové
nástroje zůstávají skryté a každý jiný zápis je odmítnut. Nasadí se i vaše vlastní
reporty `AI_` ze Správce dotazů (viz níže) — stále jen pro čtení, ale viditelné pro
každého uživatele asistenta dané firemní databáze. Uživatel SAP, který se připojuje,
potřebuje právo vytvářet dotazy.

### Vlastní reporty (SAP Query Manager)
Reporty upravujete nebo přidáváte ve **Správci dotazů (Query Manager) SAP B1** —
bez souborů, bez vývojáře. Kdo to smí, určuje oprávnění SAP pro Správce dotazů;
nástroje chatu tam zapisovat nemohou.

- **Úprava dodaného reportu:** ve Správci dotazů uložte kopii pod přesně stejným
  názvem (např. `AI_Vertrieb_umsatz_kunde`) a upravte ji — třeba doplňte
  potřebné UDF. Vaše verze pak nahradí dodanou. Pokud pozdější vydání dodaný
  report změní, vaše verze zůstane a server ji nahlásí jako *zastaralou* —
  můžete porovnat a převzít, co chcete.
- **Nový report:** uložte ho ve Správci dotazů pod názvem začínajícím na `AI_`
  (písmena, číslice, podtržítka). Kategorie nehraje roli; dotazy bez prefixu se
  ignorují.
- **Zpět k dodané verzi:** smažte svou kopii ve Správci dotazů. Nový report tam
  smazaný se odstraní také.
- **Viditelné pro všechny:** dotaz `AI_` ve Správci dotazů se stane reportem,
  který může spustit každý uživatel asistenta této firemní databáze — oprávnění
  pro Správce dotazů proto držte úzké.
- **Projeví se** při příštím startu serveru, nebo hned, když v chatu řeknete
  „nasaď reporty" (`sap_deploy_queries`; náhled ukáže, co by se změnilo, aniž by
  cokoli zapsal).

Pravidla, kontrolovaná u každého dotazu — odmítnutý dotaz se nahlásí s důvodem,
všechny ostatní se nasadí:
- Parametry jako `/*#Name#*/`, ne `[%0]`.
- Pojmenujte sloupce — `SELECT *` Service Layer nepovoluje.
- Jen tabulky uvolněné pro SQL Service Layeru; uživatelské tabulky (`@…`) nejsou
  standardně uvolněné.
- `TOP n` ve vlastním reportu platí (např. „10 nejlepších zákazníků" vrátí
  10 řádků).

Ověřeno na SAP HANA. Na Microsoft SQL Server tato cesta zatím není otestovaná
— zkopírovaný report tam jednou vyzkoušejte otázkou v chatu, než se na něj
spolehnete.

## Autentizace
| Proměnná | Význam |
|---|---|
| `SAP_AUTH_MODE` | `basic` (uživatel/heslo přímo na SL) nebo `bearer` (browser SSO s PKCE, token při každém volání — od FP 2208 s tokeny SAP Authentication Serveru; pokud tokeny vydává vlastní Identity Provider, viz poznámka v sso-keycloak.cs.md) |
| `SAP_DISABLE_INLINE_LOGIN` | přihlášení jen přes dialog, přihlašovací kartu nebo web UI, nikdy jako argument v chatu. **Výchozí `true`** v každém režimu; `false` jen jako vědomé opt-in (`doctor` varuje u síťových instalací) |
| `SAP_LOGIN_DOMAIN` | doména, která se při přihlášení předřadí uživatelskému jménu zadanému bez zpětného lomítka, např. `CLOUDIAX` udělá z `c12345` jméno `CLOUDIAX\c12345` (hostované SAP, kde každý účet nese doménu). Jen název, bez lomítka. Zadá-li uživatel doménu sám, zůstane tak, jak ji napsal. Prázdné (výchozí) = vypnuto |
| `SAP_WEB_LOGIN_AUTO_CLOSE` | po úspěšném přihlášení v prohlížeči stránka sama zavře svou kartu, uživatel je rovnou zpět v chatu (výchozí `true`). Platí pro přihlašovací odkaz z chatu; kde to prohlížeč odmítne (návrat ze SSO, vestavěné prohlížeče, karta s historií), zůstane stránka s tiketem jako dosud. `false` stránku vždy ponechá, např. aby správce hesel mohl nabídnout uložení |
| `SAP_WEB_THEME` | vzhled stránek v prohlížeči: `versino` (výchozí) nebo `cloudiax` (vzhled partnera). Neznámá hodnota zastaví start a vypíše povolené. Viz branding.cs.md |
| `SAP_WRITABLE_ENTITIES` | typy objektů, které smí asistent vůbec zapisovat, oddělené čárkou (např. `Orders,BusinessPartners`); `*unbound*` povolí servisní akce, `Attachments2` nahrávání příloh. Prázdné (výchozí) = všechny. Chybná položka zastaví start. Viz sicherheit-ki.cs.md |
| `SAP_WRITES_PER_HOUR` | zápisy na uživatele SAP a hodinu přes asistenta (výchozí `100`, `0` = vypnuto). Viz sicherheit-ki.cs.md |
| `SAP_WRITE_CONFIRMATION` | zápisy, které proběhnou až po potvrzení: názvy nástrojů (`delete`), akce (`Cancel`) nebo typy objektů (`Invoices`), oddělené čárkou. Nejprve se ptá dialog chatovacího klienta, pak karta v chatu, jinak stránka v prohlížeči, která vyžaduje `SAP_PUBLIC_URL`. Prázdné (výchozí) = bez potvrzení. Viz sicherheit-ki.cs.md |
| `SAP_BRANDING_DIR` | složka s `branding.json` a/nebo logem pro stránky v prohlížeči (barvy, texty, patička). Bez zadání: složka `branding` vedle binárky. Čte se při startu; chyba v ní start zastaví. Viz branding.cs.md |
| `SAP_ALLOWED_CLIENTS` | adresy/sítě (IP/CIDR, oddělené čárkou), které smějí server vůbec oslovit. Prázdné (výchozí) = každý, kdo dosáhne na port. **Není to autentizace** — přihlášení zůstává uživatel/heslo/databáze; jen to odstraní otevřený internet. Překlep ukončí start a pojmenuje záznam |
| `SAP_TICKET_SESSION_MAX_SECONDS` | absolutní životnost relace oslovené klíčem z přihlášení v prohlížeči, v sekundách (výchozí `3600`, `0` = vypnuto). Tento klíč putoval chatem a předává se při každém volání, je proto omezen přísněji než `SAP_SESSION_MAX_SECONDS`; platí kratší z obou. Uživatelé se poté znovu přihlásí přes `connect` |
| `SAP_TRUSTED_PROXIES` | adresy reverse proxy (IP/CIDR, oddělené čárkou), jejichž `X-Forwarded-For` server důvěřuje pro omezení přihlášení a audit log — např. `127.0.0.1`, když nginx běží na stejném stroji. Prázdné = za klienta se bere socket peer (za proxy by to byla proxy sama, celá kancelář by pak sdílela jedno počítadlo). Záznam pro vše (`0.0.0.0/0`, `::/0`) je při startu odmítnut: důvěřovat všem by znamenalo, že si každý klient může na každý požadavek nárokovat novou adresu — omezovač by byl vypnutý |
| `SAP_LOGIN_MAX_FAILURES` | neúspěšná přihlášení z jedné adresy během `SAP_LOGIN_WINDOW_SECONDS`, než je adresa pozastavena (výchozí `10`); pauza začíná na 30 s a zdvojnásobuje se až do 15 min, úspěšné přihlášení ji vynuluje |
| `SAP_LOGIN_WINDOW_SECONDS` | okno pro `SAP_LOGIN_MAX_FAILURES` (výchozí `900`) |
| `SAP_TICKET_ISSUE_PER_MINUTE` | globální strop přihlašovacích odkazů pro prohlížeč za minutu (výchozí `60`) — chrání neautentizovanou cestu před záplavou |
| `SAP_TLS_CERT_FILE` | serverový certifikát (PEM) pro příchozí HTTPS — společně se `SAP_TLS_KEY_FILE`; jinak HTTP |
| `SAP_TLS_KEY_FILE` | privátní klíč (PEM) pro příchozí HTTPS |
| `SAP_TLS_KEY_PASSWORD` | heslo šifrovaného TLS klíče (volitelné) |
| `SAP_TLS_MIN_VERSION` | minimální verze TLS pro příchozí HTTPS: `1.2` (výchozí) nebo `1.3` |
| `SAP_TLS_CIPHERS` | pevný OpenSSL cipher string (jen TLS 1.2; prázdné = bezpečné výchozí) |
| `SAP_TLS_CLIENT_CA_FILE` | klientská CA (PEM) → vynutí klientské certifikáty (mTLS) |
| `SAP_BIND_HOSTS` | bind adresy, oddělené čárkou (výchozí: všechna rozhraní/`0.0.0.0`; `--host` na příkazové řádce má přednost) |
| `SAP_LANG` | jazyk všech textů na straně serveru (start exe, `doctor`, web login včetně výsledkových/chybových hlášení, chyby ověření): `de` (výchozí), `en`, `cs`. Řízený instalátor sem zapíše jazyk zvolený v jeho dialogu. Odpovědi asistenta v chatu automaticky sledují jazyk uživatele |
| `SAP_PUBLIC_URL` | veřejná HTTPS URL instance (fallback web-login; **povinné při `bearer`** — cíl přesměrování `…/callback`) |
| `SAP_UPLOAD_MAX_MB` | max. velikost souboru pro nahrání přílohy v MB (výchozí `25`; nahrání v prohlížeči, `source_url`, `file_path`) — viz [anhaenge.cs.md](anhaenge.cs.md) |
| `SAP_ATTACHMENT_URL_ALLOWLIST` | hostitelé, ze kterých smí `sap_attachment` stáhnout `source_url`, oddělené čárkou (`host` nebo `*.domain`; prázdné = vypnuto) |
| `SAP_ATTACHMENT_DIR` | adresář, pod kterým smí `sap_attachment` číst `file_path` (prázdné = vypnuto) |

### Jen při `SAP_AUTH_MODE=bearer`

Browser SSO s PKCE — heslo se k MCP nikdy nedostane. Povinné jsou
`SAP_PUBLIC_URL` a údaje klienta z Extension Single Sign-On Manageru:

| Proměnná | Význam |
|---|---|
| `SAP_IDP_CLIENT_ID` | Client-ID registrovaného Web App klienta (`b1-ext-…`) |
| `SAP_IDP_CLIENT_SECRET` | příslušný Client-Secret (zobrazí se jen jednou) |
| `SAP_SLD_URL` | adresa SLD (např. `https://host:40000`) — u varianty A **nutná** pro zjištění CompanyID; zároveň automaticky zjistí všechny IdP endpointy |
| `SAP_COMPANY_IDS` | jen **varianta B** (vlastní Identity Provider): CompanyID poznamenaná při tenant-bindingu, pro každou databázi, formát `DB:ID`, více oddělených čárkou (`SBO_PROD:1,SBO_TEST:2`). Musí pokrýt **všechny** databáze ze `SAP_DATABASES`. Nahrazuje dotaz na SLD — port 40000 pak není potřeba |
| `SAP_IDP_TOKEN_URL` | token endpoint — potřeba jen pokud nemá proběhnout automatické zjištění přes `SAP_SLD_URL` |
| `SAP_IDP_AUTHORIZE_URL` | volitelné; odvozuje se z token URL. **Povinné**, pokud Identity Provider není Keycloak (Entra ID, Okta) |
| `SAP_IDP_SCOPE` | volitelné, výchozí `openid`. Rozšířené scopy nastavit jen, pokud jsou klientovi přiřazené |
| `SAP_IDP_END_SESSION_URL` / `SAP_IDP_JWKS_URL` | volitelné (odhlášení/centrální logout); rovněž součástí automatického zjištění |
| `SAP_IDP_ISSUER` / `SAP_IDP_REVOCATION_URL` | volitelné (vydavatel tokenu / odvolání tokenu); běžně se zjistí automaticky přes `SAP_SLD_URL` — nastavte jen při nutnosti přepsat automatiku |

Dřívější názvy `SAP_KEYCLOAK_*` stále platí (stejný význam).
Redirect URI `<SAP_PUBLIC_URL>/callback` musí být uložená u klienta (Extension
Single Sign-On Manager). Kompletní návod včetně kroků na straně SAP:
[sso-keycloak.cs.md](sso-keycloak.cs.md).

## Licence
| Proměnná | Význam |
|---|---|
| `SAP_LICENSE_FILE` | cesta k `versino.key` — **není potřeba**, pokud soubor leží vedle binárky (auto-discovery) |
| `SAP_LICENSE` | licenční token přímo (alternativa k souboru) |
| `SAP_LICENSE_CACHE_FILE` | cesta pro obnovené tokeny (tichá cache obnovy); výchozí `versino.renewed` vedle licence/binárky |
| `SAP_INSTALL_IDENTITY_PATH` | cesta identity instalace (`install_identity.json`); výchozí relativně k pracovnímu adresáři — v kontejnerech (read-only rootfs) nastavte trvalou cestu |
| `SAP_TIME_ANCHOR_PATH` | monotónní časová značka proti vrácení hodin. **Od 3.8.1 zapnuto ve výchozím stavu**: soubor leží vedle `versino.key`. Cesta ji přesune, prázdná hodnota ji vypne (kontejnery jen pro čtení) |
| `SAP_ENROLLMENT_TOKEN` | phone-home/auto-renewal — **obvykle není potřeba** (token je zapečený ve `versino.key`). Jen jako override pro test/staging |
| `SAP_LICENSE_VALIDATION_URL` | override vestavěného validačního endpointu (test/staging). **Musí být `https`** — požadavek nese číslo zákazníka a počet seatů, prosté `http` na vzdálený host je odmítnuto; nešifrovaně jsou povoleny jen `127.0.0.1`, `::1` a `localhost`. Adresa pro enrollment se odvozuje z adresáře této URL — cestu proto ponechte beze změny |

Phone-Home / automatické obnovení předplatného (běžný případ): viz [lizenz.cs.md](lizenz.cs.md).

## Bezpečnostní upozornění
- `SAP_OPERATION_MODE=READ_ONLY` jako výchozí; `READ_WRITE` jen pokud je zápis
  skutečně žádoucí. Instance jen pro čtení zápisové nástroje LLM klientovi vůbec
  nezobrazí, asistent se je tedy ani nemůže pokusit použít.
- `SAP_DISABLE_INLINE_LOGIN=true` zajistí, že se SAP přihlašovací údaje nikdy
  nedostanou do kontextu LLM (přihlášení jen přes dialog, přihlašovací kartu nebo
  web UI). Je to výchozí nastavení.
- Přihlášení v prohlížeči je zabezpečené už ve výchozím stavu: přihlašovací odkaz
  nese ticket ve **fragmentu** URL (`…/login#t=…`, nikdy v logu serveru ani
  proxy); po `connect(ticket=…)` je ticket vyřazen a vrácena nová hodnota relace;
  neúspěšné pokusy jsou omezovány podle adresy a každý pokus se zapisuje do audit
  logu (uživatel, CompanyDB, zdrojová adresa, výsledek — nikdy heslo); relace končí
  po `SAP_SESSION_MAX_SECONDS` (8 h) a relace oslovená klíčem z přihlášení v
  prohlížeči po `SAP_TICKET_SESSION_MAX_SECONDS` (1 h) — platí kratší mez.
- Za reverse proxy nastavte `SAP_TRUSTED_PROXIES`, aby omezení vidělo skutečné
  adresy klientů, a doplňte limity na straně proxy z
  [installation-zentral.cs.md](installation-zentral.cs.md).
- `sapb1-mcp doctor` čte testovací heslo z **`SAP_DOCTOR_PASSWORD`**, nikoli z
  `--password`: heslo na příkazové řádce je vidět v seznamu procesů a při zapnutém
  auditu příkazové řádky i v protokolu událostí Windows, kde přežije instalaci.
  Přepínač stále funguje, ale varuje. Proměnná platí pro jediné volání `doctor`
  (instalátor ji nastavuje jen pro tento podproces) — do `.env` nepatří.
- Pro síťový provoz zapnout TLS (nativně v MCP, nebo reverse proxy).
- Přibalená knihovna FastMCP by se jinak při startu ptala pypi.org na novější
  verzi. Server tuto kontrolu vypíná: `FASTMCP_CHECK_FOR_UPDATES` platí jako `off`,
  dokud `.env` neříká jinak (`stable` nebo `prerelease` ji opět zapne). Air-gapped
  instalace tak nedělá žádná vlastní síťová volání; spojení vedou jen na Service
  Layer, IdP/SLD a, je-li nastaven, na licenční endpoint (phone-home).

## Logování

Server zapisuje na tři místa, vždy jako JSON řádky:

| Kam | Co | Úroveň |
|---|---|---|
| **stderr** (okno konzole; pod systemd žurnál) | každá událost serveru | `SAP_LOG_LEVEL` (výchozí `INFO`) |
| `sapb1-mcp.log` | varování a chyby, včetně neúspěšných přihlášení a odmítnutých zápisů | vždy `WARNING` a výše; limit 1 MB |
| `sapb1-mcp-audit.log` | jen auditní stopa: přihlášení, provedené a odmítnuté zápisy, potvrzení zápisů — i ta úspěšná | vždy `INFO` a výše; limit 8 MB |

Dosáhne-li soubor svého limitu, nejstarší záznamy se automaticky odstraní. Oba
soubory leží v `%APPDATA%\Versino\sapb1-mcp\` (Linux: `~/.config/Versino/sapb1-mcp/`);
u služby Windows v `<instalační složka>\logs\Versino\sapb1-mcp\`. Cesta je pevná,
aby ji podpora vždy znala. Služba Windows stderr neuchovává, tam jsou oba soubory
jediným záznamem.
