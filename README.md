# Zeittracking Winterdienst - Offline PWA

**Für Windows und iPhone 11.** Keine Xcode-Installation nötig. Die App läuft als Web-App mit lokalem IndexedDB-Speicher und Service-Worker-Offline-Cache.

## Auf GitHub hochladen
1. Neues öffentliches Repository anlegen (z. B. `zeittracking-winterdienst`).
2. **Alle Dateien aus diesem ZIP direkt ins Hauptverzeichnis** des Repositorys hochladen, nicht die ZIP-Datei selbst.
3. `Settings` > `Pages` > `Build and deployment` > `Deploy from a branch` > `main` > `/(root)` > `Save`.
4. Die veröffentlichte Adresse ist üblicherweise `https://DEINNAME.github.io/zeittracking-winterdienst/`.
5. Auf dem iPhone in **Safari** öffnen, Teilen > **Zum Home-Bildschirm** > **Als Web-App öffnen** > Hinzufügen.
6. Die App einmal vollständig online öffnen, dann Flugmodus testen.

## Datenschutz
Es gibt keinen Backend-Server, keine Anmeldung, keine Cloud-Datenbank und keine Datenübertragung durch den App-Code. Kunden, Bilder und Zeiten werden ausschließlich in IndexedDB auf dem Gerät gespeichert. GitHub Pages hostet nur öffentliche Programmdateien. E-Mail-Versand/Dateiteilen wird vom Betriebssystem ausgeführt und benötigt gegebenenfalls Internet.

## Sicherung
Unter **Auswertung** kann eine vollständige JSON-Sicherung exportiert und wiederhergestellt werden. Regelmäßig sichern! iOS kann Websitedaten bei bestimmten Aktionen entfernen; die Sicherung außerhalb der App aufbewahren. CSV ist für Excel geeignet, aber keine native XLSX-Datei.

## Grenzen
Kein App-Store-Paket und keine native iOS-App. Service Worker benötigt HTTPS (GitHub Pages bietet HTTPS). Vor dem produktiven Einsatz Offline-Modus, Sicherung und CSV mit eigenen Testdaten prüfen. Kein automatischer Datenabgleich zwischen Geräten. Beim Ändern von Kunden-/Objektnamen bleiben Verknüpfungen über IDs erhalten.
