# TICKET-030: CP-Editierbarkeit – Umbau aller vier Bündel (Phase 2)

Andreas-Entscheidung (28.11.): Alle vier Bündel aus der TICKET-029-
Inventur in EINEM Durchgang. Akzeptanz: pixelidentisch zum Ist-
Zustand + CP-Editierbarkeit je Bündel nachweisbar.

## STRUKTUR: 4 Bündel = 4 Commits (je mit Verifikation + sofortigem Push!)

VOR Beginn: VM-Snapshot setzen (Ebene 1) und Vorher-Screenshots
ALLER 11 Bereiche nach docs/ticket-030-vorher/.
JEDES Bündel: Blueprint/Global anlegen → Template umbauen →
Hardcode-Inhalt 1:1 ins Feld übernehmen → gerenderte Verifikation
(VM, Screenshots nach docs/ticket-030-nachher/) → commit + push.

### Bündel 1: Impressum + Vereinsdaten-Global
- Neuer Global `vereinsdaten` mit allen Feldern aus dem bisherigen
  Kontakt-Blueprint (vereinsname, strasse, plz_ort, vereinsregister,
  3× vorsitzender, kontoinhaber, bank, iban)
- Impressum-Blueprint: 4 Rechtstexte (intro, webadressen,
  haftungsausschluss, distanzierung) als markdown/text-Felder,
  Labels („Vereinsregister:", „Erster Vorsitzender:" …) als
  text-Felder
- impressum.antlers.html UND kontakt.antlers.html auf den Global
  umstellen; alle Hardcodes aus der Inventur entfernen
- Im Ticket vermerken: Andreas editiert Vereinsdaten ab sofort im
  Global (nicht mehr auf der Kontakt-Seite!)

### Bündel 2: Startseite
- Home-Blueprint-Felder für: 6 Section-Headings, Kalender-Hinweis
  + GBS-Kalender-Link, „Alle Verbindungen »"-Link, Newsletter-Block
  (heading, text, mailto-Ziel, Betreff, CTA-Label), Mitglied-Block
  (heading, text, CTA-URL, Label), Spenden-Block (heading, text,
  Button-Label; PayPal-ID bleibt im Global spenden)
- home.antlers.html + partials/newsletter + partials/donate umbauen

### Bündel 3: Header/Footer
- Global `header_footer`: Logo-Asset, Copyright-Text,
  „Nächster Treff"-CTA (Label + URL)
- header/footer-Partials umbauen

### Bündel 4: UI-Texte
- Global `ui_texte`: „Weiterlesen", „Mehr erfahren", „Suchen",
  Such-Platzhalter, „Keine Treffer"/„N Treffer", Pagination
  („« Neuere"/„Ältere »"), „Zurück zu den Meldungen",
  Leer-Hinweis auf /aktuelles
- Alle betroffenen Partials/Templates darauf umstellen

## RAHMENBEDINGUNGEN

- News-Entries + News-Blueprint UNBERÜHRT (die „Grauzone"-UI-Texte
  in news-card/news-Detail-TEMPLATES dürfen umbaut werden)
- Kalender-API unangetastet (externer Fremdinhalt)
- Pixelidentität ist Akzeptanzkriterium: Abweichungen sind Befund
- CP-Nachweis je Bündel: eine Beispiel-Änderung im CP (Feld ändern →
  Live-Preview/VM-Render → zurücksetzen), als Screenshot dokumentiert
- Teilergebnisse sofort committen + pushen (max. 30 Min, Regel!)

## VERIFIKATION/ABNAHME

- Vibe-Gegencheck nach JEDEM Bündel-Push (Templates + Felder gegen
  die TICKET-029-Inventur)
- Andreas-Abnahme im VM: je Bündel eine eigene CP-Änderung machen
  und im Live-Preview sehen – das ist der eigentliche Zweck!
- Deploy NACH Abnahme: ZUERST Inhalts-Rückhol-Runde (Globals und
  Page-Entries sind content/ – live CP-Änderungen zuerst ins Repo
  ziehen!), dann ein kombiniertert Code+Content-Deploy mit voller
  Cache-Runde (cache:clear + stache:clear + view:clear, env-Präfix)

---

## VERMERK (Vibe, 28.11.2026) – alle 4 Bündel umgesetzt, je 1 Commit + Push

Commits: 9840967 (Bündel 1), 4fdc585 (Bündel 2), f1de318 (Bündel 3),
f04262d (Bündel 4).

- **Bündel 1:** Global `vereinsdaten` (Blueprint + Werte), Blueprint
  `impressum` (4 Rechtstexte als markdown, Labels/Headings als text),
  `impressum.antlers.html` liest Vereinsdaten aus dem Global (statt
  collection:pages-id auf Kontakt), `kontakt` ohne Vereinsdaten-Felder,
  neues Feld `email_intro`. **Andreas editiert Vereinsdaten ab sofort im
  Global `vereinsdaten`, nicht mehr auf der Kontakt-Seite!**
- **Bündel 2:** Blueprint `home` mit allen Startseiten-Texten
  (6 Headings, Kalender-Hinweis+Link, Alle-Verbindungen-Link,
  Newsletter-Block inkl. mailto/Betreff/Body/CTA, Mitglied-Block,
  Spenden-Block; PayPal-ID bleibt im Global `spenden`).
  mailto-href byte-identisch dank `rawurlencode`.
- **Bündel 3:** Global `header_footer` (Logo-Asset, Copyright,
  Treff-CTA Label+URL) → header/footer-Partials.
- **Bündel 4:** Global `ui_texte` (Weiterlesen, Mehr erfahren, Suchen,
  Such-Platzhalter, Keine-Treffer/Trefferanzahl, Pagination, Zurück zu
  den Meldungen, Leer-Hinweis /aktuelles) → news-card, hero-slider,
  header, news, news-index, search. News-Entries/-Blueprint und
  Kalender-API unberührt.

### Verifikation (lokal, `php artisan serve`, PHP_CLI_SERVER_WORKERS=8)
- Vorher-Snapshot: alle 11 Bereiche als HTML + Screenshots (1920/375)
  nach `docs/ticket-030-vorher/`.
- Nach JEDEM Bündel: gerenderte HTML aller 11 Bereiche normalisiert
  (Entities dekodiert, Whitespace kollabiert) mit Vorher verglichen →
  **11/11 identisch**. Screenshots nach `docs/ticket-030-nachher/`;
  byte-identische PNGs (einzige Ausnahme: /aktuelles-Lazy-Images –
  Timing-Artefakt, auch ohne Code-Änderung nicht reproduzierbar).
- CP-Nachweis je Bündel (Feld-Änderung → Render → Screenshot →
  zurückgesetzt): `docs/ticket-030-nachher/png/cp-nachweis-buendel1..4-*.png`
  (B1: vereinsregister im Global → /impressum; B2: heading_mitglied → /;
  B3: treff_label → Header; B4: weiterlesen → /aktuelles).
- Hinweis: VM-Snapshot (Ebene 1) konnte die CLI nicht setzen (kein
  Hypervisor-Zugriff); Git-Commits je Bündel sind die Rückversicherung.
- Markdown-Felder in Statamic rendern weiche Zeilenumbrüche als `<br />`
  – die Impressum-Texte sind daher einzeilig in den Feldern gespeichert,
  damit das Rendering pixelidentisch bleibt.

### Offenes für Andreas
- Manuelle Abnahme im CP: je Bündel eine eigene Änderung im CP machen
  und im Live-Preview prüfen (Zweck des Tickets).
- Status doing→done wird manuell von Andreas gesetzt.
