# Diagnose und Fehlersuche

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

Das **Protokoll** steht unter `http://wettercube-next.local/log` (neueste Zeile oben). Bitte bei Fehlermeldungen als [Issue](https://github.com/JPPeterson-lab/WetterCube-Next/issues) den Text mitschicken (vorher WLAN-Namen entfernen).

| Problem | Lösung |
|---|---|
| Farben falsch herum (Hintergrund dunkel statt hell) | in der Weboberfläche „Farben invertieren“ umschalten |
| Bild gespiegelt oder auf dem Kopf | „Anzeige um 180° drehen“ umschalten |
| Bild verzerrt, Streifen | Controller umstellen (ST7789 oder ILI9341) |
| „Suche die Fusion...“ bleibt stehen | Fusion läuft nicht oder ist älter als v0.9.9-alpha6; Adresse der Fusion in der Weboberfläche eintragen |
| „keine aktuellen Daten“ | Fusion nicht erreichbar; WLAN und Adresse prüfen |
| Kachel „Räume“ zeigt „keine Sensoren“ | die Fusion liefert keine sichtbaren Sensoren; dort Sensoren einrichten |
| Display ist nachts dunkel | Nachtmodus: „Display aus“ ist eingestellt. Antippen schaltet es für einige Sekunden an; ändern unter „Nachtmodus“ in der Weboberfläche |
| Weboberfläche nicht erreichbar | `http://` und die IP-Adresse aus dem Router nutzen statt `wettercube-next.local` |
| WLAN geändert oder Router getauscht | Das Gerät öffnet nach kurzer Zeit das Einrichtungsnetz „WetterCube-Next-Setup“ |

---

## English

The **log** is at `http://wettercube-next.local/log` (newest line on top). Colours inverted: toggle "Farben invertieren"; picture mirrored or upside down: toggle "Anzeige um 180° drehen"; distorted or stripes: change the controller; "Suche die Fusion..." stays: the Fusion is not running or older than v0.9.9-alpha6, enter its address; "keine aktuellen Daten": the Fusion is not reachable; the tile "Räume" shows "keine Sensoren": the Fusion delivers no visible sensors; web interface unreachable: use the IP address; changed Wi-Fi: the device opens the setup network after a while.
