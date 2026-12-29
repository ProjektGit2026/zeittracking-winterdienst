# Hausmeisterdienst 4.0 - Offline PWA

Für GitHub Pages: Alle fünf Dateien im Repository-Hauptverzeichnis ablegen und unter Settings > Pages die Veröffentlichung von `main` / `(root)` aktivieren. Die App danach in Safari über Teilen > Zum Home-Bildschirm hinzufügen.

## Funktionen
- Kunden mit beliebig vielen Objekten und optionalen Bildern
- Zeit starten, stoppen, manuell erfassen, bearbeiten und mit Bestätigung löschen
- Betriebsmitteltabelle mit frei erweiterbaren Zeilen und Mengen, Vorschlag Streusalz bei Winterdienst
- Wochen-/Monatsstunden, letzte Einträge, Tätigkeiten und Notizen
- Auswertung nach Kunde, Objekt, Tätigkeit und Zeitraum; Kreisdiagramm, CSV, Druck
- Lokale Datensicherung als JSON und Wiederherstellung
- Zeitgesteuerte lokale Sicherung bei geöffneter App (täglich/wöchentlich, Uhrzeit), maximal 10 Kopien

## Wichtige Grenzen
- Keine Sicherung bei geschlossener App zum exakten Termin; Safari/iOS bietet dafür keine verlässliche Hintergrundausführung. Automatische Kopien liegen im selben Browser-Speicher und sind **kein** Schutz bei Datenlöschung. Regelmäßig über „Jetzt Daten sichern“ eine JSON-Datei extern sichern.
- Keine Cloud, kein Server, keine Datenübertragung durch den Code. Browser-Speicher kann durch Browser-/App-Datenlöschung verloren gehen.
- CSV ist Excel-kompatibel, kein natives XLSX.
- Daten aus älteren Versionen können nur übernommen werden, wenn sie in einem der unterstützten lokalen Speicher-Schlüssel liegen. **Vor dem Update unbedingt die alte Version extern sichern!**
- Quellcode wurde nicht auf echten iPhones getestet. iOS 15 / iPhone 6s: Web-App im Safari-Browser testen.
