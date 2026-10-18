# Entwicklung

**Der Quellcode von WetterCube Next ist nicht öffentlich.** Dieses Projekt wird in einem privaten Repository entwickelt; hier gibt es die fertige Firmware, die Anleitung, den Änderungsverlauf und die Möglichkeit, Fehler und Wünsche zu melden.

### Firmware installieren

- **Erstinstallation:** CYD per USB anschließen und den [Web-Installer](https://jppeterson-lab.github.io/WetterCube-Next/) in Chrome oder Edge öffnen. Die Installation löscht den Flash, also auch Einstellungen und WLAN-Daten.
- **Update:** in der Weboberfläche des Next (`http://wettercube-next.local`) unter „Update“ auf „Nach Updates suchen“ und „Jetzt installieren“ klicken, oder per Datei: `firmware.bin` aus den [Releases](https://github.com/JPPeterson-lab/WetterCube-Next/releases) in der Weboberfläche hochladen.

### Fehler melden und Wünsche äußern

Bitte als [Issue](https://github.com/JPPeterson-lab/WetterCube-Next/issues) mit Version, Gerät und möglichst dem Text von `http://wettercube-next.local/log`.

### Technik in Kürze

Die Firmware ist reines ESP-IDF 5.5, die Oberfläche nutzt LVGL 8. Die Daten holt das Next per HTTP von der WetterCube Fusion (`/api/next`). Lizenzen der verwendeten Komponenten: [CREDITS](https://github.com/JPPeterson-lab/WetterCube-Next/blob/main/CREDITS.md).

---

# Development

**The source code of WetterCube Next is not public.** The project is developed in a private repository; here you find the ready-made firmware, the guide, the change history and a place to report bugs and wishes.

### Installing the firmware

- **First installation:** connect the CYD via USB and open the [web installer](https://jppeterson-lab.github.io/WetterCube-Next/) in Chrome or Edge. The installation erases the flash, including settings and Wi-Fi data.
- **Update:** in the web interface of the Next (`http://wettercube-next.local`) click "Nach Updates suchen" (check for updates) and "Jetzt installieren" (install now) under "Update", or from a file: upload `firmware.bin` from the [releases](https://github.com/JPPeterson-lab/WetterCube-Next/releases) in the web interface.

### Reporting bugs and wishes

Please open an [issue](https://github.com/JPPeterson-lab/WetterCube-Next/issues) with version, device and ideally the text of `http://wettercube-next.local/log`.

### Technology in short

The firmware is pure ESP-IDF 5.5, the UI uses LVGL 8. The Next fetches its data over HTTP from the WetterCube Fusion (`/api/next`). Licences of the components used: [CREDITS](https://github.com/JPPeterson-lab/WetterCube-Next/blob/main/CREDITS.md).
