# ETF-Scanner GENIUS – Android PWA

## Installation auf Android
1. Lade den Ordner `genius-android-app` auf einen HTTPS-Webhost hoch (z. B. GitHub Pages oder Netlify). Die Dateien müssen im selben Verzeichnis liegen; `index.html` muss unter der Website-Wurzel erreichbar sein.
2. Öffne die HTTPS-Adresse in Google Chrome auf Android.
3. Wähle im Chrome-Menü `App installieren` oder tippe in der App auf `App installieren`, sobald die Schaltfläche erscheint.
4. Die App erscheint anschließend als Symbol auf dem Startbildschirm.

## Funktionen und Grenzen
- PWA-Installierbarkeit, App-Shell-Caching und grundlegende Offline-Öffnung. Externe CDN-Bibliotheken werden nach dem ersten Online-Aufruf nach Möglichkeit zwischengespeichert.
- Twelve-Data-Kursabruf bleibt im Kurschronik-Tab und benötigt einen eigenen API-Key, Internet und einen passenden Tarif/Symbol. Die HTML-App speichert den Key lokal im Browser, nicht verschlüsselt.
- Kursalarme werden beim erfolgreichen Kursdatenabruf geprüft. Browser-Benachrichtigungen erfordern HTTPS und erteilte Android-/Chrome-Berechtigung. Keine zuverlässigen Hintergrund-Push-Alarme, wenn App/Browser geschlossen ist: dafür wäre ein Push-Backend mit sicherer serverseitiger Schlüsselverwaltung erforderlich.
- Trade-Republic-Kaufvorbereitung erzeugt nur eine Checkliste und öffnet die offizielle Website. Es wird keine Order ausgeführt und es werden keine Trade-Republic-Zugangsdaten abgefragt.
- Die rechnerische Stückzahl ist nur Budget geteilt durch Referenz-/Limitkurs; Gebühren, Spread, Bruchstückregeln und Ausführungspreis sind nicht berücksichtigt.

## Datenschutz / Sicherheit
API-Key und App-Daten liegen im lokalen Browser-Speicher des Geräts. Verwende nur einen API-Key mit begrenzten Berechtigungen und lösche ihn vor Geräteweitergabe aus den App-Einstellungen bzw. Browserdaten. Keine Zugangsdaten von Trade Republic in diese App eingeben.
