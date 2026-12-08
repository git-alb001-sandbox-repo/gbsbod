# TICKET-035 – Externe Links in Markdown-Inhalten: target="_blank"

Status: backlog
Priorität: niedrig (kein akuter Anlass, später durchführen)
Datum: 08.12.2026
Quelle: Andreas-Auftrag 08.12.2026

## Aufgabe

Externe Links in Markdown-Inhalten (insbesondere Meldungen) sollen sich in
einem neuen Tab öffnen (target="_blank" mit rel="noopener noreferrer").
Interne Links (gbs-bodensee.de inkl. www/Subdomains) und mailto:-Links
bleiben unverändert.

KEINE Inhaltsänderung: Die 108 Meldungen und alle Pages-Entries werden
NICHT angefasst. Die Lösung läuft im Markdown-Parser (league/commonmark
ExternalLinkExtension, über Statamics mitgeliefertes league/commonmark
verfügbar) und wirkt renderseitig auf ALLE Markdown-Felder automatisch,
inkl. CP-Vorschau.

Bewusster Geltungsbereich (Andreas-Entscheid): SITE-WEIT, d. h. alle
Markdown-Felder (News-Content, Impressum, Kontakt, Über-uns, Startseite),
nicht nur News-Detailseiten. Nav-/Template-Links sind kein Markdown und
nicht Teil dieses Tickets.

Referenzen:
- https://statamic.dev/frontend/markdown (Config unter config/statamic/markdown.php)
- https://commonmark.thephpleague.com/2.x/extensions/external-links/

## Schritte

1. Sanity-Check: league/commonmark vorhanden und Extension-Klasse
   auflösbar (League\CommonMark\Extension\ExternalLink\ExternalLinkExtension).

2. Prüfen, ob config/statamic/markdown.php im Repo existiert (Statamic
   veröffentlicht die Config erst auf Wunsch); falls nicht, minimal
   anlegen. Ergänzen (nur die Overrides):

       'configs' => [
           'default' => [
               'external_link' => [
                   'internal_hosts' => ['/(^|\.)gbs-bodensee\.de$/'],
                   'open_in_new_window' => true,
                   'nofollow' => '',
                   'noopener' => 'external',
                   'noreferrer' => 'external',
               ],
           ],
       ],

3. app/Providers/AppServiceProvider.php, boot():

       use League\CommonMark\Extension\ExternalLink\ExternalLinkExtension;
       use Statamic\Facades\Markdown;

       Markdown::addExtension(fn () => new ExternalLinkExtension);

4. VM-Verifikation GERENDERT (nicht nur Quellcode), Protokoll nach docs/:
   - Meldung mit externem Link (z. B. hpd.de): <a ... target="_blank"
     rel="noopener noreferrer">
   - Interner Link (relativer Pfad und gbs-bodensee.de/www-Variante): OHNE
     target
   - mailto:-Link: unverändert
   - CP-Vorschau einer Meldung: externer Link öffnet neuen Tab

5. Commit + Push (max.-30-Min-Regel). Statuswechsel doing→done erst nach
   Andreas-Abnahme.

## Deploy (später, separat)

Code-only, 2 Dateien (kein Vite-Build, kein Content-Deploy, kein
Such-Reindex, da die Suche den Quelltext indiziert):
Upload → pro-Datei-Gegenprüfung auf dem Server → volle Cache-Runde
(cache:clear + statamic:stache:clear + view:clear, alle mit
APP_RUNNING_IN_CONSOLE=true php8.3-Präfix) → Smoke-Check: gerenderte
Meldung mit externem Link zeigt target="_blank".

## Akzeptanzkriterien

- [ ] Externe Links in Markdown-Inhalten rendern mit target="_blank"
      rel="noopener noreferrer"
- [ ] Interne Links (gbs-bodensee.de inkl. www/Subdomains) ohne target
- [ ] mailto:-Links unverändert
- [ ] Keine .md-Datei geändert (git diff: nur die Code-Dateien)
- [ ] CP-Vorschau zeigt das Verhalten
- [ ] Gerenderte Verifikation dokumentiert (docs/)

## Vermerk (CLI, ausfüllen)

- Entscheidungen/Abweichungen hier dokumentieren (Lehre aus TICKET-003,
  Befund 4).
