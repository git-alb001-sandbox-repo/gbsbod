# TICKET-029: CP-Editierbarkeit erhöhen – Inventur der "im Code versteckten" Inhalte

Andreas-Vorgabe (28.11.2026): Zu viele sichtbare Seiteninhalte sind fest in
Templates codiert – jede kleine Änderung erfordert die CLI. Ziel: Was
Andreas im CP sieht, soll er im CP ändern können.

## PHASE 1: INVENTUR (dieses Tickets)

Systematische Matrix je Seite (/, /aktuelles, /termine, /ueber-uns,
/kontakt, /suche, /datenschutz, /impressum, News-Detail, Header, Footer):

| Seite | Sichtbarer Abschnitt | Quelle (Blueprint-Feld / Global / Template-Hardcode / Asset) | CP-editierbar? | Umbau-Aufwand (S/M/L) | Core-Feldtyp oder nur Pro? |

Lieferart: docs/ticket-029-cp-inventur.md + kurze Zusammenfassung der
Top-Schmerzstellen. Wichtig: Nur CONTENT-Inhalte zählen als
Umbau-Kandidaten (Texte, Links, CTAs, Bild+Caption, Ein/Aus-Schalter) –
Layout-Struktur bleibt legitim im Template!

## PHASE 2: PRIORISIERUNG (nach Andreas-Review)

Andreas wählt anhand der Matrix die Umbauten; je Umbau ein Folgeticket:
Blueprint-Feld anlegen, Template auf Feld umbauen, bestehenden Hardcode
ins Feld übernehmen, gerenderte Verifikation (VM + Live-Preview).

## RAHMENBEDINGUNGEN

- NEWS-PIPELINE UNBERÜHRT: News-Entries bleiben .md + Konverter-Workflow;
  Scope sind nur Pages, Globals und deren Blueprints.
- Core-Bordmittel zuerst (text, textarea, markdown, assets, link,
  toggle, select). Für wiederholbare/flexible Abschnitte die Pro-Optionen
  (Bard/Grid/Replicator) NUR dokumentieren – die Pro-Entscheidung trifft
  Andreas mit der Inventur in der Hand.
- Nach jedem Umbau muss Andreas den Abschnitt im CP ändern und im
  Live-Preview kontrollieren können.
- Teilergebnisse sofort committen + pushen.

## ABNAHME

- Matrix vollständig (jede Seite, jeder sichtbare Abschnitt)
- Hardcode-Inhalte konkret benannt (echte Texte/Links)
- Aufwand je Umbaukandidat geschätzt
- Andreas priorisiert → Folgetickets entstehen
