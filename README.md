# Hausmeisterdienst 3.0 - Offline PWA

Für iPhone 6s (iOS 15) und iPhone 11 als Web-App vorgesehen. Keine Cloud, kein Login, keine Netzwerkanfragen für Arbeitsdaten. Auf dem iPhone 6s vor produktiver Nutzung besonders gründlich testen.

## Update auf GitHub
1. Vorher in der alten App unter **Datensicherung** eine JSON-Sicherung erstellen.
2. Diese sechs Dateien entpacken und im bestehenden Repository `zeittracking-winterdienst` hochladen: `index.html`, `app.js`, `sw.js`, `manifest.webmanifest`, `icon.svg`, `README.md`.
3. Gleichnamige Dateien ersetzen und committen. GitHub Pages bleibt `main` / `(root)`.
4. Bestehende App bei Internetverbindung neu öffnen. Der Service Worker aktualisiert den Offline-Cache.

## Funktionen
- Kunden mit aufklappbaren, beliebig vielen Objekten und Objektfotos
- Start/Stopp mit Streusalz in kg und frei benennbaren Betriebsmitteln, Mengen, Einheiten
- Manuelle Zeiten mit separaten Datums-, Stunden- und Minutenfeldern, Notizen
- Letzte Einträge mit Bild oder farbigen Kundeninitialen
- Auswertung mit Kreisdiagramm, Prozenten, Tabelle, Filtern, CSV und Druckansicht
- JSON-Sicherung und Wiederherstellung in eigenem Tab
- Lokale IndexedDB und Offline-Cache

## Daten und Einschränkungen
Die App nutzt absichtlich weiterhin die lokale Datenbank `winterdienst-lokal-v1`, damit vorhandene Daten unter derselben Website-Adresse und im selben Browserprofil erhalten bleiben können. Browserdaten löschen oder die App deinstallieren kann Datenverlust verursachen. Immer externe JSON-Sicherungen erstellen. Die Auswertung ordnet Einsätze dem Startdatum zu. CSV lässt sich in Excel öffnen; es ist keine echte XLSX-Datei. Druckansicht verwendet die Druckfunktion des Browsers (auf dem iPhone ggf. als PDF speichern). Ein direktes Kopieren der PWA-Dateien per iPhone-USB-Kabel in Windows Downloads ist nicht möglich, weil Safari-PWAs keine Apple-Dateifreigabe-App sind. Offline-Alternative: CSV über das iPhone-Teilen-Menü in Dateien sichern, mit kompatiblem Lightning-USB-Adapter auf einen USB-Stick kopieren, dann am Windows-PC nach Downloads kopieren.

## Qualität
Quellcode wurde syntaktisch geprüft, aber nicht auf einem realen iPhone 6s oder 11 getestet. Bitte vor produktivem Einsatz alle Kernfunktionen, CSV, Druck, Sicherung und Offline-Modus prüfen.
