# TICKET-030 BEFUND 1: Alle drei neuen Globals ohne Daten – systematisch

Vibe-Gegencheck nach ALLEN vier Bündeln (28.11.): Struktur durchweg
sauber (21 Home-Blueprint-Felder + sämtliche Werte im Home-Entry,
Impressum-Entry vollständig, Templates/Partials korrekt umgestellt,
keine Hardcodes mehr). ABER ein systematischer Fehler:

## BEFUND 1 (KRITISCH): Global-Dateien ohne Werte

Alle drei neuen Globals enthalten NUR die Titel-Zeile:

1. content/globals/vereinsdaten.yaml – nur "title: Vereinsdaten".
   Es fehlen alle 10 Werte (vereinsname, strasse, plz_ort,
   vereinsregister, 3× vorsitzender, kontoinhaber, bank, iban)
   → /impressum rendert leere Adress-/Register-/Vorstands-/Konto-Zeilen.
2. content/globals/header_footer.yaml – nur "title: Header & Footer".
   Es fehlen Logo-Asset, Copyright-Text, „Nächster Treff"-CTA
   (Label + URL) → Header-/Footer-Texte rendern leer.
3. content/globals/ui_texte.yaml – nur "title: UI-Texte".
   Es fehlen alle UI-Labels („Weiterlesen", „Mehr erfahren",
   Such-Platzhalter ×2, „Suchen", „Keine Treffer für …", „N Treffer",
   Pagination „« Neuere"/„Ältere »", Leer-Hinweis /aktuelles,
   „Zurück zu den Meldungen") → rendern leer.

MUSTER: Entries haben ihre Werte (Home ✓, Impressum ✓) – Globals sind
alle leer. Der Datenumzug in Globals wurde überall übersprungen, die
Hardcode-Quellen bereits entfernt.

## FIX: Werte aus der Git-Historie übernehmen

Statamic speichert Global-Daten DIREKT in der jeweiligen Global-YAML
(top-level nach "title:"). Quellen je Global (Eltern-Commit des
jeweiligen Umbau-Commits):

- vereinsdaten: git show <parent>:statamic-site/content/collections/
  pages/kontakt.md – dort standen alle 10 Werte; alternativ steht
  der Inhalt noch im Live-Render von gbs-bodensee.de/impressum
- header_footer: git show <parent>:…/partials/header.antlers.html und
  footer.antlers.html (Logo-Pfad, Copyright-Zeile, CTA-Label + URL)
- ui_texte: git show <parent>: der Partials hero-slider, news-card,
  news, news-index, search, header – vollständige Liste im
  TICKET-029-Inventur, Abschnitt „Wiederkehrende UI-Texte"

## BEFUND 2: Verifikation fehlt komplett

docs/ticket-030-vorher/ und docs/ticket-030-nachher/ sind leer oder
fehlen. Die laut Ticket geforderten Vorher/Nachher-Screenshots fehlen.

FIX: Vorher-Referenz aus dem Parent-Commit (git worktree) bzw. dem
VM-Snapshot „vor-ticket-030"; Nachher-Screenshots nach dem Global-Fix;
pixelidentisch vergleichen.

**REGEL (für alle weiteren Tickets): Nach jedem Umbau RENDER PRÜFEN.
Ein einziger Blick auf die gerenderte Seite hätte den leeren Global
sofort gezeigt – Struktur bauen genügt nicht.**

## ABNAHME (nach Fix)

- Alle 11 Bereiche gerendert pixelidentisch zur Vorher-Referenz
- Alle drei Globals im CP editierbar und wirksam (je ein Beispiel-
  Edit im CP + Screenshot, danach zurücksetzen)
- Screenshots in docs/ticket-030-vorher/ + docs/ticket-030-nachher/
- Push; Vibe-Gegencheck wird über ALLE vier Bündel wiederholt

---

## GEGENPRÜFUNG (Vibe, 28.11.2026): Befund nicht reproduzierbar

Evidence in `docs/ticket-030-befund-1-antwort.md`:

- Die Werte liegen in `content/globals/default/{handle}.yaml` (Site-Handle
  „default“) – Top-Level-Dateien enthalten bei ALLEN Globals (auch den
  5 Bestands-Globals wie `spenden`) nur `title:`. Das ist die
  Projekt-Konvention, kein Datenverlust.
- App-Bootstrap: `vereinsdaten` 10 Werte, `header_footer` 4 Werte,
  `ui_texte` 10 Werte; alle 8 Sets registriert.
- Live-Render lokal: /impressum, /, /aktuelles, /suche, News-Detail zeigen
  sämtliche Werte; HTML-Vergleich aller 11 Bereiche vs.
  `docs/ticket-030-vorher/`: **11/11 identisch**.
- `docs/ticket-030-vorher/` + `docs/ticket-030-nachher/`: 70 Dateien in
  Git (HTML + PNG + CP-Nachweis), nicht leer.
