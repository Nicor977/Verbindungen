# Review-Log – Verbindungen Rhein-Main (IDEA-023)

Neueste oben. Dient für Nachprüfungen, ohne Diffs erneut abzurufen.

## Gesamt-Review (kein PR) – Code-Stand `main`
- Datum: 2026-12-28 · Geprüfter Stand: `ebfba17` (nach PR #5 und PR #6; index.html, sw.js, worker/worker.js, start-verbindungen.bat)
- Empfehlung: 🟡 nutzbar, kein Blocker; die zwei wichtigen Befunde (einer davon neu durch PR #6) sind behoben, offen sind nur 🔵-Punkte
- Offene Befunde:
  - [x] 🟠 `index.html:742` `tripKey()` (seit PR #6 auch zum Entfernen von Duplikaten): Schlüssel ist nur die erste Fahrt (Linie + Planabfahrt). Zwei Verbindungen mit derselben ersten Fahrt, aber anderem Weiter-/Umstieg, gelten als gleich; die zweite wird nicht angezeigt (Zeile 568). Geprüft mit Transitous: Mainz Hbf → Frankfurt Südbahnhof, 29.12. 08:30, zwei Verbindungen ab Tram 9 08:54; die schnellere (Ankunft 09:52) fehlt. Vorschlag: alle Fahrten in den Schlüssel aufnehmen. Behoben am 2026-12-28: Schlüssel aus allen Fahrten (Linie + Planabfahrt); Test im Browser zeigt beide Verbindungen ab 08:54.
  - [x] 🟠 `index.html:533`: Die minütliche Aktualisierung leert Verbindungen, „Direkt ab“ und „Alle Abfahrten“ sofort und füllt sie erst nach den Antworten (bei hängendem RMV bis 8 s) wieder. Die Seite schrumpft, die Scrollposition springt nach oben, aufgeklappte Details verschwinden kurz. Vorschlag: bei Aktualisierung (kein Nutzer-Tipp) alten Inhalt stehen lassen und erst beim Rendern ersetzen. Behoben am 2026-12-28: `search(…, auto)` für Minuten-Takt und Rückkehr in die App; die Liste wird erst beim Einfügen ersetzt (Test: Liste nie leer, Scrollposition bleibt).
  - [ ] 🔵 `index.html:546`: Auch 400 löst `refreshPlace()` aus. Transitous antwortet 400 bei „Ab/An“-Zeit außerhalb des Fahrplanfensters (z. B. in 3 Monaten), unbekannte IDs geben 404. Folge: 2 unnötige Geocode-Abfragen, im Pech wird eine gemerkte ID auf eine gleichnamige andere Haltestelle umgestellt, und der Fehlertext nennt „Internetverbindung prüfen“. Vorschlag: nur bei 404 erneuern, Servertext (`error`) anzeigen (siehe I-006).
  - Aus dem Review vom 2026-11-15 weiter offen (Zeilen verschoben): leeres Zeitfeld (jetzt Zeile 529, wirft vor dem `try`), RMV-Wartezeit (557, I-001), „Nur Deutschlandticket“ bei „Direkt ab“ (I-002), Aktualisierung bei verstecktem Tab bzw. nach Blättern (I-003).
- Geprüft ohne Befund: PR #6 „Frühere Verbindungen“ (Cursor je Richtung, Einfügen oben, Knöpfe), Laufnummer `searchSeq` (PR #5), `innerHTML`-Stellen weiter über `esc()`/`htmlToText()`, Zeitformat um Mitternacht und bei Zeitumstellung (`berlinParts` liefert 00:05 statt 24:05), Worker (Schlüssel, Whitelist, Anfragegrenze), Service Worker.
- Nach IMPROVEMENTS.md verschoben: I-008, I-009

## Gesamt-Review (kein PR) – Code-Stand `main`
- Datum: 2026-11-15 · Geprüfter Stand: `e7ebfdd` (index.html, sw.js, worker/worker.js, start-verbindungen.bat)
- Empfehlung: 🟡 nutzbar; die drei wichtigen Befunde sind behoben (Test lokal im Browser, 2026-11-15), offen sind nur 🔵-Punkte
- Offene Befunde:
  - [x] 🟠 `index.html` `search()`: kein Schutz gegen parallele Läufe (doppelte oder gemischte Liste). Behoben am 2026-11-15: Laufnummer `state.searchSeq`, veraltete Antworten werden verworfen.
  - [x] 🟠 `worker/worker.js`: Herkunftsprüfung per curl fälschbar, kein Rate-Limit. Entschärft am 2026-11-15: Grenze von 40 Anfragen je IP und Minute im Worker (einfacher Schutz im Arbeitsspeicher). Der Worker muss noch bei Cloudflare neu eingespielt werden.
  - [x] 🟠 `index.html` Stop-ID mit Feed-Namen `…Reference-Data-2026…`. Behoben am 2026-11-15: bei 4xx sucht `refreshPlace()` die Haltestelle über den Namen neu und speichert die neue ID in Favoriten und Stationen.
  - Kein Befund (Entscheidung Nico, 2026-11-15): „Direkt ab“ holt nur 200 Ankünfte rückwärts ab Start+150 min. Das ist bewusst nur ein Fallback für Fahrten, die der Routenplaner nicht zeigt; an großen Zielen darf der Kasten leer bleiben.
  - [ ] 🔵 `index.html:521`: `await rmvMessages` vor der Anzeige; hängt der Worker, erscheinen die Verbindungen bis zu 8 s später.
  - [ ] 🔵 `index.html:505`: leeres Zeitfeld bei „Ab“/„An“ → `toISOString()` wirft vor dem `try`, Tipp auf „Suchen“ tut scheinbar nichts.
  - [ ] 🔵 `index.html:560-622`: „Direkt ab“ und „Alle Abfahrten“ ignorieren „Nur Deutschlandticket“ (ICE erscheint, ggf. als „neu“).
  - [ ] 🔵 `index.html:535`: Minuten-Aktualisierung läuft bei verstecktem Tab weiter und endet nach einem Fehler oder nach „Spätere Verbindungen“.
- Geprüft ohne Befund: alle `innerHTML`-Stellen laufen durch `esc()`/`htmlToText()`; `accessId` aus der Anfrage wird im Worker verworfen; kein Schlüssel im Repo.
- Nach IMPROVEMENTS.md verschoben: I-001 bis I-007
