# Anbindung an die Fusion

**[Deutsch](#deutsch) · [English](#english)**

---

## Deutsch

- Die Fusion meldet sich als mDNS-Dienst `_wettercube._tcp` (Eintrag `api=/api/next`, `v=1`) und liefert unter `/api/next` die Daten als JSON.
- Das Next findet die Fusion von selbst (oder über die eingetragene Adresse) und fragt alle 30 Sekunden nach. Ist nichts neu, antwortet die Fusion mit `304`.
- Kein MQTT-Broker, kein Home Assistant, keine Cloud.

`GET /api/next?b=wetter,vorhersage&e=<etag>`: `b` wählt die Blöcke (`wetter`, `vorhersage`, `pollen`, `bio`, `luft`, `sensoren`, `lueften`), `e` ist die Prüfsumme der letzten Antwort. Genaueres steht im Wiki der [Fusion](https://github.com/JPPeterson-lab/WetterCube-Fusion/wiki/WetterCube-Next).

Das Next fragt nur die Blöcke ab, die die gewählten Seiten brauchen. Hinweise unten auf dem Display: **„Suche die Fusion...“** (nicht gefunden oder antwortet nicht), **„keine aktuellen Daten“** (letzte Antwort älter als drei Minuten), **„Kein WLAN“**.

---

## English

The Fusion announces itself as the mDNS service `_wettercube._tcp` (entry `api=/api/next`, `v=1`) and delivers the data as JSON under `/api/next`. Next finds it by itself (or through the entered address) and asks every 30 seconds; if nothing is new the Fusion answers `304`. No MQTT broker, no Home Assistant, no cloud. Notes at the bottom of the display: "Suche die Fusion..." (not found or not answering), "keine aktuellen Daten" (last answer older than three minutes), "Kein WLAN" (no Wi-Fi).
