# esphome-voltomat-cool-a027e

[English](README.md) · **Deutsch**

Lokale ESPHome-Steuerung für das mobile Klimagerät **Voltomat Cool A027E-07C3** (Bauhaus 33073664, 7.000 BTU). Ein ESP32-C3 ersetzt das fehlende WLAN-Modul und spricht über das UART-Protokoll **GAITEK** mit dem Gerät. Ohne Cloud, und Änderungen am Bedienfeld oder per Fernbedienung erscheinen auch in Home Assistant.

Das Gerät wird ohne WLAN verkauft. Die Display-Platine hat aber einen unbestückten WLAN-Anschluss (`CN2`), und die Firmware antwortet dort.

![Bedienfeld des geschlossenen Geräts mit leuchtendem WIFI-Symbol](images/panel-wifi-led.jpg)

## Herstellerunterlagen

- [Bedienungsanleitung (PDF, Bauhaus)](https://media.cdn.bauhaus/m/4366050/BH_DOC_4366050.pdf)
- [Produktseite (Bauhaus Luxemburg)](https://www.bauhaus.lu/mobile-klimageraete/voltomat-mobiles-klimageraet-7000-btu/p/33073664)

## Konfigurationsdateien

- **Deutsch:** [`de/voltomat-cooling-mobile-01.yaml`](de/voltomat-cooling-mobile-01.yaml) · [`secrets.example.yaml`](de/secrets.example.yaml)
- **Englisch:** [`en/voltomat-cooling-mobile-01.yaml`](en/voltomat-cooling-mobile-01.yaml) · [`secrets.example.yaml`](en/secrets.example.yaml)

## ⚠️ Sicherheit

- **Brennbares Kältemittel:** Das Gerät enthält 80 g R290 (Propan). Den Kältekreis nie beschädigen und nur an der ausgebauten Platine löten.
- **Netzspannung:** Vor dem Öffnen den Netzstecker ziehen. Kondensatoren können geladen bleiben.
- **Nie USB anstecken, solange das Gerät am Netz hängt.** Ob die 5 V vom Netz getrennt sind, wurde nicht geprüft. Am Schreibtisch per USB flashen, danach nur noch über WLAN.
- Bei gezogenem Netzstecker versorgt USB über die 5-V-Leitung auch die Display-Platine.
- Der Umbau kann die Garantie kosten. Nachbau auf eigene Gefahr.

## Funktionen

- Ein/Aus, Kühlen, Entfeuchten, Lüften, Solltemperatur, Raumtemperatur
- Lüfterstufe, Sleep und Timer
- Die WIFI-LED am Gerät zeigt den Verbindungsstand
- Umschaltung °C/°F (in Home Assistant anfangs deaktiviert)
- Diagnosewerte des ESP32

## Teile

- ESP32-C3 Super Mini
- Pegelwandler mit 4 Kanälen (BSS138), 5 V ↔ 3,3 V
- 2 × Elko 47 µF / 35 V parallel zwischen 5 V und GND, nah am ESP32 (Polung beachten)
- Optional: je 1 kΩ in Reihe in beiden Datenleitungen, zwischen ESP32 und Pegelwandler. Begrenzt den Strom, falls RX und TX vertauscht sind. Im Originalaufbau nicht verbaut, er läuft auch ohne.

## Anschluss

Der WLAN-Anschluss `CN2` sitzt am Rand der Display-Platine, neben `CN1`:

![Vorderseite der Display-Platine: oben CN1, darunter CN2 mit angelötetem Kabel](images/cn2-front.jpg)

| Display-Platine `CN2` | Pegelwandler | ESP32-C3 |
|---|---|---|
| 4: `+5V` | HV | 5V |
| 3: `GND` | GND | GND |
| 2: `M_RX` / 1: `M_TX` | HV1, HV2 ↔ LV1, LV2 | GPIO20 (TX), GPIO21 (RX) |
| – | LV | 3V3 |

![ESP32-C3 Super Mini mit Pegelwandler, noch ohne Isolierung](images/esp32-level-shifter.jpg)

Vor dem Anschließen `+5V` und `GND` mit dem Durchgangsprüfer gegen `CN1` prüfen. Kommt kein Status an, `rx_pin` und `tx_pin` in der YAML tauschen; umlöten ist nicht nötig.

### Weitere Fotos

Display-Platine mit angeschlossenem ESP32, Gehäuse offen:

![Display-Platine und ESP32 verbunden](images/overview.jpg)

Rückseite der Display-Platine, die vier freien Lötflächen von `CN2` sind oben rechts:

![Rückseite der Display-Platine](images/display-board-back.jpg)

Schaltplan im Gerät. Die WLAN-Platine ist gestrichelt gezeichnet, also optional:

![Schaltplan mit optionaler WIFI PCB](images/wiring-diagram.jpg)

## Installation

1. Sprachordner wählen: [`de/`](de) oder [`en/`](en). Beide funktionieren gleich, nur Kommentare und Entitätsnamen unterscheiden sich. Dort `secrets.example.yaml` als `secrets.yaml` kopieren und ausfüllen.
2. Per USB flashen, ohne Verbindung zum Klimagerät:
   `esphome run voltomat-cooling-mobile-01.yaml`
3. USB abziehen, ESP32 anschließen und isolieren, Gehäuse schließen, dann erst einstecken.

Die Weboberfläche hat anfangs **kein Passwort**. Den Block `auth:` aktivieren oder `web_server:` entfernen, sobald alles läuft.

## Protokoll

9600 Baud, 8N1. Das Gerät sendet etwa alle 3 Sekunden und direkt nach einem Befehl einen Status mit 24 Byte.

`47 41 49 54 45 4B` (`GAITEK`) `BD` … `4B 45 54 49 41 47` (`KETIAG`)

| Statusbyte (ab 0) | Bedeutung |
|---|---|
| 7 | Bit `0x01` Ein, Bit `0x10` Fahrenheit |
| 8 | Bit `0x04` Sleep |
| 9 | obere Hälfte Lüfter (`1` hoch, `3` niedrig), untere Hälfte Modus (`1` Kühlen, `3` Entfeuchten, `6` Lüften) |
| 10 / 11 | Raumtemperatur / Solltemperatur |
| 14 | Timer in Stunden |
| 16 | XOR der Bytes 7, 9, 11, 13, 15 |
| 17 | XOR der Bytes 6, 8, 10, 12, 14 |

Befehle haben 14 Byte: `47 41 49 54 45 4B BD <Befehl> <Wert> 00 00 00 <Befehl> <BD xor Wert>`

| Befehl | Funktion | Werte |
|---|---|---|
| `00` | Ein/Aus | `00` aus, `01` ein |
| `02` | Einheit | `00` °C, `01` °F |
| `05` | Sleep | `00` aus, `01` ein |
| `06` | Modus | `01` Kühlen, `03` Entfeuchten, `06` Lüften |
| `07` | Lüfterstufe | `01` hoch, `03` niedrig |
| `08` | Solltemperatur | 16–31 °C |
| `0A` | Timer | Stunden |
| `FF` | WIFI-LED | `00` schnelles Blinken, `01` an, `02` langsames Blinken |

Die Befehle `02` und `05` sowie die LED-Werte von `FF` wurden an diesem Gerät durch Ausprobieren gefunden.

## Bekannte Einschränkungen

- Swing und mittlere Lüfterstufe erscheinen in Home Assistant, das Gerät hat aber beides nicht.
- Bei Fahrenheit sind die gemeldeten Temperaturen falsch. Das Gerät auf °C lassen.
- Ein Befehl zum Ausschalten der WIFI-LED wurde nicht gefunden.
- Nach einem Stromausfall kehrt das Gerät in den letzten Zustand zurück, auch bei Einstellungen über den ESP32. War es eingeschaltet, läuft es von selbst wieder an.
- Scheitert das WLAN mit `Auth Expired`, `output_power: 8.5dB` beibehalten. Bei diesem ESP32-C3 Super Mini hat das die Verbindung ermöglicht.

## Danksagung

Die Klima-Komponente ist [philippe44/esphome-gaitek](https://github.com/philippe44/esphome-gaitek) und wird direkt aus dessen Repository geladen.

Unabhängiges Projekt, ohne Verbindung zu Bauhaus oder Voltomat.
