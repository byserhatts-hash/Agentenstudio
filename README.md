# AgentenStudio – reparierte Version

## Start
- `index.html` ist jetzt vollständig eigenständig und kann direkt im Browser geöffnet oder als einzelne Datei veröffentlicht werden.
- `styles.css` und `js/app.js` bleiben zusätzlich als getrennte, bearbeitbare Quelldateien erhalten.
- Für die getrennte Entwicklung kann `index.html` auf die externen Dateien umgestellt werden; die gebündelte Datei benötigt diese Dateien nicht.

## Reparaturen
- Werkzeugleiste ist mit den tatsächlichen Werkzeugzuständen verbunden.
- Ziehen von Objekten funktioniert auch dann weiter, wenn der Mauszeiger den Canvas-Rand verlässt.
- Linien verschieben ihre Endpunkte korrekt mit.
- Änderungen an Objektposition und -größe werden aktualisiert und gespeichert.

## Start lokal
```bash
python3 -m http.server 8000
```
Dann `http://localhost:8000` öffnen.
