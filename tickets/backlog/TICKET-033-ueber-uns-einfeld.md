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
