<!-- translation-of: neuigkeiten.md@d6172d357f2d -->
# Neuigkeiten

> 🌐 [English](neuigkeiten.md) · **Deutsch** · [Česky](neuigkeiten.cs.md)

Die wichtigsten Änderungen je Version, in einfachen Worten. Die laufende Version
zeigt `sapb1-mcp --version`, und der Assistent kennt sie auch (fragt *„Welche
Version läuft?"*).

## 3.11.3 — 2026-12-22

- **Sicherheitsupdate für eine Dokumentationsbibliothek.** Die Bibliothek
  docutils, die der Server nur indirekt über sein Kommandozeilenwerkzeug nutzt,
  wird von 0.22.4 auf 0.23.2 aktualisiert und schließt damit zwei veröffentlichte
  Schwachstellen (CVE-2026-144963 und CVE-2026-144966). Der Server nutzt die
  betroffenen Ausgabeformate nicht, Sie müssen also nichts tun; am Verhalten der
  Werkzeuge ändert sich nichts.

## 3.11.2 — 2026-12-17

- **Die Anmeldung über den SAP-Anmeldedienst startet jetzt zuverlässig.** Wer nur
  `SAP_SLD_URL` setzt und die Token-URL weglässt, bekommt beim Start keine Meldung
  über eine unvollständige Konfiguration mehr; der Server ermittelt die
  Anmelde-Endpunkte selbst. Client-ID und Client-Secret bleiben Pflicht. Schlägt
  die Ermittlung fehl, sagt die Startmeldung das jetzt in klaren Worten.
- **Werkzeuge teilen Ihrem Chat-Client mit, was sie tun.** Jedes Werkzeug gibt
  jetzt an, ob es nur liest oder auch Daten ändert, damit der Client sinnvoller
  um Erlaubnis fragen kann. Am Verhalten der Werkzeuge ändert sich nichts.

## 3.11.1 — 2026-12-01

- **Sicherheitsupdate für die Build-Werkzeuge.** Das Build-Werkzeug uv ist auf
  eine Version ohne bekannte Schwäche im mitgelieferten Zertifikatsspeicher
  festgelegt. Der Server, den Sie betreiben, ändert sich nicht; bestehende
  Installationen müssen nichts tun.

## 3.11.0 — 2026-11-26

- **Das Passwort gehört nicht mehr in den Chat.** Benutzer und Passwort lassen
  sich standardmäßig nicht mehr im Chat eintippen. Sie melden sich über den
  Dialog Ihres Chat-Clients, die Anmeldekarte im Chat oder den Anmelde-Link im
  Browser an; diese Wege funktionieren wie gewohnt. Administratoren können den
  alten Weg mit `SAP_DISABLE_INLINE_LOGIN=false` wieder einschalten; wir
  empfehlen das nicht → [konfiguration.de.md](konfiguration.de.md).
- **Selbstsignierte Zertifikate prüfen statt die Prüfung abzuschalten.** Tragen
  Sie die CA-Datei (PEM) Ihres Service Layer als `SAP_CA_BUNDLE` ein; der
  geführte Installer fragt auf einer eigenen Seite danach. Die
  Zertifikatsprüfung bleibt an → [installer.de.md](installer.de.md).
- **Vollständigere Audit-Datei.** `sapb1-mcp-audit.log` hält jetzt auch
  erfolgreiche Anmeldungen und ausgeführte Änderungen fest, nicht nur
  Fehlschläge.
- **Abgelaufene Sitzungen schließen sich selbst**, auch wenn niemand sie mehr
  nutzt; das Passwort bleibt nicht im Arbeitsspeicher.
- **Keine Update-Abfrage beim Start.** Der Server fragt beim Start nicht mehr im
  Internet nach einer neueren Version.

## 3.10.3 — 2026-11-28

- **Sicherheits-Update der Entwicklungswerkzeuge.** Drei Hilfsbibliotheken, die
  nur beim Bauen und Prüfen der Software gebraucht werden, wurden auf korrigierte
  Versionen gehoben. Das Programm, das bei Ihnen läuft, ist unverändert und
  verhält sich genau wie in 3.10.2.

## 3.10.2 — 2026-11-16

- **Anmeldung als Karte im Chat.** In Claude Desktop und claude.ai erscheint eine
  kleine Anmeldekarte direkt im Chat: Datenbank wählen, Benutzer und Passwort
  eingeben, fertig. Die Zugangsdaten gehen an den Server, nie an den Assistenten.
  Erscheint keine Karte, gibt Ihnen der Assistent wie gewohnt einen Anmelde-Link.
- **Änderungen auf einer Karte bestätigen.** Änderungen, für die Sie eine
  Bestätigung eingestellt haben (`SAP_WRITE_CONFIRMATION`, z. B.
  `delete,Close,Cancel,Reopen`), fragen jetzt auf einer Karte im Chat mit
  **Änderung ausführen** und **Verwerfen**.
- **Kein „weiter“ mehr.** Nach der Anmeldung oder der Entscheidung auf der Karte
  macht der Assistent von selbst weiter. Alte Karten im Chat zeigen nur noch, was
  passiert ist, und bieten nichts doppelt an.

## 3.10.1 — 2026-11-05

- **Der Assistent sieht seine Tools wieder.** Seit 3.9.0 meldete das Programm
  dem Chat-Client keine Tools, nicht einmal `connect`; es sah aus, als wäre SAP
  nicht erreichbar. Behoben; an Ihrer Einrichtung ändert sich nichts.

## 3.10.0 — 2026-10-30

- **Schutz vor Anweisungen, die in SAP-Daten versteckt sind.** Der Assistent liest
  Bemerkungen, Artikeltexte und Kommentare, und solcher Text kann Anweisungen
  enthalten. Der Server kennzeichnet jetzt jedes Abfrageergebnis für das Modell
  als Daten und entfernt versteckte Zeichen. Sichtbarer Text bleibt unverändert
  → [sicherheit-ki.de.md](sicherheit-ki.de.md).
- **Eingrenzen, was der Assistent schreiben darf.** `SAP_WRITABLE_ENTITIES` nennt
  die Objektarten, die der Assistent ändern darf; alles andere wird abgelehnt.
  `SAP_WRITES_PER_HOUR` begrenzt Schreibzugriffe je Benutzer (Standard 100).
- **Ausgewählte Änderungen bestätigen.** Mit `SAP_WRITE_CONFIRMATION`, zum
  Beispiel `delete,Cancel`, warten diese Änderungen auf eine Bestätigung, die
  genau zeigt, was geschrieben wird: im Dialog des Chat-Clients oder, wenn er
  keinen anzeigt, auf einer Browserseite.

## 3.9.0 — 2026-10-26

- **Die Browserseiten im eigenen Design.** Legen Sie einen Ordner `branding` mit
  Ihrem Logo, Ihren Farben und Texten neben den Server, dann tragen Anmeldung,
  Datenbankwahl, Bestätigung und Upload sie. Für eine Änderung braucht es keine
  neue Version, ein Neustart genügt → [branding.de.md](branding.de.md).
- **Seiten in der Sprache des Browsers.** Die Seiten sprechen jetzt Englisch,
  Deutsch oder Tschechisch, je nachdem, was der Browser verlangt. Meldungen im
  Chat bleiben bei `SAP_LANG`.
- **Designs für Partner.** `SAP_WEB_THEME=cloudiax` schaltet auf das
  Cloudiax-Design um.

## 3.8.7 — 2026-10-15

- **Im Betrieb ändert sich nichts.** Diese Version stammt aus einer neuen
  Build-Umgebung; das Programm verhält sich genau wie 3.8.6, das Update ist
  also optional.
- **Eine Liste aller Bestandteile liegt dem Download bei.**
  `sapb1-mcp-3.8.7.cdx.json` nennt jede Bibliothek im Programm mit ihrer
  Version. Eure IT kann damit prüfen, ob eine veröffentlichte Sicherheitsmeldung
  euch betrifft.

## 3.8.6 — 2026-10-08

- **Anmelden nur mit dem Benutzernamen.** Bei gehostetem SAP trägt jedes Konto
  eine Domäne (`CLOUDIAX\c12345`). Mit `SAP_LOGIN_DOMAIN` in der `.env`
  ergänzt der Server sie für euch — `c12345` genügt. Wer die Domäne ohnehin
  tippt, bleibt wie getippt → [konfiguration.de.md](konfiguration.de.md).
- **Der Login-Tab schließt sich selbst.** Nach erfolgreicher Anmeldung seid ihr
  direkt wieder im Chat. Wo der Browser das nicht erlaubt, bleibt die Seite wie
  bisher; `SAP_WEB_LOGIN_AUTO_CLOSE=false` lässt sie immer stehen
  → [konfiguration.de.md](konfiguration.de.md).
- **Eigene Auswertungen aus dem Abfrage-Manager erscheinen als eure.** Name und
  Beschreibung erreichen den Assistenten gefiltert und als Kundendaten
  gekennzeichnet, und eine Kopie einer mitgelieferten Auswertung gilt nicht mehr
  als die mitgelieferte.

## 3.8.5 — 2026-10-06

- **Ein zweiter Upload- oder Login-Link öffnet den zweiten Link.** Bisher konnte
  die Seite beim ersten stehen bleiben — im normalen Browser-Tab und vor allem im
  integrierten Browser von Claude Cowork. Jeder Link hat jetzt eine eigene
  Adresse.

## 3.8.4 — 2026-10-02

- **Auswertungen auch im Lesebetrieb.** Mit `SAP_READ_ONLY_DEPLOY_QUERIES=true`
  bringt eine `READ_ONLY`-Instanz die Auswertungen selbst aus — auch eure eigenen
  aus dem Abfrage-Manager. Beschrieben wird nur der Auswertungsspeicher; jede
  andere Änderung an SAP bleibt gesperrt → [konfiguration.de.md](konfiguration.de.md).

## 3.8.3 — 2026-09-30

- **Eine abgelehnte Lizenz wird erklärt statt „Internal Server Error".** Lehnt
  der Lizenzserver die Installation ab oder sind alle Plätze belegt, sagt die
  Anmeldeseite das jetzt. Für den häufigsten Fall — die Installation ist für
  einen anderen Kunden registriert als die jetzt hinterlegte Lizenz — nennt sie
  die Abhilfe → [troubleshooting.de.md](troubleshooting.de.md).

## 3.8.2 — 2026-09-30

- **Auswertungen im SAP-Abfrage-Manager anpassen.** Eine mitgelieferte
  Auswertung dort unter demselben Namen kopieren, das benötigte Feld ergänzen
  (etwa ein UDF), speichern — der Assistent nutzt eure Fassung. Neue
  Auswertungen gehen genauso → [konfiguration.de.md](konfiguration.de.md).
- **Belegzeilen sicher entfernen.** *„Entferne Position 3 aus dem Angebot 4711"*
  geht jetzt bei offenen Angeboten, Aufträgen und Einkaufsbelegen, eine
  Verkaufsstückliste als Ganzes → [erste-schritte.de.md](erste-schritte.de.md).
- **Ein zweiter Anhang ersetzt den ersten nicht mehr**, und ein Upload-Link nimmt
  mehrere Dateien → [anhaenge.de.md](anhaenge.de.md).
- **Ein Platz wird wieder frei** nach 30 Minuten ohne Aktivität, auch wenn der
  Client einfach geschlossen wurde → [lizenz.de.md](lizenz.de.md).
- **Seriennummern auf Lager je Lager** als neue Auswertung; Änderungen an
  Belegen scheitern nicht mehr an einem falschen „seit dem Lesen geändert".

## 3.8.1 — 2026-09-21

- **Sicherheitshärtung** bei Anmeldung, Uploads und Lizenzprüfung.
- **Die laufende Version ist sichtbar**: `--version`, die Startmeldung und die
  Hilfe des Assistenten.
- **Sitzungen über den Browser-Login enden nach einer Stunde** (statt nach acht)
  — dann erneut mit `connect` anmelden.
- **`SAP_ALLOWED_CLIENTS`** begrenzt, welche Adressen den Server überhaupt
  erreichen → [konfiguration.de.md](konfiguration.de.md).
- **Der Uhrenschutz der Lizenz ist standardmäßig an**; die Ankerdatei liegt neben
  `versino.key` → [lizenz.de.md](lizenz.de.md).
