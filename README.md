# Hausmeisterdienst - vollständige GitHub-Pages-PWA

## Hochladen
Alle sieben Dateien (index.html, app.js, style.css, sw.js, manifest.webmanifest, icon.svg, README.md) direkt in das Hauptverzeichnis des GitHub-Repositories hochladen. Unter Settings > Pages `main` / `(root)` auswählen. Danach in Safari über Teilen > Zum Home-Bildschirm hinzufügen.

## Funktionen
Kunden und beliebig viele Objekte; erstes Objekt sichtbar, weitere aufklappbar; Objektbild/Initialen; Start/Stopp-Timer; manuelle Zeiteinträge und Bearbeiten/Löschen mit Sicherheitsabfrage; Betriebsmittel mit frei erweiterbarer Menge; Tätigkeiten und Sonstiges; Wochen-/Monatsstunden; Tabelle der letzten Einträge; Datums-Schnellfilter Heute, letzter Monat, dieses Jahr, Kalender oder Jahr/Monat/Tag; Auswertungstabelle mit Von/Bis/Gesamt und monatlichen Objektsummen; Kreisdiagramm mit Prozentanteilen; CSV für Excel und Drucken/PDF; JSON-Sicherung und Wiederherstellung; tägliche/wöchentliche lokale Kopien bei geöffneter App.

## Wichtige Hinweise
**Vor einem Update immer eine externe JSON-Sicherung erstellen.** Diese Neufassung verwendet den Speicher-Schlüssel `hausmeisterdienst-complete-v5`. Eine automatische Migration aus unbekannten älteren App-Versionen ist **nicht implementiert**. Bestehende Daten werden dadurch nicht automatisch übernommen. Die bisherige App-Adresse nicht löschen oder Browserdaten entfernen, bevor ein getesteter Import erfolgt ist.

Lokale Kopien liegen im selben Browser und schützen nicht vor Verlust von Websitedaten. Bei geschlossener App ist keine automatische Sicherung zu einer festen Uhrzeit möglich. CSV ist Excel-kompatibel, kein natives XLSX. GitHub hostet nur den Code, nicht die Arbeitsdaten. Das Projekt wurde auf JavaScript-Syntax und ZIP-Integrität geprüft, aber nicht auf einem echten iPhone 6s oder 11 getestet.
