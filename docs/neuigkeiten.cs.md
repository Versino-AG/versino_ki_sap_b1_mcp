<!-- translation-of: neuigkeiten.md@d6172d357f2d -->
# Novinky

> 🌐 [English](neuigkeiten.md) · [Deutsch](neuigkeiten.de.md) · **Česky**

Nejdůležitější změny v každé verzi, jednoduše. Běžící verzi ukáže
`sapb1-mcp --version` a asistent ji zná také (zeptejte se *„Jaká verze běží?"*).

## 3.11.3 — 2026-12-22

- **Bezpečnostní aktualizace dokumentační knihovny.** Knihovna docutils, kterou
  server používá pouze nepřímo přes svůj nástroj příkazového řádku, se
  aktualizuje z verze 0.22.4 na 0.23.2 a uzavírá tím dvě zveřejněné zranitelnosti
  (CVE-2026-144963 a CVE-2026-144966). Server dotčené výstupní formáty nepoužívá,
  takže na vaší straně není třeba nic dělat; na chování nástrojů se nic nemění.

## 3.11.2 — 2026-12-17

- **Přihlášení přes přihlašovací službu SAP nyní startuje spolehlivě.** Pokud
  nastavíte pouze `SAP_SLD_URL` a vynecháte adresu URL tokenu, server už při
  spuštění nekončí se zprávou o neúplné konfiguraci; přihlašovací koncové body
  vyhledá sám. ID klienta a tajný klíč klienta jsou i nadále povinné. Pokud se
  vyhledání nezdaří, spouštěcí zpráva na to nyní upozorní srozumitelně.
- **Nástroje sdělují vašemu chatovacímu klientovi, co dělají.** Každý nástroj
  nyní uvádí, zda pouze čte, nebo také mění data, takže klient se může na
  oprávnění ptát rozumněji. Na chování nástrojů se nic nemění.

## 3.11.1 — 2026-12-01

- **Bezpečnostní aktualizace nástrojů pro sestavení.** Nástroj uv je pevně
  nastaven na verzi bez známé slabiny v dodávaném úložišti certifikátů. Server,
  který provozujete, se nemění; stávající instalace nemusí nic dělat.

## 3.11.0 — 2026-11-26

- **Heslo už do chatu nepatří.** Uživatele a heslo už ve výchozím stavu nelze
  zadat do chatu. Přihlaste se přes dialog chatovacího klienta, přihlašovací
  kartu v chatu nebo přihlašovací odkaz v prohlížeči; tyto cesty fungují jako
  obvykle. Správci mohou starý způsob znovu zapnout pomocí
  `SAP_DISABLE_INLINE_LOGIN=false`; nedoporučujeme to
  → [konfiguration.cs.md](konfiguration.cs.md).
- **Ověřování self-signed certifikátů místo jeho vypnutí.** Uveďte soubor CA
  (PEM) svého Service Layer jako `SAP_CA_BUNDLE`; řízený instalátor se na něj
  ptá na vlastní stránce. Ověřování certifikátu zůstane zapnuté
  → [installer.cs.md](installer.cs.md).
- **Úplnější auditní soubor.** `sapb1-mcp-audit.log` nyní zaznamenává i úspěšná
  přihlášení a provedené změny, nejen neúspěchy.
- **Vypršelé relace se zavřou samy**, i když je už nikdo nepoužívá; heslo
  nezůstává v paměti.
- **Žádná kontrola aktualizací při startu.** Server se při startu už neptá
  internetu na novější verzi.

## 3.10.3 — 2026-11-28

- **Bezpečnostní aktualizace vývojářských nástrojů.** Tři pomocné knihovny,
  které se používají jen při sestavování a kontrole softwaru, byly aktualizovány
  na opravené verze. Program, který u vás běží, je beze změny a chová se přesně
  jako ve verzi 3.10.2.

## 3.10.2 — 2026-11-16

- **Přihlášení na kartě v chatu.** V Claude Desktop a claude.ai se přímo v chatu
  objeví malá přihlašovací karta: vyberte databázi, zadejte uživatele a heslo,
  hotovo. Přihlašovací údaje jdou na server, nikdy k asistentovi. Pokud se karta
  neobjeví, asistent vám jako obvykle dá přihlašovací odkaz.
- **Potvrzení změn na kartě.** Změny, pro které jste nastavili potvrzení
  (`SAP_WRITE_CONFIRMATION`, např. `delete,Close,Cancel,Reopen`), se nyní ptají
  na kartě v chatu s tlačítky **Provést změnu** a **Zahodit**.
- **Už žádné „pokračuj“.** Po přihlášení nebo rozhodnutí na kartě asistent
  pokračuje sám. Staré karty v chatu ukazují jen to, co se stalo, a nic
  nenabízejí dvakrát.

## 3.10.1 — 2026-11-05

- **Asistent opět vidí své nástroje.** Od verze 3.9.0 program chatovacímu
  klientovi nehlásil žádné nástroje, ani `connect`; vypadalo to, jako by SAP
  nebyl dostupný. Opraveno; ve vašem nastavení se nic nemění.

## 3.10.0 — 2026-10-30

- **Ochrana před pokyny skrytými v datech SAP.** Asistent čte poznámky, texty
  položek a komentáře a takový text může obsahovat pokyny. Server nyní každý
  výsledek dotazu označí pro model jako data a odstraní skryté znaky. Viditelný
  text se nemění → [sicherheit-ki.cs.md](sicherheit-ki.cs.md).
- **Omezení toho, co smí asistent zapisovat.** `SAP_WRITABLE_ENTITIES` uvádí typy
  objektů, které smí asistent měnit; vše ostatní se odmítne.
  `SAP_WRITES_PER_HOUR` omezuje zápisy na uživatele (výchozí 100).
- **Potvrzení vybraných změn.** S `SAP_WRITE_CONFIRMATION`, například
  `delete,Cancel`, čekají tyto změny na potvrzení, které přesně ukazuje, co se
  zapíše: v dialogu chatovacího klienta, nebo na stránce v prohlížeči, pokud
  klient dialog nezobrazí.

## 3.9.0 — 2026-10-26

- **Stránky v prohlížeči ve vlastním vzhledu.** Vedle serveru vytvořte složku
  `branding` se svým logem, barvami a texty a ponesou je přihlášení, výběr
  databáze, potvrzení i nahrání. Změna nepotřebuje novou verzi, stačí restart
  → [branding.cs.md](branding.cs.md).
- **Stránky v jazyce prohlížeče.** Stránky nyní mluví anglicky, německy nebo
  česky podle toho, co prohlížeč žádá. Zprávy v chatu zůstávají v `SAP_LANG`.
- **Vzhledy pro partnery.** `SAP_WEB_THEME=cloudiax` přepne na vzhled Cloudiax.

## 3.8.7 — 2026-10-15

- **V provozu se nic nemění.** Tato verze pochází z nového sestavovacího
  prostředí; program se chová přesně jako 3.8.6, aktualizace je tedy volitelná.
- **Ke stažení je přiložen seznam všech součástí.**
  `sapb1-mcp-3.8.7.cdx.json` uvádí každou knihovnu v programu včetně její
  verze. Vaše IT podle něj může ověřit, zda se vás týká zveřejněné bezpečnostní
  upozornění.

## 3.8.6 — 2026-10-08

- **Přihlášení jen uživatelským jménem.** U hostovaného SAP nese každý účet
  doménu (`CLOUDIAX\c12345`). S `SAP_LOGIN_DOMAIN` v `.env` ji server doplní za
  vás — stačí `c12345`. Kdo doménu stejně zadává, zůstane tak, jak ji napsal
  → [konfiguration.cs.md](konfiguration.cs.md).
- **Karta s přihlášením se sama zavře.** Po úspěšném přihlášení jste rovnou zpět
  v chatu. Kde to prohlížeč nedovolí, stránka zůstane jako dosud;
  `SAP_WEB_LOGIN_AUTO_CLOSE=false` ji ponechá vždy
  → [konfiguration.cs.md](konfiguration.cs.md).
- **Vlastní sestavy ze Správce dotazů se zobrazují jako vaše.** Jejich název a
  popis se k asistentovi dostanou filtrované a označené jako zákaznická data a
  kopie dodávané sestavy se už nevydává za dodávanou.

## 3.8.5 — 2026-10-06

- **Druhý odkaz pro nahrání nebo přihlášení otevře druhý odkaz.** Dříve mohla
  stránka zůstat u prvního — v běžné záložce prohlížeče a hlavně v integrovaném
  prohlížeči Claude Cowork. Každý odkaz má nyní vlastní adresu.

## 3.8.4 — 2026-10-02

- **Reporty i v režimu čtení.** S `SAP_READ_ONLY_DEPLOY_QUERIES=true` instance v
  režimu `READ_ONLY` sama nasadí reporty — i vaše vlastní ze Správce dotazů.
  Zapisuje se jen do úložiště reportů; každá jiná změna v SAP zůstává zakázaná
  → [konfiguration.cs.md](konfiguration.cs.md).

## 3.8.3 — 2026-09-30

- **Odmítnutá licence je vysvětlena místo „Internal Server Error".** Když
  licenční server instalaci odmítne nebo jsou obsazena všechna místa, řekne to
  teď přihlašovací stránka. Pro nejčastější případ — instalace je registrovaná
  pro jiného zákazníka než nyní uložená licence — uvede řešení
  → [troubleshooting.cs.md](troubleshooting.cs.md).

## 3.8.2 — 2026-09-30

- **Úprava reportů ve Správci dotazů SAP.** Dodaný report tam zkopírujte pod
  stejným názvem, doplňte potřebné pole (např. UDF), uložte — asistent použije
  vaši verzi. Nové reporty fungují stejně → [konfiguration.cs.md](konfiguration.cs.md).
- **Bezpečné odebrání řádků dokladu.** *„Odeber řádek 3 z nabídky 4711"* teď
  funguje u otevřených nabídek, zakázek a nákupních dokladů, prodejní kusovník
  jako celek → [erste-schritte.cs.md](erste-schritte.cs.md).
- **Druhá příloha už nenahradí první** a jeden odkaz pro nahrání přijme více
  souborů → [anhaenge.cs.md](anhaenge.cs.md).
- **Místo se znovu uvolní** po 30 minutách nečinnosti, i když byl klient jen
  zavřen → [lizenz.cs.md](lizenz.cs.md).
- **Sériová čísla na skladě podle skladu** jako nový report; změny dokladů už
  neselhávají na falešném „od načtení změněno".

## 3.8.1 — 2026-09-21

- **Bezpečnostní zpevnění** přihlášení, nahrávání a kontroly licence.
- **Běžící verze je vidět**: `--version`, úvodní zpráva a nápověda asistenta.
- **Relace přes přihlášení v prohlížeči končí po jedné hodině** (místo osmi)
  — pak se znovu přihlaste přes `connect`.
- **`SAP_ALLOWED_CLIENTS`** omezuje, které adresy se k serveru vůbec dostanou
  → [konfiguration.cs.md](konfiguration.cs.md).
- **Ochrana hodin pro licenci je ve výchozím stavu zapnutá**; soubor kotvy leží
  vedle `versino.key` → [lizenz.cs.md](lizenz.cs.md).
