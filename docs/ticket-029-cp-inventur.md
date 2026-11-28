# TICKET-029 – Phase 1: CP-Editierbarkeits-Inventur

- **Ticket:** tickets/doing/TICKET-029-cp-editierbarkeit.md
- **Datum:** 28.11.2026
- **Scope:** Pages, Globals und deren Blueprints. **News-Pipeline unberührt** (Entries bleiben .md + Konverter-Workflow). Als Umbau-Kandidaten zählen nur CONTENT-Inhalte (Texte, Links, CTAs, Bild+Caption, Ein/Aus-Schalter) – Layout-Struktur bleibt legitim im Template.
- **Methode:** Vollständiges Lesen aller Templates (`statamic-site/resources/views/*.antlers.html` + `partials/`), aller Blueprints (`resources/blueprints/collections/**`, `resources/blueprints/globals/**`) und des Contents (`content/collections/pages/*`, `content/globals/**`, `content/collections/verbindungen/*`).

## Legende

| Spalte | Bedeutung |
|---|---|
| Quelle | Blueprint-Feld / Global / Collection / Template-Hardcode / Asset-Pfad / externer Tag |
| CP-editierbar? | ja = heute schon im CP änderbar; **nein** = Umbau-Kandidat |
| Aufwand | S = 1 Feld + 1 Template-Zeile; M = mehrere Felder + Partial/Template; L = seitenübergreifend oder strukturiert |
| Feldtyp | Core-Feldtyp, der genügt – oder "nur Pro" (Bard/Grid/Replicator als *flexible* Abschnitte) |

## Matrix

### / (Startseite, `home.antlers.html` + Partials)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| Hero-Slider (Titel, Text, Bild, Link je Slide) | Global `slider` (Grid, 1–6 Rows) | ja | – | Core (grid/assets/link/text/textarea) |
| Slider-CTA-Label „Mehr erfahren" | Template-Hardcode (`hero-slider.antlers.html`) | **nein** | S | Core (text) |
| Heading „Aktuelle Meldungen" | Template-Hardcode (`partial:section-heading heading=...`) | **nein** | S | Core (text) |
| News-Karten (3 neueste) | Collection `news` | ja | – | – |
| Heading „Aktuelle Termine" | Template-Hardcode | **nein** | S | Core (text) |
| Hinweis „Auszug aus dem GBS-Kalender." + Link `https://www.giordano-bruno-stiftung.de/termine` | Template-Hardcode (`home.antlers.html:19`) | **nein** | S | Core (text + link) |
| Kalender-Teaser | Tag `{{ gbs_calendar_teaser / }}` → externe GBS-API (`app/Services/GbsCalendar.php`) | nein (Fremdinhalt, kein Umbaukandidat) | – | – |
| Heading „Beste Verbindungen" | Template-Hardcode | **nein** | S | Core (text) |
| Verbindungs-Logos/-Links | Collection `verbindungen` (title/order/logo/link) | ja | – | – |
| Link „Alle Verbindungen »" → `/ueber-uns#verbindungen` | Template-Hardcode (`home.antlers.html:28`) | **nein** | S | Core (text + link) |
| Newsletter-Heading „Nichts mehr verpassen?" | Template-Hardcode (`partials/newsletter`) | **nein** | S | Core (text) |
| Newsletter-Text | Template-Hardcode | **nein** | S | Core (textarea/markdown) |
| Newsletter-CTA: mailto `info@gbs-bodensee.de` + fester Betreff/Body + Label „Newsletter anfordern" | Template-Hardcode (`partials/newsletter.antlers.html:7`) | **nein** | M | Core (text/link + textarea für Betreff) |
| Heading „Mitglied werden" | Template-Hardcode | **nein** | S | Core (text) |
| Text „Werden Sie Teil der GBS-Bodensee! …" | Template-Hardcode (`home.antlers.html:41-45`) | **nein** | S | Core (markdown) |
| CTA „Zum Mitgliedsformular" → `https://hbbk-bodensee.org/mitglied-werden` | Template-Hardcode (Label + href) | **nein** | S | Core (text + link) |
| Spenden-Heading „Spenden" | Template-Hardcode (`partials/donate`) | **nein** | S | Core (text) |
| Spenden-Text | Template-Hardcode | **nein** | S | Core (markdown) |
| Spenden-Button „Jetzt spenden" | Label hardcoded; PayPal-ID aus Global `spenden:paypal_button_id` | Label **nein**, ID ja | S | Core (text) |

### /aktuelles (`news-index.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| H1 „Meldungen" | Template-Hardcode (Seitentitel `Meldungen` ist CP-editierbar, wird aber nicht verwendet) | nein (h1 hardcoded) | S | Core: `{{ title }}` im Template |
| News-Karten + Pagination | Collection `news` | ja | – | – |
| Leer-Hinweis „Zurzeit gibt es keine Meldungen." | Template-Hardcode | **nein** | S | Core (text) |
| Pagination „« Neuere" / „Ältere »" | Template-Hardcode | **nein** | S | Core (text ×2) |
| Karten-CTA „Weiterlesen" | Template-Hardcode (`partials/news-card`) | **nein** | S | Core (text) – Grauzone News-Template, aber kein News-Entry |
| Platzhalter-Bild `/assets/news/platzhalter.svg` (Karte) | Asset-Pfad hardcoded | **nein** | M | Core (assets im News-Blueprint) – Grauzone News |

### /termine (`kalender.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| Heading „Nächstes Treffen" | Template-Hardcode | **nein** | S | Core (text) |
| Text „Nächstes Treffen" (aktuelles Datum/Ort) | Global `naechstes_treffen:text` (textarea, HTML erlaubt) | ja | – | – |
| Heading „Termine" | Template-Hardcode | **nein** | S | Core (text) |
| Intro-Text mit Links (GBS-Kalender, hbbk-Events) | Page-Entry `content` (markdown) | ja | – | – |
| Kalender-Karten | Tag `gbs_calendar_teaser` (externe API) | nein (Fremdinhalt) | – | – |

### /ueber-uns (`ueber-uns.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| H1 „Über uns" | Template-Hardcode | nein (h1) | S | `{{ title }}` |
| Section „Die GBS" (Text) | Blueprint-Feld `section_die_gbs` (markdown) | ja | – | – |
| Heading „Hochschulgruppe" / „Netzwerk" / „Verbindungen" | Template-Hardcode | **nein** | S (je 1× text) | Core (text) |
| Sections Hochschulgruppe / Netzwerk / Verbindungen (Texte) | Blueprint-Felder (markdown) | ja | – | – |
| Verbindungsliste | Collection `verbindungen` | ja | – | – |

### /kontakt (`kontakt.antlers.html` + Blueprint `kontakt`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| H1 „Kontakt" | Template-Hardcode | nein (h1) | S | `{{ title }}` |
| Intro-Text | Page-Entry `content` | ja | – | – |
| Satz „Sie erreichen uns per E-Mail über die folgenden Links:" | Template-Hardcode | **nein** | S | Core (text) |
| Ansprechpartner-Liste (Rolle/Name/E-Mail) | Blueprint `ansprechpartner` (Replicator) | ja | – | Core (replicator) |
| Vereinsdaten (Adresse, Vorstand, Konto) | Blueprint `kontakt` (text-Felder) – werden auf /impressum wiederverwendet | ja | – | – |

### /suche (`search.antlers.html` + Header-Suchfeld)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| H1 „Suche" | Template-Hardcode | nein (h1) | S | `{{ title }}` |
| Platzhalter „Suchbegriff eingeben …" (Seite + Header) | Template-Hardcode (2×) | **nein** | S | Core (text, z. B. Global `ui_texte`) |
| Button „Suchen" (Seite) / Icon (Header) | Template-Hardcode | **nein** (Label) | S | Core (text) |
| „Keine Treffer für ‚…‘.“ / „N Treffer für ‚…‘:" | Template-Hardcode | **nein** | S | Core (text ×2) |

### /datenschutz (`datenschutz.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| H1 „Datenschutzerklärung" | Template-Hardcode | nein (h1) | S | `{{ title }}` |
| Gesamttext inkl. mailto-Link | Page-Entry `content` (markdown) | ja | – | – |

### /impressum (`impressum.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| H1 „Impressum" | Template-Hardcode | nein (h1) | S | `{{ title }}` |
| Intro-Absatz „Verantwortlich für die nachfolgend genannten Webadressen …" | Template-Hardcode | **nein** | M | Core (markdown) |
| Vereinsname/Adresse/Vereinsregister/Vorstände/Kontodaten | werden über `collection:pages id=af4a4c84…` aus der **Kontakt-Seite** gezogen (Blueprint `kontakt`) | ja (editierbar, aber Umweg über andere Seite) | – | – |
| Label „Vereinsregister:" | Template-Hardcode | **nein** | S | Core (text) |
| H2 „Kontodaten", „Webadressen" + „gbs-bodensee.de" | Template-Hardcode | **nein** | M | Core (text/link) |
| H2 „Haftungsausschluss" + Text | Template-Hardcode | **nein** | M | Core (text + markdown) |
| H2 „Distanzierung" + Text | Template-Hardcode | **nein** | M | Core (text + markdown) |

### News-Detail (`news.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| Titel, Datum, Lead, Bild, Inhalt | Blueprint `news` (text/date/textarea/assets/markdown) | ja | – | – |
| Platzhalter-Bild `/assets/news/platzhalter.svg` | Asset-Pfad hardcoded | **nein** | M | Core (assets) – Grauzone News |
| Zurück-Link „« Zurück zu den Meldungen" → `/aktuelles` | Template-Hardcode | **nein** | S | Core (text + link) – Grauzone News-Template |
| Datumsformat `DD. MMM[.] YYYY` | Template-Hardcode (de-Locale fest) | nein (Layout/Format, kein Content) | – | – |

### Header (`partials/header.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| Logo-Bild `/assets/gbs-bodensee_logo_neg_rgb.svg` | Asset-Pfad hardcoded | **nein** | S | Core (assets in Global `header`/`default`) |
| Hauptnavigation | Statamic-Navigation `nav:main` | ja (CP: Struktur) | – | – |
| CTA „Nächster Treff" → `/termine` | Template-Hardcode (Label + href) | **nein** | S | Core (text + link) |
| Such-Placeholder „Suchbegriff eingeben …" | Template-Hardcode | **nein** | S | Core (text) |

### Footer (`partials/footer.antlers.html`)

| Sichtbarer Abschnitt | Quelle | CP-editierbar? | Aufwand | Feldtyp |
|---|---|---|---|---|
| Copyright „© gbs Regionalgruppe Bodensee" | Template-Hardcode | **nein** | S | Core (text in Global) |
| Footer-Links (Impressum, Datenschutz, INTERN, Stiftung) | Global `footer_links` (Replicator) | ja | – | – |
| Social-Media-Icons/-Links (YouTube, Facebook, Instagram, X) | Global `social_media` (link-Felder, leer = Icon unsichtbar) | ja | – | – |

## Bereits vollständig CP-editierbar (kein Handlungsbedarf)

- Alle 5 Globals: `slider` (Grid), `naechstes_treffen` (textarea), `footer_links` (Replicator), `social_media` (4× link), `spenden` (text) – **alles Core-Feldtypen**
- Collection `verbindungen` (Logo-Raster)
- Page-Blueprints: `page` (content markdown), `kontakt` (alle Vereinsdaten + Ansprechpartner-Replicator), `ueber-uns` (4 Section-Markdowns)
- News-Blueprint (Titel, Karten-Titel, Datum, Lead, Teaser, Bild, Bildposition, Content) – out of scope, bleibt unberührt
- Navigation `main`, alle Seiten-Titel, Datenschutzerklärung, Termine-Intro, Kontakt-Intro

## Top-Schmerzstellen (Priorisierung für Phase 2)

1. **Startseite (`home.antlers.html` + `partials/newsletter` + `partials/donate`)** – mit Abstand die meisten Hardcodes auf einer Seite: 5 Section-Headings, GBS-Kalender-Hinweis + externer Link, „Alle Verbindungen »"-Link, kompletter Mitglied-Werden-Block (Heading + Text + CTA-URL + Label), kompletter Newsletter-Block (Heading + Text + mailto mit Betreff + Label), Spenden-Text + Button-Label. Jede Kleinigkeit erfordert aktuell die CLI. → Größter Hebel, vermutlich als wiederholbare "Home-Sections" (Pro: Bard/Replicator) oder als Home-Page-Blueprint-Felder (Core: eine Handvoll text/markdown/link-Felder).
2. **Impressum (`impressum.antlers.html`)** – 4 statische Rechtstexte (Intro, Webadressen, Haftungsausschluss, Distanzierung) + Labels hart codiert; Adressdaten hängen indirekt an der Kontakt-Seite (id-Referenz). → Impressum-Blueprint mit markdown/text-Feldern (Core), Aufwand M.
3. **Header/Footer-Hardcodes** – Logo-Asset, Copyright-Text, „Nächster Treff"-CTA (Label+URL). → Global `default` (Site-Global) mit assets/text/link-Feldern (Core), Aufwand S–M.
4. **Wiederkehrende UI-Texte in Partials** – „Weiterlesen" (news-card), „Mehr erfahren" (hero-slider), „Zurück zu den Meldungen" (news), „Suchen"/Platzhalter/Treffer-Texte (suche + header), „Neuere"/„Ältere" (Pagination), alle Section-Headings. → Global `ui_texte` (text-Felder, Core), Aufwand S je Text; lohnt sich gebündelt als ein Umbau.

## Pro-Optionen (nur dokumentiert – Entscheidung trifft Andreas)

- **Home-Sections als flexible Abschnitte:** Bard oder Replicator/Grid auf dem `home`-Blueprint würden erlauben, Sections (News, Termine, Verbindungen, Newsletter, Mitglied, Spenden) inkl. Heading/Text/CTA frei anzuordnen und ein-/auszublenden (toggle). Core-Alternative: feste Felder am Home-Blueprint (einfacher, weniger flexibel). Aufwand L (Pro) vs. M (Core).
- **News-Card/Platzhalter** liegen im News-Template – laut Ticket News-Pipeline unberührt; bei Bedarf eigenes Folgeticket.
- Kalender-Teaser stammt aus externer GBS-API (`app/Services/GbsCalendar.php`) – grundsätzlich nicht CP-editierbar; ein manuelles Override-Feld wäre möglich, aber kein Content im engeren Sinn.

## Nächster Schritt (Phase 2)

Andreas wählt anhand dieser Matrix die Umbauten aus; je Umbau ein Folgeticket (Blueprint-Feld anlegen → Template umbauen → Hardcode ins Feld übernehmen → gerenderte Verifikation VM + Live-Preview).
