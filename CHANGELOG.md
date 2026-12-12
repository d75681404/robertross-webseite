# Changelog

## Stand 2026-12-05
- Links (Infos und Tests): neun veraltete Einträge entfernt, fünf neue ergänzt (fidelity-magazin.de, hifistatement.net, hifitest.de, image-hifi.com, kecesaudio.com), alphabetisch sortiert.
- Support: Prospekte Pier, Superior und Essential Serie (KECES) sowie vier Kabel-Datenblätter ergänzt; Gesamtpreisliste Februar 2022 entfernt. Große Prospekte von 168/110/42 MB auf je unter 1 MB verkleinert (Seitenbilder, Text darin nicht durchsuchbar).
- Kennzahl „4 Marken“ (inkl. RRossaudio) statt „3 Marken“.
- Einheitliche Abstände: ein Abschnittsabstand, Blockabstände 56/20 px.
- Heller Modus: Karten dunkel, Hintergrund-Logo wie im dunklen Modus, Kontaktbereich in Seitenfarbe.
- CSS: Ergänzungen in `style.css` zusammengeführt (eine Anfrage weniger), Klickziele mindestens 24 px (WCAG 2.2), Druckansicht.
- Barrierefreiheit: Footer-Überschriften als h2 (keine Sprünge mehr in der Gliederung).
- SEO: canonical/og:url der Startseite = Domain-Wurzel (passend zu sitemap.xml und JSON-LD), lastmod, og:image, color-scheme- und referrer-Meta, 404-Seite.
- Bilder: DC-Kabel- und S200i-Fotos auf 1200 px Breite optimiert (zusammen ca. 330 KB statt 590 KB), width/height für alle Produktbilder.
- Ferienhäuser Ostsee (darssprerow.de) wieder als Karte unter „Marken“ eingebaut (Logo und Text wie vor der Entfernung am 29.11.2026).
- Downloads neu geordnet: Filter nach Marke (Keces, Straight Wire, RRossaudio) und Art (Preislisten, Prospekte, Datenblätter, Anleitungen), Dokumentzähler, pro Marke immer dieselbe Reihenfolge der Abschnitte (Preislisten, Prospekte, Datenblätter, Anleitungen), PDF-Kennzeichnung. Ohne JavaScript bleiben alle Dokumente sichtbar.
- Netzleisten (Straight Wire) aus der Produktübersicht entfernt; Überschrift „Netzkabel“.
- Support: Kabel-Datenblätter (Andriana, Apex, Arabella, Core) stehen jetzt in der Karte „Keces Audio“; Superior-Prospekt mit „S80i und S150i“ benannt.
- Produktfotos S300+, S4 und P6: im hellen Modus freigestellte Varianten auf hellem Grund (aus den von dir gelieferten KECES-Prospekten extrahiert); im dunklen Modus bleiben die bisherigen Fotos.
- Alte Seitenkopie `Robert Ross Audiophile Produkte 11.html` aus dem Hauptordner entfernt (wurde nie veröffentlicht, nirgends verlinkt).
- Workflow: `tools/` wird nicht mehr veröffentlicht, `404.html` wird veröffentlicht.

## Stand 2026-11-17
- Chronik: widersprüchliche Angabe „1987 – 2012 · 14 Jahre“ ersetzt durch „Archiv 1987 – 2012 · 42 Meldungen in 14 Jahrgängen“ (14 = Jahrgänge mit Einträgen, nicht die Zeitspanne von 26 Jahren; Einträge unverändert, als Archiv gekennzeichnet).
- Elf Agenten-Konfigurationen in `.claude/agents/` angelegt; Sicherheits-Header-Vorschlag in `docs/`.
- Berichte und Prüfdateien angelegt (siehe README).

## 2026-11-13
- KECES-Bildbereich (5 Bilder, WebP lokal) und aufklappbare technische Daten aus der Broschüre 2019; Eden- und oBravo-Bild lokal.

## 2026-11-12
- Kontrast im hellen Modus auf ≥ 4,5:1; Bildlinks benannt; Checkbox 22 px.
- Farbkonzept: neutrale Flächen, Akzent exakt Logo-Teal #327677, Messing nur als feiner Zweitakzent.
- Ruhige Animationen (nur bei `prefers-reduced-motion: no-preference`).

## Zuvor (2026-11-08 – 11-11)
- Komplettes Redesign als statischer Einseiter, Hell-/Dunkelmodus, Produkte nach Signalweg, Händler (KECES 47, oBravo, Straight Wire), News & Chronik als Aufklapper, Datenschutz- und Impressum-Entwürfe, Einwilligungs-Checkbox im Formular, SEO-Grundlagen (Titel, Beschreibung, Canonical, Open Graph, JSON-LD, Sitemap, robots.txt).
- Details je Schritt: `.claude/DECISIONS.md`.
