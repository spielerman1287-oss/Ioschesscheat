PUPSI SCHACH-LABOR – aktualisierte iPad-PWA

Diese Version ist eine eigenständige Website-App. Der Button „Chess.com öffnen“ öffnet Chess.com separat. Der runde ♟-Button klappt die Einstellungssektion auf. Die Seite kann nicht in Chess.com hinein injizieren, die Chess.com-App nicht auslesen und kein Overlay über andere Apps legen; iPadOS/Safari erlauben das einer normalen Website nicht.

Analyse ist für FEN-Stellungen aus beendeten Partien/Training vorgesehen. Keine Engine-Hilfe in laufenden Online-Partien.

UPDATE AUF GITHUB:
1. Repository öffnen.
2. Für jede bestehende Datei auf GitHub die Datei öffnen → Stiftsymbol (Edit) → gesamten Inhalt ersetzen → Commit changes.
3. Dateien: index.html, style.css, app.js, manifest.webmanifest, sw.js.
4. Im Ordner stockfish die beiden Dateien stockfish.js und stockfish.wasm ebenfalls ersetzen/hochladen.
5. GitHub Pages braucht kurz zum Aktualisieren. Auf dem iPad Safari-Website neu laden. Falls alte Version erscheint: Einstellungen > Safari > Verlauf und Websitedaten löschen oder Home-Bildschirm-App nach etwas Wartezeit erneut öffnen.
6. GitHub Pages URL und „Zum Home-Bildschirm“ bleiben gleich, wenn Repository/URL unverändert bleibt.

Die Stockfish-Dateien stammen aus dem vom Nutzer bereitgestellten Archiv. Stockfish ist GPLv3; Lizenzhinweise der Originaldistribution beachten.
