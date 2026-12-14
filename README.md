# Christmas – Weihnachtszauber

Kinderfreundliche, animierte Weihnachtsreise als statische PWA. Keine Spiele, Werbung, Emojis oder externen Bibliotheken.

## Veröffentlichen
GitHub → Settings → Pages → Deploy from a branch → main / (root) → Save.
Nach erfolgreicher Bereitstellung: https://dennodhn.github.io/christmas/

Alternativ lokal über einen HTTP-Server, z. B. python -m http.server 8000.

## Bedienung
- Der Countdown berechnet die verbleibenden Nächte anhand des lokalen Kalenderdatums. Am 24. Dezember zeigt die App zunächst den Weihnachtstag, ab der eingestellten Uhrzeit die Ankunft.
- Vorlesen nutzt die deutsche Systemstimme, wenn verfügbar. Gute Nacht wechselt in die Nachtansicht.
- Für Eltern: Vorname, Bescherungszeit, reduzierte Bewegung und temporäre Vorschau (0–23 Nächte). Persönliche Einstellungen bleiben lokal auf dem Gerät. Keine Adresse oder echten Positionsdaten.
- Auf iOS: in Safari öffnen, Teilen → Zum Home-Bildschirm hinzufügen. Nach dem ersten erfolgreichen Online-Aufruf kann der Service Worker die Seite offline bereitstellen. Die Systemstimme kann abhängig vom Gerät Internet benötigen.

## Gestaltung
Eigene mehrschichtige SVG-Vektorgrafiken, CSS-Animationen und Canvas-Schneefall. Die Schlittenposition basiert ausschließlich auf dem Kalenderdatum, nicht auf einer laufenden Animation. Die Reise ist ein illustriertes Märchen, kein Live-Tracking.

## Stand
Version 0.2.0: vereinfachtes Bilderbuch für Kleinkinder. Genau ein Schlafmond pro verbleibender Nacht, schlafender Teddybär, größere Schaltflächen, Antippen der Szene zum Vorlesen, sanftere Animationen, animierter Tageswechsel bei erneutem Besuch am Folgetag und leuchtender Weg. Datumstests für 14./15./23./24./25. Dezember, Januar und Vorschau erfolgreich; JavaScript-Syntax geprüft. Noch kein gerätespezifischer Safari-Test, keine gerenderten 3D-Assets, keine aufgezeichnete Weihnachtsmannstimme.
