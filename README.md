# Zeiten – Zeiterfassung fürs iPhone

Kleine Web-App (PWA) zum Erfassen der Arbeitszeiten, mit Export als Text für WhatsApp.
Alle Daten bleiben lokal auf dem iPhone, es gibt keinen Server und kein Konto.

## Dateien

```
index.html             die ganze App
manifest.webmanifest   Name, Farben und Icons für den Home-Bildschirm
sw.js                  Offline-Speicher (App funktioniert auch ohne Internet)
icons/                 App-Icons mit dem Hafele-Logo
```

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, z. B. `zeiten` (öffentlich).
2. **Add file → Upload files** und alle Dateien samt dem Ordner `icons` hochladen, dann **Commit changes**.
3. Im Repository **Settings → Pages** öffnen.
   Unter *Build and deployment* bei **Source** „Deploy from a branch“ wählen, Branch `main` und Ordner `/ (root)`, dann **Save**.
4. Nach ein bis zwei Minuten ist die App erreichbar unter
   `https://DEIN-GITHUB-NAME.github.io/zeiten/`

Oder per Terminal:

```bash
git init
git add .
git commit -m "Zeiten-App"
git branch -M main
git remote add origin https://github.com/DEIN-GITHUB-NAME/zeiten.git
git push -u origin main
```

## Auf dem iPhone installieren

1. Den Link in **Safari** öffnen (nicht in Chrome oder in WhatsApp).
2. Unten auf **Teilen** (Quadrat mit Pfeil) tippen → **Zum Home-Bildschirm**.
3. Name „Zeiten“ bestätigen → **Hinzufügen**.

Danach startet die App vom Home-Bildschirm wie eine normale App, mit dem Hafele-Logo als Icon und ohne Safari-Leiste.

**Wichtig zu den Daten:** Die Einträge sind nur in dieser Home-Bildschirm-App gespeichert.
Wird die App vom Home-Bildschirm gelöscht, sind auch die Einträge weg. In Safari selbst sieht man andere (leere) Daten.

## Schnellstart vom Sperrbildschirm (iOS 18)

Ein echtes Widget geht mit einer Web-App nicht, aber ein Knopf auf dem Sperrbildschirm:

1. App **Kurzbefehle** → **+** → Aktion **„URL öffnen“** mit dem App-Link → Name „Zeiten“.
2. Sperrbildschirm lange drücken → **Anpassen** → **Sperrbildschirm**.
3. Unten links oder rechts den Knopf (Taschenlampe/Kamera) entfernen, **+** → **Kurzbefehl** → „Zeiten“ auswählen.

## Updates

Nach einer Änderung an `index.html` in `sw.js` die Zeile `const CACHE = 'zeiten-v1';` hochzählen (v2, v3 …),
dann hochladen. Die App holt sich die neue Version beim nächsten Öffnen mit Internet.

## Hinweise

- **Screenshots:** Die Uhrzeit wird zuerst aus den Bilddaten gelesen. Fehlen die, liest die App die Uhrzeit oben links in der Statusleiste per Texterkennung. Beim ersten Mal lädt sie dafür einmalig ein paar MB nach. Datum und Uhrzeit bitte immer kurz prüfen, sie bleiben vor dem Übernehmen editierbar.
- **Haptik:** Das Klicken beim Drehen der Räder und beim Antippen der Katze funktioniert ab iOS 18.
- **Katze:** Wurmi alias Wuamii, Wurmbert oder Oktavius Rex läuft unten herum, schläft, frisst, kratzt am Rand und knurrt ab und zu. Antippen hilft.
