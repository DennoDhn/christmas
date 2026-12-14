# Christmas – Weihnachtszauber v0.4.0

Eine ruhige Weihnachtsreise für Kleinkinder. Keine Spiele, Werbung, Emojis oder Browser-Sprachsynthese.

## Start
GitHub Pages: Settings → Pages → main / (root). Website: https://dennodhn.github.io/christmas/

## Medien
Das separat bereitgestellte christmas-medien.json enthält die sechs Bilderbuch-Animationsphasen und eine eigens arrangierte Spieluhr-Musik als MP3. Einmal in Für Eltern → Medienpaket auswählen; Speicherung in IndexedDB. Alternativ die Datei im Repository neben index.html hochladen, damit neue Geräte sie automatisch laden. Ohne das Paket erscheint nur eine einfache Ersatzlandschaft.

## Stimme
Keine Systemstimme mehr. In Für Eltern für den jeweiligen Tag eine MP3/M4A/WAV mit einer echten Aufnahme oder einer hochwertigen vorproduzierten Stimme (z. B. ElevenLabs) importieren. Der Textvorschlag erscheint direkt im Elternbereich. Aufnahmen bleiben lokal; ohne Aufnahme wird der Sprachknopf ausgeblendet. Keine API-Schlüssel im Browser oder öffentlichen Repository hinterlegen. Musik wird beim Sprechen abgesenkt.

## Prüfung
JavaScript-Syntax und sechs Datumsfälle einschließlich Heiligabend geprüft. Browser-/iPad- und Live-Test ausstehend. Die tatsächliche Sprachaufnahme ist noch nicht produziert; das Medienpaket liegt separat vor und muss einmal importiert oder hochgeladen werden.

## Sprachpaket 0.4.0
Deutschsprachige HeyGen-Stimme „Albrecht – Calm & Trustworthy“, 0,87-faches Sprechtempo. Die MP3-Dateien in voice/ sind für zehn bis null verbleibende Nächte und Bescherung eingebunden. Keine Browser-Sprachsynthese oder externen Sprachaufrufe zur Laufzeit. Eigene lokale Aufnahmen haben Vorrang. Die automatisch erzeugte Stimme ist keine Aufnahme eines menschlichen Sprechers; die Abschnitte wurden anhand von Sprechpausen geschnitten und noch nicht subjektiv abgehört. Für 1.–13. Dezember gibt es derzeit keine Standardansage.
