# TICKET-032: Impressum auf ein einziges Markdown-Feld umstellen

Andreas-Vorgabe (29.11.): Keine granularen Felder im Impressum –
EIN Markdown-Feld für den gesamten Inhalt. Wiederverwendung der
Daten auf anderen Seiten ist unnötig (einziger Verbraucher war
das Impressum selbst). Vorbild: datenschutz/kontakt/termine
laufen bereits über das content-Feld.

## UMBAU

1. Impressum-Blueprint reduzieren auf title + content (markdown,
   Toolbar + Preview, exakt wie beim Datenschutz-Blueprint);
   alle Einzelfelder entfallen (intro, 4 Labels, 3 Headings,
   webadressen, haftungsausschluss, distanzierung).
2. impressum.md: gesamten Inhalt in EINEN content-Markdown
   falten, Werte aus content/globals/default/vereinsdaten.yaml
   übernehmen – Struktur visuell identisch zur heutigen Seite
   (Intro-Absatz, Adresse, „Vereinsregister:", Vorstände,
   ## Kontodaten, ## Webadressen, ## Haftungsausschluss,
   ## Distanzierung).
3. impressum.antlers.html auf das Minimal-Layout reduzieren
   (h1 {{ title }} + {{ content }}, wie datenschutz).
4. Global `vereinsdaten` ENTFERNEN (Set-YAML, default/-Werte,
   Blueprint) – verwaist nach dem Umbau.
5. Vorher/Nachher-Doku wie gehabt (docs/ticket-032-vorher/
   und -nachher/, HTML + PNG): visuelle Identität gegen den
   aktuellen Stand; Rendering-bedingte Markup-Änderungen
   (z. B. p→p mit <br>) als gleichwertig dokumentieren.
6. Commit + push; Teilergebnisse sofort.

## ABNAHME

- /impressum visuell identisch zur heutigen Darstellung
- CP: gesamter Inhalt über EIN Feld editierbar (Andreas-Test
  im CP mit Live-Preview, dann zurücksetzen)
- Vibe-Gegencheck
