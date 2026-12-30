MANDANTENZEIT – IPHONE-PWA (A + C)

Eigenstaendige iPhone-Version, ohne Synchronisierung mit Windows.
Daten werden ausschliesslich lokal im Browser-/App-Speicher des iPhones gehalten (IndexedDB).
Keine Zugangsdaten, kein Server fuer Zeiterfassung und keine Cloud-Datenbank.

FUNKTIONEN
- Mandanten anlegen, eigene kumulierte Chronometer
- Starten, Stoppen, automatischer Wechsel zum anderen Mandanten
- Einzelne Zeiten oder alle Zeiten zuruecksetzen (Bestaetigung, nur wenn keine Uhr laeuft)
- Monatsrapport nach Schweizer Zeitzone inkl. Monats-/Jahreswechsel
- Echter XLSX-Export (Excel), Monatsrapport ueber iOS Teilen-Menue versenden
- Gesamtuebersicht ueber Teilen-Menue / E-Mail
- Letzte Zeiteintraege, JSON-Datensicherung und Wiederherstellung
- Offline-Nutzung nach erstmaligem Laden und erfolgreicher Service-Worker-Installation

INSTALLATION OHNE MAC
1. Den Inhalt dieses ZIP auf einem HTTPS-Webhosting als statische Website bereitstellen.
   Alle Dateien und den icons-Ordner zusammen hochladen, ohne Verzeichnisstruktur zu aendern.
   Beispiele: GitHub Pages (oeffentliches Repository) oder ein privates HTTPS-Webhosting.
   Achtung: Hosting des Codes bedeutet nicht, dass die Zeiterfassungsdaten hochgeladen werden.
2. Auf dem iPhone 13 die HTTPS-Adresse in Safari oeffnen.
3. Teilen -> Zum Home-Bildschirm -> Hinzufuegen.
4. Mandantenzeit ueber das neue Home-Bildschirm-Symbol starten.
5. Fuer Offline-Test einmal bei bestehender Internetverbindung laden, dann Flugmodus testen.

WICHTIG
- Nicht direkt aus dem ZIP oder als file:// oeffnen: PWA-Offline-Installation erfordert HTTPS.
- Es ist noch keine Website veroeffentlicht. Diese ZIP ist das fertige Hosting-Paket.
- Browserdaten loeschen, Website-Daten entfernen oder die App deinstallieren kann alle Daten loeschen.
- Regelmaessig "Backup herunterladen" verwenden und ausserhalb der App aufbewahren.
- Reset loescht auch historische Monatsdaten. Vorher Excel und/oder Backup exportieren.
- Die Mail-Funktion nutzt das iOS-Teilen-Menue; sie sendet nicht automatisch ueber SMTP.
- Kein Import bestehender Windows-Zeiten und keine Synchronisierung (bewusst A + C).
- Visual in this file was generated with Microsoft Copilot.
