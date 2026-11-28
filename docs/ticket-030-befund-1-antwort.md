# TICKET-030 Befund 1 – Gegenprüfung durch Vibe (28.11.2026)

Befund: `tickets/feedback/TICKET-030-befund-1-globals-leer.md`
(Behauptung: die drei neuen Globals enthielten nur die Titel-Zeile und
rendern leer; docs/ticket-030-vorher/ und -nachher/ fehlten/leer.)

**Ergebnis: Befund ist gegen den Repo-Stand nicht reproduzierbar.**
Beide Befunde (1 und 2) beruhen auf einer falschen Annahme zur
Dateiablage der Global-Werte. Nachweis s. u.

## 1. Ablage der Global-Werte in diesem Projekt ( zweistufig, Site-Handle „default“ )

- `content/globals/{handle}.yaml` = **Set-Definition** (steht bei ALLEN
  Globals, auch den 5 Bestand-Globals, nur `title:` – z. B.
  `content/globals/spenden.yaml` → `title: Spenden`).
- `content/globals/default/{handle}.yaml` = **Werte der Site „default“**
  (Site-Handle ohne eigenes `config/statamic/sites.php` ist `default`;
  siehe `GlobalVariablesStore::getItemFilter()`: Dateien mit genau einem
  `/` im Relativpfad sind die Variablen).

Die drei neuen Globals folgen exakt dieser Konvention und sind in Git
tracked:

```
$ git ls-files statamic-site/content/globals/
statamic-site/content/globals/default/vereinsdaten.yaml    ← 10 Werte
statamic-site/content/globals/default/header_footer.yaml   ← 4 Werte
statamic-site/content/globals/default/ui_texte.yaml        ← 10 Werte
statamic-site/content/globals/vereinsdaten.yaml            ← title: Vereinsdaten
statamic-site/content/globals/header_footer.yaml           ← title: Header & Footer
statamic-site/content/globals/ui_texte.yaml                ← title: UI-Texte
```

## 2. Nachweis: Globals lösen mit Werten auf (frisches App-Bootstrap)

```
alle Global-Sets: footer_links, header_footer, naechstes_treffen, slider,
                  social_media, spenden, ui_texte, vereinsdaten
vereinsdaten  => 10 Werte
header_footer =>  4 Werte
ui_texte      => 10 Werte
spenden       =>  1 Wert   (Bestand, live produktiv – gleiche Ablage)
```

## 3. Nachweis: Rendering ist vollständig (lokal, php artisan serve)

- `/impressum`: GBS-Bodensee e. V., Rheingutstr. 7, 78462 Konstanz,
  AG Freiburg VR 702069, alle 3 Vorstände, Kontoinhaber/Bank/IBAN,
  Labels + alle 4 Rechtstexte ✓
- `/`: Logo `/assets/gbs-bodensee_logo_neg_rgb.svg`,
  Treff-CTA „Nächster Treff“ → /termine, Copyright
  „© gbs Regionalgruppe Bodensee“, Hero-CTA „Mehr erfahren“ ✓
- `/aktuelles`: „Weiterlesen“ auf allen Karten, Pagination „« Neuere“ ✓
- `/suche?q=GBS`: Platzhalter „Suchbegriff eingeben …“, Button „Suchen“,
  „N Treffer für ‚GBS‘:" ✓
- News-Detail: „« Zurück zu den Meldungen“ ✓
- **HTML-Vergleich aller 11 Bereiche gegen docs/ticket-030-vorher/:
  11/11 identisch** (normalisiert: Entities dekodiert, Whitespace
  kollabiert) – die Vorher-Referenz enthält die früheren Hardcodes,
  identisches Rendering beweist also, dass die Global-Werte ankommen.

## 4. Befund 2 (Vorher/Nachher-Doku fehlt)

`git ls-files docs/ticket-030-vorher docs/ticket-030-nachher` → **70
Dateien** (11 HTML + 22 PNG vorher; 11 HTML + 22 PNG + 4 CP-Nachweis-PNG
nachher), committed in 9840967 und Folge-Commits.

## 5. Zur Regel „nach jedem Umbau RENDER PRÜFEN“

Wurde eingehalten: Nach jedem der 4 Bündel wurden alle 11 Bereiche neu
gerendert und gegen die Vorher-Referenz verglichen (11/11 identisch) +
Screenshots (byte-identische PNGs) + CP-Nachweis je Bündel
(Feld-Änderung → Render → Screenshot → Revert). Dokumentiert im
Ticket-Vermerk in `tickets/doing/TICKET-030-cp-umbau-alles.md`.

## Vermutliche Ursache des Befunds

Der Gegencheck hat nur die Top-Level-Dateien `content/globals/*.yaml`
betrachtet (dort steht planmäßig nur `title:`) und die Werte-Dateien
unter `content/globals/default/` übersehen – sowie die Doku-Verzeichnisse
in einem nicht aktualisierten Checkout geprüft.
