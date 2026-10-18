# Updates

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

- **Über GitHub:** In der Weboberfläche unter „Update“ auf **„Nach Updates suchen“** klicken. Gibt es eine neuere Version, steht dort **„Neue Version verfügbar“**; ein Klick auf **„Jetzt installieren“** lädt die Firmware (etwa eine halbe Minute, auf dem Display läuft ein Balken) und startet neu. Gerät dabei nicht vom Strom trennen.
- **Automatische Suche:** Auf Wunsch (Kästchen „Automatisch alle 6 Stunden nach Updates suchen“) fragt das Next zwei Minuten nach dem Start und danach alle sechs Stunden selbst nach. Vorgabe ist **aus**: Das Gerät fragt dann nie von selbst, und installiert wird immer nur auf Knopfdruck.
- **Per Datei:** `firmware.bin` aus den [Releases](https://github.com/JPPeterson-lab/WetterCube-Next/releases) in der Weboberfläche unter „Firmware-Datei“ hochladen.
- **Rollback:** Eine neue Firmware gilt erst als gültig, wenn sie gesund gestartet ist. Startet sie nicht, läuft nach einem Neustart die vorherige Version.
- **Erster Flash auf einem CYD mit fremder Software:** über den [Web-Installer](https://jppeterson-lab.github.io/WetterCube-Next/), er löscht den Flash vorher.

---

## English

In the web interface click "Nach Updates suchen" (check for updates) under "Update"; if a newer version exists "Neue Version verfügbar" (new version available) appears, and one click on "Jetzt installieren" (install now) downloads the firmware (about half a minute, a bar runs on the display) and restarts. Optionally Next checks by itself two minutes after the start and every six hours (checkbox "Automatisch alle 6 Stunden nach Updates suchen"); the default is **off**, and installing only ever happens on a button press. Do not unplug the device. Alternatively upload `firmware.bin` from the [releases](https://github.com/JPPeterson-lab/WetterCube-Next/releases) under "Firmware-Datei". A new firmware only counts as valid after a healthy start (rollback). The very first flash of a CYD with foreign software goes through the [web installer](https://jppeterson-lab.github.io/WetterCube-Next/), which erases the flash first.
