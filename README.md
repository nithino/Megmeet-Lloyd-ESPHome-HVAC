# Megmeet-Lloyd-ESPHome-HVAC

ESPHome component (`megmeet_tuya`) that controls Lloyd air conditioners with Megmeet inverter boards over the
indoor unit's Wi-Fi module header. It replaces the original Wi-Fi module with an ESP32 and gives Home Assistant
a full climate entity plus diagnostic sensors. Changes made with the IR remote show up in Home Assistant too.

Tested on a cooling-only Lloyd inverter split AC with an ESP32-C3 (`esp32-c3-devkitm-1`).

## Wiring

Remove the original Wi-Fi module and connect the ESP32 to its header:

```
   AC Wi-Fi module header                 ESP32-C3
  ┌──────────────────────┐            ┌──────────────┐
  │  TX  ────────────────┼──────────► │ GPIO21 (RX)  │
  │  RX  ◄───────────────┼─────────── │ GPIO20 (TX)  │
  │  GND ────────────────┼─────────── │ GND          │
  │  VCC (power)  ───────┼─────────── │ 5V / 3V3 *   │
  └──────────────────────┘            └──────────────┘

  Optional IR receiver (38 kHz, e.g. TSOP/VS1838) OUT ──► GPIO3
```

| AC header | ESP32-C3 | Notes |
|-----------|----------|-------|
| TX  | GPIO21 (UART RX) | AC → ESP |
| RX  | GPIO20 (UART TX) | ESP → AC. Must really reach the AC's RX input (see below) |
| GND | GND | Common ground is required |
| VCC | 5V or 3V3 | * Measure the header voltage first and feed the matching ESP pin |

- UART: **9600 baud, 8N1, parity NONE.**
- The pin order on the header is different between boards. Check it with a multimeter while the AC is powered
  and the module is removed. RX idles high (about 3.3 V or 5 V) and TX shows activity about once a second.
- If the header's RX is a 5 V input and the ESP does not drive it reliably, add a level shifter (e.g. BSS138).
- If the AC never replies to a heartbeat (`HB`, see below), the ESP TX → AC RX wire is almost always the cause.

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
