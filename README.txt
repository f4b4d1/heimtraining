HEIMTRAINING PWA – Installation

1. ZIP entpacken.
2. Auf github.com ein neues öffentliches Repository erstellen (z.B. heimtraining).
3. index.html, manifest.json, sw.js und beide PNG-Dateien ins Hauptverzeichnis hochladen.
4. Settings > Pages > Deploy from a branch > main / (root) > Save.
5. Veröffentlichte HTTPS-Adresse in Chrome auf Android öffnen. Browsermenü > App installieren / Zum Startbildschirm hinzufügen.
6. Einmal online öffnen, danach ist der Trainingsplan offline verfügbar. Externe Animationen bleiben online.

Datensicherung: Unter Regeln > Datensicherung & App regelmäßig exportieren. Import ersetzt den bisherigen Fortschritt nach Bestätigung. Keine Cloud-Synchronisation.

Bestehender Fortschritt aus der lokalen HTML-Datei: Die alte Datei zuerst sichern. Falls dein Browser lokale Speicherung für dieselbe Datei beibehält, kannst du die alte HTML-Datei am exakt gleichen Pfad und unter exakt gleichem Namen durch die mitgelieferte fortschritt-export.html ersetzen, im selben Browser öffnen und unter Regeln exportieren. Das ist browserabhängig und nicht garantiert. Die exportierte JSON-Datei dann in der PWA importieren. fortschritt-export.html muss nicht auf GitHub hochgeladen werden.

Updates: Dateien im selben Repository ersetzen. Bei Änderungen am Offline-Dateisatz CACHE in sw.js hochzählen. Die URL und den localStorage-Schlüssel unverändert lassen. Vor Updates Backup erstellen.
