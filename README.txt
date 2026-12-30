Mandantenzeit 4.0 – GitHub Pages

Alle acht Dateien (index.html, app.js, style.css, sw.js, manifest.webmanifest, icon-180.png, icon-192.png, icon-512.png) ins Hauptverzeichnis des GitHub-Pages-Repositories hochladen.

WICHTIG: Diese Version ist eine neue JavaScript-PWA. Sie übernimmt NICHT automatisch Zeiten aus der bisherigen Flask-SQLite-Datenbank oder aus anderen localStorage-Schlüsseln. Alte Daten vor Umstellung sichern und die bestehende Veröffentlichung zuerst in einem separaten Test-Repository prüfen.

Jeder Browser speichert lokal eigene Daten. Es gibt keine Benutzerkonten, Cloud-Synchronisierung, API zu Abacus oder serverseitige Sicherung. Browserdaten löschen kann Zeitdaten löschen.

Die 365-Tage-Frist gilt für Auswertungen; alte abgeschlossene Sitzungen werden beim Start der App entfernt.
