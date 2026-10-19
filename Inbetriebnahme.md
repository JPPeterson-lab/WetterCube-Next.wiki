# Inbetriebnahme

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

1. **Firmware installieren (nur für das ESP32 CYD ESP32-2432S028, andere Boards werden nicht unterstützt):** CYD per USB anschließen, den [Web-Installer](https://jppeterson-lab.github.io/WetterCube-Next/) in **Chrome oder Edge** öffnen und installieren. Die Installation löscht den Flash des CYD (auch eine fremde Software darauf und gespeicherte WLAN-Daten).
2. **WLAN einrichten:** Das Gerät zeigt „Einrichtung“. Mit dem WLAN **WetterCube-Next-Setup** verbinden; das Einrichtungsportal öffnet sich von selbst (sonst `192.168.4.1`). Eigenes WLAN wählen, Passwort eintragen, auf Wunsch die Adresse der Fusion, „Speichern und neu starten“.
3. **Fusion finden:** Das Next sucht die Fusion über mDNS. Steht „Suche die Fusion...“ länger, trage ihre Adresse in der Weboberfläche ein (`http://wettercube-next.local`, Abschnitt Fusion).
4. **Räume wählen:** In der Weboberfläche den Abschnitt „Räume“ öffnen und bis zu vier Sensorwerte ankreuzen.

Voraussetzung: Die Fusion läuft ab **v0.9.9-alpha6** im selben Netz (WLAN/LAN).

---

## English

1. **Install the firmware (only for the ESP32 CYD ESP32-2432S028, other boards are not supported):** connect the CYD via USB, open the [web installer](https://jppeterson-lab.github.io/WetterCube-Next/) in **Chrome or Edge** and install. The installation erases the CYD's flash (also foreign software and saved Wi-Fi data).
2. **Set up Wi-Fi:** connect to the Wi-Fi **WetterCube-Next-Setup**; the portal opens by itself (otherwise `192.168.4.1`). Choose your Wi-Fi, enter the password, optionally the address of the Fusion, "Speichern und neu starten" (save and restart).
3. **Find the Fusion:** Next looks for the Fusion via mDNS. If "Suche die Fusion..." stays on screen, enter its address in the web interface (`http://wettercube-next.local`, section Fusion).
4. **Choose rooms:** open the section "Räume" in the web interface and tick up to four sensor values.

Requires the Fusion from **v0.9.9-alpha6** on the same network.
