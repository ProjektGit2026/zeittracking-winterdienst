# Hausmeisterdienst - Offline-Zeiterfassung (PWA)

Für Windows und iPhone 11. Kunden, Objekte, Fotos, Tätigkeiten inklusive Sonstiges, Timer, manuelle Zeiten, Auswertungen, CSV für Excel, Dateiteilen, Hell/Dunkel, lokale Datensicherung.

## GitHub aktualisieren
1. Im bisherigen Repository `zeittracking-winterdienst` unter **Code > Add file > Upload files** die Dateien `index.html`, `app.js`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `README.md` hochladen und gleichnamige Dateien ersetzen.
2. Änderungen committen. **Settings > Pages** bleibt auf `main` und `/(root)`.
3. Bestehende App öffnen und bei Bedarf neu laden. Wenn alte Darstellung aus dem Cache erscheint, App bei Internetverbindung neu öffnen.
4. Auf iPhone in Safari über **Teilen > Zum Home-Bildschirm** installieren.

## Datenerhalt
Die lokale IndexedDB nutzt **absichtlich denselben Datenbanknamen** `winterdienst-lokal-v1` wie die vorherige Version. Auf **derselben GitHub-Pages-Adresse und im selben Browser-/App-Speicher** sollen bestehende Daten erhalten bleiben. Die Anwendung überträgt keine Kundendaten an GitHub. Unbedingt **vor dem Update eine JSON-Sicherung** unter Auswertung erstellen. Das Löschen der Web-App, das Löschen von Websitedaten oder ein anderer Hostname kann lokale Daten unzugänglich machen.

## CSV / E-Mail
CSV ist in Excel lesbar, aber keine native XLSX-Datei. Der E-Mail-Knopf öffnet auf unterstützten Geräten das System-Teilen-Menü für die CSV-Datei; andernfalls wird sie heruntergeladen und muss manuell an eine E-Mail angehängt werden. Für E-Mail-Versand wird eine eingerichtete Mail-App und meist Internet benötigt.

## Technische Hinweise
Offline-Cache mit Service Worker (HTTPS/GitHub Pages erforderlich). Keine Server-Datenbank, keine Anmeldung, keine Cloud-Synchronisierung. Die grünen Werte zeigen **heute erfasste Stunden** auf der Wochenkarte und **diese Woche erfasste Stunden im aktuellen Monat** auf der Monatskarte. Zeitbuchungen über Mitternacht werden in der Auswertung ihrem Startdatum zugeordnet. Vor produktiver Nutzung auf iPhone und Windows testen und regelmäßig sichern.
