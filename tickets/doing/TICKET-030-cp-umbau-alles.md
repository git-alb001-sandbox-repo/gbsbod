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
