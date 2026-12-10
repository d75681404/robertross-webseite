# Offene Punkte – Bestätigung durch den Betreiber

**Betreiber bestätigen**
1. ~~Firmenanschrift~~ – erledigt: Prerow bestätigt (17.11.2026).
2. Impressumsdaten: Registergericht, HRB-Nr., USt-IdNr. und EAR-Nr. stehen laut altem Impressum bereits drin; fehlt noch: Geschäftsführung/Vertretungsberechtigte, falls im alten Impressum genannt.
3. Haftungsabschnitte im Impressum: Wortlaut aus der gängigen Standardvorlage ergänzt (Original nicht abrufbar) – gelb markiert, bitte mit dem alten Impressum abgleichen; rechtlich prüfen.
4. Hosting-Anbieter/Standort, AV-Vertrag, Logfile- und Formular-Speicherdauer.
5. Formular-Endpunkt `/_tp/form.php` und Empfänger-E-Mail: Echttest nach Veröffentlichung auf dem Zielserver.
6. Aktuelle Preislisten/Broschüren (vorhandene 2019/2022 gelten als Archiv; ich konnte nicht prüfen, ob neuere existieren).
7. Händlerlisten (KECES 47, oBravo, Straight Wire): Aktualität (Stand der Listen 10.11.2026 laut Quelle) – zweifelhafte Einträge nicht gelöscht.
8. Domain-Variante für Canonical/Sitemap (mit/ohne www).

**Material nötig**
- Logos: alle sechs Karten haben jetzt ein Logo; KECES (107 px, aus Broschüre), Eden (Ausschnitt) und oBravo (Ausschnitt) sind nur kleine Ausschnitte – bessere Originaldateien erwünscht.
- Eden- und oBravo-Bilder liegen nur in 620 px Breite vor; für bessere Auflösung größere Originale nötig.
- Bilder/Logos je Marke (Eden, oBravo, Pear Audio, Straight Wire) und technische Daten aus Prospekten.
- Fehlende Datei 25jahre-straight-wire.jpg; Altbilder lokal ablegen.
- Optional: Audiodatei für den Plattenspieler im Hero (derzeit nur Bild, kein Ton).

**Entscheidungen**
- Händler nach Bundesland und Kartenansicht (Daten nur nach PLZ, Zuordnung unsicher).
- Aufteilung in echte Einzelseiten (SEO) statt Einseiter.

**Rechtliche Fachprüfung erforderlich:** Impressum, Datenschutz, Cookie-/Speicher-Einschätzung, BFSG, Bildrechte.

**Nicht getestet:** Firefox, WebKit, Lighthouse, axe-core, Screenreader, externe Links, Formularversand (siehe TESTBERICHT.md).

**Nicht umsetzbar in dieser Umgebung:** Installation von MCP-Servern (Playwright-MCP vorhanden; Chrome DevTools, Context7, GitHub nicht installiert – kein Netzzugang) und Werkzeugen (Lighthouse, axe-core, ESLint, Prettier).

**Neu (2026-12-05)**
- Prospekte Pier/Superior/Essential: Titel aus den Prospektseiten abgeleitet; bitte prüfen. Originale (168/110/42 MB) liegen bei dir; die Webversionen sind Seitenbilder ohne Text und Links.
- Fußzeile der 404-Seite nutzt absolute Pfade (`/css/style.css`); das gilt nur bei Auslieferung unter der Domain-Wurzel (robertross.de), nicht unter einer GitHub-Pages-Unteradresse.
- Foto KECES P14 ist im Original links und rechts angeschnitten; ein vollständiges Foto vom Hersteller wäre besser.
- Im hellen Modus noch dunkel: Fotos P14, Ephono+ und oBravo (in den Prospekten gibt es keine freigestellten Bilder davon). Für S300+, S4 und P6 sind helle Varianten eingebaut; Nutzungsrechte der aus den Prospekten entnommenen Bilder bitte bestätigen.
- Nicht geprüft: Lighthouse, axe-core, Firefox, WebKit, echte Mobilgeräte, Screenreader, Formularversand auf dem Zielserver, externe Links (kein Netzzugang).
- Die Prospekt-PDFs zeigen S60/S80/S150 ohne „i“ (Originaltext des Herstellers, nicht geändert).
