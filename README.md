# Megmeet-Lloyd-ESPHome-HVAC

ESPHome component (`megmeet_tuya`) that controls Lloyd air conditioners with Megmeet inverter boards over the
indoor unit's Wi-Fi module header. It replaces the original Wi-Fi module with an ESP32 and gives Home Assistant
a full climate entity plus diagnostic sensors. Changes made with the IR remote show up in Home Assistant too.

Tested on a cooling-only Lloyd inverter split AC with an ESP32-C3 (`esp32-c3-devkitm-1`) and a
BSS138 3.3 V ↔ 5 V level shifter.

## Wiring

### Where the Wi-Fi port is

The Wi-Fi port is on the control PCB inside the indoor unit's wiring compartment, usually under the indoor unit's
lid. It is a 4-pin header labelled **WIFI**, printed **5V · RX · TX · GND**. Unplug the original Wi-Fi module
from it (if there is one) and connect the ESP32 in its place.

![Indoor unit control PCB with the WIFI header (5V, RX, TX, GND), next to the ALC and DISPLAY connectors](images/IMG_2332.JPG)

### Level shifter (required)

The AC side of the header works at **5 V logic**, but the ESP32's GPIOs are **3.3 V** and are not 5 V tolerant.
Put a **bi-directional logic level shifter (3.3 V ↔ 5 V)**, such as a BSS138 module, between the AC's RX/TX pins
and the ESP32's GPIOs. Wired directly, the ESP's RX can be damaged by the AC's 5 V TX, and the AC may not
reliably detect the ESP's 3.3 V TX.

```
  AC WIFI header          Level shifter (BSS138)            ESP32-C3
 ┌────────────┐        ┌──────────────────────────┐      ┌─────────────┐
 │ TX  ───────┼───────►│ HV1  ──────────────► LV1 │─────►│ GPIO21 (RX) │
 │ RX  ◄──────┼────────│ HV2  ◄────────────── LV2 │◄─────│ GPIO20 (TX) │
 │            │        │                          │      │             │
 │ 5V  ───────┼───┬───►│ HV                    LV │◄─────│ 3V3         │
 │            │   └────┼──────────────────────────┼─────►│ 5V / VIN    │
 │ GND ───────┼───────►│ GND                  GND │◄────►│ GND         │
 └────────────┘        └──────────────────────────┘      └─────────────┘
       (5 V logic)                                          (3.3 V logic)

  Optional IR receiver (38 kHz, e.g. TSOP/VS1838) OUT ──► GPIO3
```

| AC header | Level shifter | ESP32-C3 | Notes |
|-----------|---------------|----------|-------|
| 5V  | HV  | 5V / VIN | Powers the ESP board and the shifter's 5 V side |
| —   | LV  | 3V3 | The shifter's 3.3 V side reference, from the ESP's 3V3 pin |
| TX  | HV1 ↔ LV1 | GPIO21 (UART RX) | AC → ESP |
| RX  | HV2 ↔ LV2 | GPIO20 (UART TX) | ESP → AC |
| GND | GND (both sides) | GND | Common ground is required |

- UART: **9600 baud, 8N1, parity NONE.**
- The header labels above are from one Lloyd/Megmeet board. Check yours against the silkscreen, and with a
  multimeter if in doubt: RX idles at about 5 V and TX shows activity about once a second.
- If the AC never replies to a heartbeat (`HB`, see below), check the ESP TX → shifter → AC RX path first. If
  needed, try swapping TX and RX.

## Protocol

Tuya-style framing:

```
55 AA | VER | CMD | LEN_HI LEN_LO | DATA ... | CHECKSUM (sum of all previous bytes & 0xFF)
```

The AC reports datapoints (`VER 00, CMD 07`) about once a second. With `handshake: true` (the default) the
component sends a heartbeat every 15 s. On boot and after an AC restart it also runs the init sequence: product
query → working mode → network status → DP query. It answers the AC's network-status (0x2B) and local-time
(0x1C) requests.

### Control datapoints

| DP | Meaning | Values |
|----|---------|--------|
| 1   | Power | 0 off, 1 on |
| 2   | Target temperature | 16–31 °C, step 1 |
| 4   | Mode | 0 auto, 1 cool, 3 dry, 4 fan only (2 = heat, rejected on cooling-only units) |
| 5   | Fan | 0 low, 1 medium, 2 high, 3 auto |
| 108 | Quiet flag | With DP5 = 0: 1 = quiet (slowest), 0 = low |
| 103 | Turbo | pulse |
| 104 | Eco | |

### Reported datapoints

| DP | Meaning |
|----|---------|
| 109 | Room (return air) temperature, °C |
| 124 | Indoor coil temperature, °C |
| 135 | Outdoor ambient temperature, °C |
| 137 | Compressor frequency, Hz (0 = stopped) |
| 122 | Mains voltage, V |
| 136 | DC bus voltage, V |
| 133 / 134 | Probably outdoor coil / compressor discharge temperature, °C |
| 112, 131, 138 | Unknown |

Swing is not mapped yet.

## Usage

[`megmeet_tuya.yaml`](megmeet_tuya.yaml) is a complete, working device config. Put your Wi-Fi credentials in
`secrets.yaml` (`wifi_ssid`, `wifi_password`). The essentials are:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/nithino/Megmeet-Lloyd-ESPHome-HVAC
      ref: main
    components: [megmeet_tuya]

uart:
  id: uart_bus
  tx_pin: GPIO20
  rx_pin: GPIO21
  baud_rate: 9600
  parity: NONE

megmeet_tuya:
  id: lloyd
  uart_id: uart_bus

climate:
  - platform: megmeet_tuya
    name: "AC"
    power_datapoint: 1
    target_temperature_datapoint: 2
    current_temperature_datapoint: 109
    mode_datapoint: 4
    modes: { auto: 0, cool: 1, dry: 3, fan_only: 4 }
    fan_mode_datapoint: 5
    fan_modes: { low: 0, medium: 1, high: 2, auto: 3 }
    fan_flag:            # quiet = DP5 0 + DP108 1
      datapoint: 108
      fan_value: 0
      fan_mode: quiet
    visual: { min_temperature: 16, max_temperature: 31, temperature_step: 1 }

binary_sensor:
  - platform: megmeet_tuya
    name: "AC UART Link"
```

### Debug probe

The example config adds a "UART TX Hex" text entity and a "UART TX Send" button. Type hex bytes
(e.g. `55 AA 00 00 00 00 FF`) or one of these words, then press Send:

- `HB`: send a heartbeat
- `QUERY`: ask the AC for all DPs
- `DUMP`: log every DP seen so far
- `INV1` / `INV0`: invert or un-invert the TX signal (diagnostic)

Lambda helpers: `id(lloyd).set_dp_bool(dp, v)`, `set_dp_value(dp, v)`, `set_dp_enum(dp, v)`, `query_dps()`,
`dump_dps()`, `send_command(cmd, {payload})`, `send_raw({bytes})`.

## Legacy

`components/megmeet_uart` and `megmeet.yaml` are an early attempt based on a wrong parity setting (EVEN). They
are obsolete and kept only for history. Use `megmeet_tuya`.
