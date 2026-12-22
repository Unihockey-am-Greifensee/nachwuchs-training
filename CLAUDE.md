# Hinweise für Claude: nachwuchs-training

Trainingsplan-Generator der Grizzlys: Coaches wählen Stufe (U9, U11, U13, U16) und Schwerpunkt (Passen, Schiessen, Ballführen) und erhalten Einlaufen, zwei Übungen zum Schwerpunkt, eine Spielform und 30 Minuten Mätschle, mit YouTube-Vorschau, Teilen per WhatsApp und Druckansicht.

## Aufbau

- Eine einzige `index.html`, per iFrame in Google Sites eingebettet. Google Sites blockiert externe Schriften, darum sind Bungee und Inter als Base64 (woff2) direkt eingebettet. Logo: `Grizzlys_512x512.png`.
- Design wie die anderen Grizzlys-Tools: Orange `#FF6507`, Cremeweiss, 2-px-Rahmen ohne Schatten.

## Daten

- Die Übungen kommen beim Start live von coach.grizzlys.club (`GET /api/drills?bereich=kleinfeld`). Die Antwort enthält alle Übungen, auch die vom Grossfeld. Jede trägt `kategorien: [{ bereich, kategorieSlug }]` und erscheint im Generator in jeder passenden Kategorie mit `bereich` `kleinfeld`. Zuordnung: Die API-Kategorie `ballführen` (mit ü) heisst intern `ballfuehren`, `video` ist bereits eine YouTube-ID, `ab` ergibt die Stufe.
- Fällt die Schnittstelle aus oder bleibt eine Kategorie leer, greift der Snapshot `FALLBACK_EXERCISES` im Code. Er veraltet mit der Zeit.
- Die Herkunft `https://unihockey-am-greifensee.github.io` muss in der CORS-Liste des coach-Backends stehen. Fehlt sie, fällt der Generator ohne Meldung auf den Snapshot zurück. Bei Datenproblemen darum zuerst die Schnittstelle und die CORS-Liste prüfen.

## Veröffentlichen

Jeder Push auf `main` veröffentlicht über GitHub Pages (https://unihockey-am-greifensee.github.io/nachwuchs-training/). Das Repository ist öffentlich, und Pages veröffentlicht alle Dateien: hier keine internen Angaben ablegen.
