SCHACH-LABOR – iPad-Web-App

Diese Version ist eine eigenständige Analysehilfe für FEN-Stellungen aus beendeten Partien. Sie verbindet sich NICHT mit Chess.com und liest keine andere App aus.

WICHTIG: Eine PWA muss einmal über HTTPS bereitgestellt werden, damit Safari sie zum Home-Bildschirm hinzufügen und offline speichern kann. Nur die ZIP-Datei in „Dateien“ anzutippen reicht dafür nicht.

Einrichtung ausschließlich am iPad:
1. Entpacke die ZIP-Datei in der Dateien-App.
2. Öffne github.com in Safari und melde dich an/erstelle ein Konto.
3. Erstelle ein neues öffentliches Repository, z. B. „schach-labor“.
4. Lade alle Dateien und den Ordner „stockfish“ aus diesem Paket hoch (Add file → Upload files).
5. Repository Settings → Pages → Deploy from a branch → main / root → Save.
6. Warte, bis GitHub Pages eine HTTPS-Adresse anzeigt. Öffne diese Adresse in Safari.
7. Teilen → Zum Home-Bildschirm. Danach einmal online öffnen, damit die Dateien zwischengespeichert werden.

Bedienung:
- FEN einer Stellung aus einer bereits beendeten Partie einfügen.
- Analysetiefe wählen und „Stellung analysieren“ drücken.
- Der beste Zug wird als UCI-Zug angezeigt (z. B. e2e4). Die Engine läuft auf dem iPad.

Hinweis: Dies ist ein einfacher erster Prototyp. Er enthält noch kein grafisches Schachbrett und keinen PGN-Importer. Stockfish-Engine-Dateien stammen aus der vom Nutzer bereitgestellten ZIP-Datei; Lizenz-/Copyright-Hinweise sind in der ursprünglichen Quelle enthalten.
