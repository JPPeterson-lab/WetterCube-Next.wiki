# Updates

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

- **Über GitHub (Standard):** Das Next prüft zwei Minuten nach dem Start und danach alle sechs Stunden, ob es eine neuere Version gibt. In der Weboberfläche steht dann unter „Update“ **„Neue Version verfügbar“**; ein Klick auf **„Jetzt installieren“** lädt die Firmware (etwa eine Minute, auf dem Display läuft ein Balken) und startet neu. Gerät dabei nicht vom Strom trennen.
- **Per Datei:** `firmware.bin` aus den [Releases](https://github.com/JPPeterson-lab/WetterCube-Next/releases) in der Weboberfläche unter „Firmware-Datei“ hochladen.
- **Rollback:** Eine neue Firmware gilt erst als gültig, wenn sie gesund gestartet ist. Startet sie nicht, läuft nach einem Neustart die vorherige Version.
- **Erster Flash auf einem CYD mit fremder Software:** über den [Web-Installer](https://jppeterson-lab.github.io/WetterCube-Next/), er löscht den Flash vorher.

---

## English

By default Next checks two minutes after the start and then every six hours for a newer version. In the web interface "Neue Version verfügbar" (new version available) appears under "Update"; one click on "Jetzt installieren" (install now) downloads the firmware (about a minute, a bar runs on the display) and restarts. Do not unplug the device. Alternatively upload `firmware.bin` from the [releases](https://github.com/JPPeterson-lab/WetterCube-Next/releases) under "Firmware-Datei". A new firmware only counts as valid after a healthy start (rollback). The very first flash of a CYD with foreign software goes through the [web installer](https://jppeterson-lab.github.io/WetterCube-Next/), which erases the flash first.
