# Changelog

## 1.2.1
- Pfade, die mit dem Ordnernamen beginnen, werden jetzt auch mit führendem `/` oder `./` erkannt (z. B. `/JWR Immobilien GbR/Bestand/…`). Vorher wurde das Präfix nur ohne Schrägstrich abgeschnitten und der Pfad lief ins Leere. Der Vergleich ignoriert außerdem Groß-/Kleinschreibung und Unicode-Form.

## 1.2.0
- Neue Option `extra_folders`: zusätzliche MyCloud-Ordner freigeben. Voreingestellt ist `/media/WDMycloud/Scans`, erreichbar als `Scans/…`.
- Der Zusatzordner erscheint in `list_dir` und `search` der Wurzel; `move`/`copy` funktionieren zwischen Scans und JWR-Ablage (z. B. Scan nach `Bestand/00_Eingang` einsortieren).

## 1.1.2
- Pfade mit Umlauten werden unabhängig von der Unicode-Schreibweise gefunden (NFD vom Mac vs. NFC vom Client). Vorher meldeten alle Werkzeuge „Nicht gefunden“, obwohl list_dir die Datei zeigte.

## 1.1.1
- Header-Name auf `x-api-key` geändert (in claude.ai frei wählbarer Standardname).

## 1.1.0
- Zweiter Schlüssel: Header `x-api-key` (Option `client_key`) wird von der Brücke geprüft.
- Webhook-ID jetzt 100 Zeichen (Buchstaben/Ziffern); bestehende IDs werden einmalig ersetzt.
- Keine voreingestellte externe Adresse mehr.

## 1.0.1
- Brücke: Webhook nur mit POST/GET registrieren (HA unterstützt kein DELETE).

## 1.0.0
- Erste Version: list_dir, search, file_info, read_text, render_pdf_page, read_image, read_bytes, write_file, move, copy, make_dir, mark_done.
- Zugang über HA-Webhook (Integration „JWR MCP Bridge“), kein offener Port.
