# SCAB Rennen

Web-App des Skiclub am Bachtel für den JO-Sommertest und das Clubrennen. Sie läuft im Browser, auch offline, und kann auf dem Handy wie eine App installiert werden.

Alle Daten bleiben auf dem jeweiligen Gerät. Nichts wird an einen Server geschickt.

## Auf GitHub stellen (einmalig)

1. Auf github.com ein Gratis-Konto erstellen.
2. Oben rechts **+** → **New repository**. Als Name `scab-rennen` eingeben, **Public** wählen und dann **Create repository**.
3. Auf der neuen Seite den Link **uploading an existing file** anklicken.
4. Alle Dateien aus diesem Ordner hineinziehen (index.html, sw.js, manifest.webmanifest und die drei .png). Diese Anleitung (README.md) darf mit.
5. Unten **Commit changes** klicken.
6. Danach **Settings** → links **Pages** → unter «Branch» `main` und `/ (root)` wählen und dann **Save**.
7. Nach 1–2 Minuten ist die App erreichbar unter: `https://DEIN-BENUTZERNAME.github.io/scab-rennen/`

Diese Adresse auf der Club-Homepage verlinken.

## Aktualisieren

**Add file** → **Upload files**, die neuen Dateien hineinziehen (mindestens `index.html` und `sw.js`) und dann **Commit changes** klicken. Beim nächsten Öffnen mit Internet haben alle die neue Version.

## Auf dem Handy installieren

- **iPhone/iPad (Safari):** Adresse öffnen → Teilen-Symbol → **Zum Home-Bildschirm**.
- **Android (Chrome):** Adresse öffnen → Menü ⋮ → **App installieren**.

Danach die App immer über das Symbol starten. Auf dem iPhone hat das Symbol einen eigenen Speicher, getrennt von Safari.

## Rennen mit zwei Stoppern (Clubrennen und Berglauf)

1. **Vorher:** Gerät 1 erfasst die Teilnehmer und das Rennen. Dann Einstellungen → **Sicherung herunterladen** und die Datei an Gerät 2 schicken. Gerät 2: Einstellungen → **Sicherung laden**.
2. **Rennen:** Beide öffnen «Rennen stoppen», drücken beim Start **Start** und tippen die Läufer im Ziel an. Es braucht kein Internet.
3. **Danach:** Gerät 2 tippt unten **Zeiten senden** und schickt die Nachricht per WhatsApp (oder SMS, Mail) an Gerät 1. Gerät 1 drückt lange auf die Nachricht → **Kopieren**, tippt in der App **Zeiten vergleichen** → **Einfügen** → **Vergleichen**.
   - Gleiche Zeiten (±1 s) werden übernommen.
   - Unterschiede stehen rot zuoberst. Dort die richtige Zeit wählen.
   - Fehlt eine Zeit auf einem Gerät, wird die andere genommen.
   - Die unterschiedliche Startzeit der beiden Geräte wird automatisch herausgerechnet.
4. **Übernehmen**, danach Resultate und PDF wie gewohnt. Mit «Wiederherstellen» kommt der alte Stand zurück.
