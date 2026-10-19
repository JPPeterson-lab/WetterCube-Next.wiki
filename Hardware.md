# Hardware

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

**Hinweis:** WetterCube ist ein Softwareprojekt. Das Board kaufst du selbst, ein Gehäuse gestaltest oder druckst du nach deinem Geschmack; ich versuche, passende Gehäuse anzubieten.

**Nur das beschriebene CYD:** Die Software ist für das ESP32 CYD ESP32-2432S028 gedacht. CYD-Boards unterscheiden sich je nach Anbieter (Display-Controller, Farben, Ausrichtung); andere Boards werden nicht unterstützt und können Probleme machen. Sobald weitere Boards zur Verfügung stehen, sollen langfristig auch boardspezifische Versionen angeboten werden; einen festen Termin gibt es noch nicht.

Das Next braucht **keine Verkabelung** und kein Löten: Ein komplettes Board mit integriertem Display macht den Bau auch für Leute einfach, die sich mit dem Verkabeln von ESP32 und Co. nicht auskennen. Es läuft auf dem **ESP32 CYD** („Cheap Yellow Display“) **ESP32-2432S028**:

| Teil | Daten |
|---|---|
| Prozessor | ESP32 (Dual-Core, 4 MB Flash, kein PSRAM) |
| Display | 2,8" 320×240, Controller **ST7789** (SPI) |
| Touch | resistiv (XPT2046); das Next nutzt nur das Antippen zum Blättern |
| Anschluss | USB (Strom und Flashen) |

Die Pins sind die des CYD-Standards (Display: MOSI 13, MISO 12, SCLK 14, CS 15, DC 2, Hintergrundlicht 21; Touch-Interrupt 36).

**Display-Varianten:** Auf den üblichen CYD sitzt ein ST7789 (Vorgabe: RGB, Farben nicht invertiert). Sieht das Bild bei dir falsch aus, kannst du in der Weboberfläche den Controller, „Drehen“ und „Farben invertieren“ ändern (Neustart nötig).

---

## English

**Note:** WetterCube is a software project. You buy the board yourself and design or print a case to your own taste; I try to offer matching cases.

**Only the described CYD:** The software is meant for the ESP32 CYD ESP32-2432S028. CYD boards differ depending on the vendor (display controller, colours, orientation); other boards are not supported and can cause problems. As soon as more boards are available, board-specific versions are to be offered in the long term; there is no fixed date yet.

Next needs **no wiring** and no soldering: a complete board with an integrated display makes building easy even for people who know nothing about wiring up an ESP32 and the like. It runs on the **ESP32 CYD** ("Cheap Yellow Display") **ESP32-2432S028**: ESP32 (dual core, 4 MB flash, no PSRAM), 2.8" 320×240 display with an **ST7789** controller (SPI), resistive touch (only used to turn pages), USB for power and flashing. Standard CYD pins. If the picture looks wrong, change the controller, "Drehen" (rotate) and "Farben invertieren" (invert colours) in the web interface (restart needed).
