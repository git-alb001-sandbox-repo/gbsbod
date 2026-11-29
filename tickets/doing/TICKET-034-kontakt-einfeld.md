# TICKET-034: Kontakt-Seite auf ein Markdown-Feld umstellen

Andreas-Vorgabe (29.11.), Fortsetzung des Design-Prinzips aus
TICKET-032/033 – Andreas-Entscheidung zur Ansprechpartner-Liste:
Auch die Liste wandert ins Markdown-Feld (einziges Feld für die
gesamte Seite, keine strukturierten Reste). Vorbild: datenschutz.

## UMBAU

1. Blueprint kontakt reduzieren auf title + content (markdown,
   Toolbar + Preview, wie datavadoc/datenschutz). Entfallen:
   das Feld email_intro UND das Replicator-Feld ansprechpartner.
2. kontakt.md: den gesamten Seiteninhalt in EINEN content-
   Markdown falten, Werte 1:1 aus den bisherigen Feldern
   übernehmen:
   - Bisheriger content-Text (Intro)
   - Bisheriger email_intro-Satz („Sie erreichen uns per E-Mail
     über die folgenden Links:" – Wortlaut dem Template/Entry
     entnehmen)
   - Die 5 Ansprechpartner als Markdown-Liste, z. B.:
     - **Rolle:** [Name](mailto:adresse@...) – je Zeile
       Rolle, Name und E-Mail aus den Replicator-Werten
     (Reihenfolge der Einträge beibehalten)
3. kontakt.antlers.html reduzieren auf das Minimal-Layout
   (h1 {{ title }} + {{ content }}, wie datenschutz).
4. Optik: Das bisherige Listen-Styling (ul.kontakt-liste mit
   hervorgehobener Rolle) visuell so nah wie möglich erhalten –
   falls nötig mit angepasstem CSS für die Markdown-Liste.
   Ergebnis als gleichwertig dokumentieren.
5. Vorher/Nachher-Doku wie gehabt (docs/ticket-034-vorher/ und
   -nachher/, HTML + PNG, 1920/375), HTML-Vergleich gegen den
   aktuellen Stand; Unterschiede durch Markdown-Rendering als
   gleichwertig dokumentieren.
6. Commit + push; Teilergebnisse sofort.

## ABNAHME

- /kontakt visuell gleichwertig zur heutigen Darstellung
  (Intro, Satz, Liste mit 5 Ansprechpartnern, mailto-Links)
- CP: die GESAMTE Seite über EIN Feld editierbar
  (Andreas-Test im CP mit Live-Preview, dann zurücksetzen)
- Vibe-Gegencheck

## VERMERK (Umsetzung)

- Vorher-Snapshot: `docs/ticket-034-vorher/` (HTML + PNG 1920/375, lokal `php artisan serve`).
- Umbau: Blueprint `kontakt` auf title + content reduziert (email_intro, email und Replicator ansprechpartner entfallen; das Feld `email` wurde nirgends gerendert); `kontakt.md` gesamter Inhalt in EIN content-Feld (Intro, E-Mail-Intro-Satz, 5 Ansprechpartner als Markdown-Liste `**Rolle:** [Name](mailto:…)`, Reihenfolge beibehalten); Template auf `h1 {{ title }}` + `{{ content }}` reduziert.
- Optik: CSS scoped auf `.kontakt-page` repliziert das bisherige ul.kontakt-liste/span.kontakt-rolle (Trennlinien, Padding inkl. nth-child-Sonderfällen, min-width 297px, Rolle nicht fett/grau wie zuvor). Build lokal via `npm run build` (public/build gitignored).
- Verifikation: `docs/ticket-034-nachher/` – PNGs 1920 + 375 **byte-identisch** zum Vorher; HTML unterscheidet sich nur strukturell (ul/li/strong statt ul.kontakt-liste/span.kontakt-rolle) – gleichwertig.
- Commits: Vorher-Snapshot, Umbau, Nachher-Snapshot – alle gepusht.
- Offen für Andreas: manuelle Abnahme im CP (gesamte Seite über EIN Feld mit Live-Preview, dann zurücksetzen); Status doing→done manuell.
