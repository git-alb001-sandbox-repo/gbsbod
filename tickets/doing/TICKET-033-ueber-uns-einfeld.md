# TICKET-033: Über-uns-Seite auf ein Markdown-Feld umstellen

Andreas-Vorgabe (29.11.), Fortsetzung des Design-Prinzips aus
TICKET-032: Reine Inhaltsseiten = EIN Markdown-Feld statt Feld-
splitterung; dynamische Blöcke bleiben strukturiert.
Vorbild: datenschutz (title + content).

## UMBAU

1. Blueprint ueber-uns reduzieren auf title + content (markdown,
   Toolbar + Preview, wie datenschutz). Entfallen: sämtliche
   Section-Textfelder (u. a. das Die-GBS-Intro, Hochschulgruppe,
   Netzwerk, Verbindungen-Text – genaue Handles dem aktuellen
   Blueprint entnehmen) inklusive ihrer hardcoded Headings.
2. ueber-uns.md: alle Texte in EINEN content-Markdown falten,
   Wortlaut 1:1 aus den bisherigen Entry-Feldern übernehmen,
   Struktur visuell identisch zur heutigen Seite:
   - Intro-Absätze (bisheriges Die-GBS-Feld, OHNE eigene
     Überschrift – das „Die GBS"-Heading ist seit TICKET-025
     bewusst entfernt)
   - ## Hochschulgruppe + Text
   - ## Netzwerk + Text
   - ## Verbindungen + Text
3. ueber-uns.antlers.html: h1 {{ title }} + {{ content }} +
   Verbindungs-Grid (Collection verbindungen – BLEIBT BESTEHEN!).
   WICHTIG: Der Anker id="verbindungen" muss erhalten bleiben –
   die Startseite verlinkt auf /ueber-uns#verbindungen (Feld
   verbindungen_more_url im Home-Entry). Aktuelle Anker-Position
   prüfen und äquivalent erhalten; Anchor-Sprungtest in der
   Verifikation!
4. Collection verbindungen UNANGETASTET (dynamischer Block, auch
   auf der Startseite im Einsatz, CP-editierbar über Collections).
5. Vorher/Nachher-Doku wie gehabt (docs/ticket-033-vorher/ und
   -nachher/, HTML + PNG, 1920/375). HTML-Vergleich gegen den
   aktuellen Stand; renderingbedingte Markup-Unterschiede als
   gleichwertig dokumentieren. Ziel: visuell identisch.
6. Commit + push; Teilergebnisse sofort.

## ABNAHME

- /ueber-uns visuell identisch zur heutigen Darstellung
  (inklusive Verbindungs-Grid)
- Anchor /ueber-uns#verbindungen springt korrekt (Test!)
- CP: alle Texte über EIN Feld editierbar (Andreas-Test im CP
  mit Live-Preview, dann zurücksetzen)
- Vibe-Gegencheck

## VERMERK (Umsetzung)

- Vorher-Snapshot: `docs/ticket-033-vorher/` (HTML + PNG 1920/375, lokal `php artisan serve`).
- Umbau: Blueprint `ueber-uns` auf title + content reduziert; `ueber-uns.md` alle Section-Texte wortlaut 1:1 in EIN content-Feld (Intro ohne Heading, ## Hochschulgruppe, ## Netzwerk, ## Verbindungen); Template auf `h1 {{ title }}` + `{{ content }}` + Verbindungs-Grid reduziert; Anker `id="verbindungen"` an der Grid-Section erhalten; Collection `verbindungen` unberührt.
- Damit die Seite visuell identisch bleibt: scoped CSS `.ueber-uns-page h2` übernimmt das bisherige `.section-heading`-Styling (Farbe `var(--color-primary)`, Margin 56px/28px) – ohne Section-Wrapper/h2-Klasse wäre h2 sonst in anderer Farbe/Abstand gerendert. Build lokal via `npm run build` (public/build gitignored).
- Verifikation: `docs/ticket-033-nachher/` – HTML-Textinhalte 1:1 identisch (nur section-Wrapper und h2-Klasse entfallen, gleichwertig); PNGs 1920 + 375 **byte-identisch** zum Vorher. Anchor-Test: /ueber-uns#verbindungen scrollt auf den Grid-Bereich (Screenshot mit/ohne Fragment verschieden, id vorhanden). Home-Link `verbindungen_more_url: /ueber-uns#verbindungen` unverändert gültig.
- Commits: Vorher-Snapshot, Umbau, Nachher-Snapshot – alle gepusht.
- Offen für Andreas: manuelle Abnahme im CP (alle Texte über EIN Feld mit Live-Preview, dann zurücksetzen); Status doing→done manuell.
