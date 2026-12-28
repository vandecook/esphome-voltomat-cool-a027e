# esphome-voltomat-cool-a027e

**English** · [Deutsch](README.de.md)

Local ESPHome control for the **Voltomat Cool A027E-07C3** portable air conditioner (Bauhaus 33073664, 7,000 BTU). An ESP32-C3 takes the place of the missing Wi-Fi module and talks to the unit over its **GAITEK** UART protocol. No cloud, and changes made on the panel or the IR remote show up in Home Assistant.

The unit is sold without Wi-Fi, but the display board has an unpopulated Wi-Fi header (`CN2`) and its firmware answers on it.

![Control panel of the closed unit with the WIFI symbol lit](images/panel-wifi-led.jpg)

## Manufacturer documentation

- [User manual (PDF, Bauhaus)](https://media.cdn.bauhaus/m/4366050/BH_DOC_4366050.pdf)
- [Product page (Bauhaus Luxembourg, in German)](https://www.bauhaus.lu/mobile-klimageraete/voltomat-mobiles-klimageraet-7000-btu/p/33073664)

## Configuration files

- **English:** [`en/voltomat-cooling-mobile-01.yaml`](en/voltomat-cooling-mobile-01.yaml) · [`secrets.example.yaml`](en/secrets.example.yaml)
- **German:** [`de/voltomat-cooling-mobile-01.yaml`](de/voltomat-cooling-mobile-01.yaml) · [`secrets.example.yaml`](de/secrets.example.yaml)

## ⚠️ Safety

- **Flammable refrigerant:** the unit contains 80 g of R290 (propane). Never damage the refrigerant circuit, and solder only with the board removed from the unit.
- **Mains voltage:** unplug the unit before opening it. Capacitors can stay charged.
- **Never connect USB while the unit is plugged in.** Isolation of the 5 V rail from mains has not been verified. Flash over USB on the bench, then use Wi-Fi.
- With the unit unplugged, USB also powers the display board through the 5 V wire.
- The modification may void the warranty. You do this at your own risk.

## Features

- On/off, cool, dry, fan only, target temperature, room temperature
- Fan speed, sleep and timer
- The panel's WIFI LED shows the connection state
- °C/°F switch (disabled by default in Home Assistant)
- ESP32 diagnostics

## Parts

- ESP32-C3 Super Mini
- 4-channel level shifter (BSS138), 5 V ↔ 3.3 V
- 2 × 47 µF / 35 V electrolytic capacitors in parallel across 5 V and GND, close to the ESP32 (mind the polarity)
- Optional: 1 kΩ in series with each data line, between ESP32 and level shifter. Limits the current if RX and TX are swapped. Not fitted in the original build, which works without them.

## Wiring

The Wi-Fi header `CN2` is at the edge of the display board, next to `CN1`:

![Display board, front: CN1 at the top, CN2 with the soldered cable below](images/cn2-front.jpg)

| Display board `CN2` | Level shifter | ESP32-C3 |
|---|---|---|
| 4: `+5V` | HV | 5V |
| 3: `GND` | GND | GND |
| 2: `M_RX` / 1: `M_TX` | HV1, HV2 ↔ LV1, LV2 | GPIO20 (TX), GPIO21 (RX) |
| – | LV | 3V3 |

![ESP32-C3 Super Mini with level shifter, before insulating](images/esp32-level-shifter.jpg)

Check `+5V` and `GND` for continuity against `CN1` before connecting anything. If no status arrives, swap `rx_pin` and `tx_pin` in the YAML; no resoldering is needed.

### More photos

Display board connected to the ESP32, housing open:

![Display board and ESP32 connected](images/overview.jpg)

Back of the display board, the four free `CN2` pads are at the top right:

![Back of the display board](images/display-board-back.jpg)

Wiring diagram inside the unit. The Wi-Fi board is drawn with a dashed line, so it is optional:

![Wiring diagram with optional WIFI PCB](images/wiring-diagram.jpg)

## Installation

1. Pick a language folder: [`en/`](en) or [`de/`](de). They work the same and differ only in comments and entity names. Copy its `secrets.example.yaml` to `secrets.yaml` and fill it in.
2. Flash over USB with the ESP32 disconnected from the unit:
   `esphome run voltomat-cooling-mobile-01.yaml`
3. Disconnect USB, wire up and insulate the ESP32, close the housing, then plug the unit in.

The web interface has **no password** by default. Enable the `auth:` block or remove `web_server:` once everything works.

## Protocol notes

9600 baud, 8N1. The unit sends a 24-byte status frame about every 3 seconds and right after a command.

`47 41 49 54 45 4B` (`GAITEK`) `BD` … `4B 45 54 49 41 47` (`KETIAG`)

| Status byte (from 0) | Meaning |
|---|---|
| 7 | bit `0x01` power, bit `0x10` Fahrenheit |
| 8 | bit `0x04` sleep |
| 9 | high nibble fan (`1` high, `3` low), low nibble mode (`1` cool, `3` dry, `6` fan) |
| 10 / 11 | room / target temperature |
| 14 | timer in hours |
| 16 | XOR of bytes 7, 9, 11, 13, 15 |
| 17 | XOR of bytes 6, 8, 10, 12, 14 |

Commands are 14 bytes: `47 41 49 54 45 4B BD <cmd> <value> 00 00 00 <cmd> <BD xor value>`

| Command | Function | Values |
|---|---|---|
| `00` | Power | `00` off, `01` on |
| `02` | Unit | `00` °C, `01` °F |
| `05` | Sleep | `00` off, `01` on |
| `06` | Mode | `01` cool, `03` dry, `06` fan |
| `07` | Fan speed | `01` high, `03` low |
| `08` | Target temperature | 16–31 °C |
| `0A` | Timer | hours |
| `FF` | WIFI LED | `00` fast blink, `01` on, `02` slow blink |

Commands `02`, `05` and the LED values of `FF` were found by testing on this unit.

## Known limitations

- Swing and medium fan speed appear in Home Assistant, but this unit has neither.
- In Fahrenheit mode the reported temperatures are wrong. Keep the unit on °C.
- No command for switching the WIFI LED off was found.
- After a power cut the unit returns to its last state, including settings made through the ESP32. If it was running, it starts again on its own.
- If Wi-Fi fails with `Auth Expired`, keep `output_power: 8.5dB`. It fixed the connection on this ESP32-C3 Super Mini.

## Credits

The climate component is [philippe44/esphome-gaitek](https://github.com/philippe44/esphome-gaitek), loaded from its own repository.

This is an independent project, not affiliated with Bauhaus or Voltomat.
