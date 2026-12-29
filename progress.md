# Wingman prototype: progress

ZMK test project on a Seeed XIAO nRF52840 Plus, built up one part at a time.

| Iteration | Parts | Status |
|---|---|---|
| 1 | 2x 74HC595, 4 buttons with diodes | Firmware compiles, hardware not tested yet |
| 2 | OLED, then TPS65 trackpad | Not started |
| Later | Adafruit 1673 color OLED (SPI) | Not started |

## Iteration 1: shift registers and keys

**To change the keys:** edit the `bindings` line in `config/wingman_proto.keymap`.

### Wiring

| From | To |
|---|---|
| D10 | first 595 pin 14 (data) |
| D8 | both 595s pin 11 (shift clock) |
| D3 | both 595s pin 12 (latch) |
| first 595 pin 9 | second 595 pin 14 |
| 3V3 | both 595s pins 16 and 10 |
| GND | both 595s pins 8 and 13 |
| one capacitor per 595 | between pins 16 and 8, close to the chip |

- Power the 595s from **3V3, not 5V**. At 5V their outputs could damage D0.
- Leave D9 free. The SPI bus uses it as an input.
- D0 needs no resistor. The firmware turns on the XIAO's own pull-down.
- TI recommends 100 nF (marked 104) per chip. The 1.5 nF capacitors are worth trying, but replace them first if keys misbehave.

### Keys

Each key: 595 output -> button -> diode -> D0, with the diode's stripe towards D0.

| Key | Chip and output | Pin | Firmware | Types |
|---|---|---|---|---|
| 1 | first, QB | 1 | `&shifter 1` | a |
| 2 | first, QC | 2 | `&shifter 2` | b |
| 3 | second, QB | 1 | `&shifter 9` | c |
| 4 | second, QC | 2 | `&shifter 10` | d |

`&shifter` 0-7 are QA-QH on the first chip, 8-15 are QA-QH on the second.

### Bring-up steps

Unplug USB before every wiring change.

- [ ] **0. Bootloader.** Nothing connected to the XIAO. Plug in USB, double-tap reset, open `INFO_UF2.TXT` on the drive that appears.
  - Pass: it lists SoftDevice S140 version 7.x.
  - Fail: no drive means try another USB cable or a faster double-tap. A different SoftDevice means stop, because this firmware would not start.
  - Result:
- [ ] **1. Flash.** Copy `settings_reset.uf2` to the drive. Double-tap reset again and copy `wingman_proto.uf2`.
  - Pass: the computer finds a keyboard called "Wingman Proto".
  - Fail: repeat step 1, then try `wingman_proto_logging.uf2`.
  - Result:
- [ ] **2. D0 input, no chips.** With a text editor open, briefly connect 3V3 to D0 through one diode, stripe towards D0.
  - Pass: all four letters appear (a, b, c, d, possibly repeated).
  - Fail: check the diode's direction and the D0 wire.
  - Result:
- [ ] **3. First 595.** Wire the first chip with buttons 1 and 2.
  - Pass: button 1 types only `a`, button 2 only `b`.
  - Result:
- [ ] **4. Second 595.** Wire the second chip with buttons 3 and 4.
  - Pass: button 3 types only `c`, button 4 only `d`, and 1 and 2 still work.
  - Fail: check first chip pin 9 to second chip pin 14, then pins 10-13 on the second chip.
  - Result:
- [ ] **5. All keys.** Hold keys in pairs, then tap each key quickly 20 times.
  - Pass: no missed, doubled or wrong letters.
  - Fail: fit 100 nF capacitors and shorten the wires.
  - Result:

If steps 3 or 4 fail:

- **Nothing types:** pin 13 not on GND, pin 10 not on 3V3, or a diode the wrong way round.
- **Wrong letters:** data, clock and latch wires mixed up, or a button on the wrong output.
- **Random letters:** loose GND or capacitors too small.

The firmware checks the keys every 10 ms (`CONFIG_ZMK_KSCAN_MATRIX_POLLING=y` in `config/wingman_proto.conf`). Without it, each key press logged `Failed to set output 0 to 0: -11`, because ZMK cannot write to a 595 from an interrupt ([ZMK issue #2945](https://github.com/zmkfirmware/zmk/issues/2945)). If that message returns, check that the setting is still there. Polling uses more power when idle, so revisit it before running on battery.

### Versions

- ZMK v0.3.0 (Zephyr 3.5), set in both `config/west.yml` and `.github/workflows/build.yml`. ZMK `main` uses Zephyr 4.1, which renames the board.
- Board: `seeeduino_xiao_ble`. ZMK v0.3.0 has no separate board for the Plus, but D0-D10 are the same pins.

### Not verified

- Nothing has been tested on hardware.
- Whether ZMK's v0.3.0 GitHub workflow still runs. The first push will show it.
- The XIAO's current bootloader (step 0 checks it).
- Diode type, and that the chips are marked `74HC595`. The pinout was checked against TI's datasheet.

## Iteration 2 notes: OLED and trackpad

Planned pins: D4 SDA and D5 SCL (shared), D1 trackpad RDY, D2 trackpad NRST.

- **TPS65 pinout** (Azoteq module datasheet v1.06): 1 RDY, 2 NRST, 3 GND, 4 3V3, 5 SCL, 6 SDA. The default address is 0x74 (IQS5xx-B000 datasheet).
- **Driver:** https://github.com/AYM1607/zmk-driver-azoteq-iqs5xx, pin to `27321f0232b50f0af31eb27ff97d539933467ea4`. It has not been compiled with this project yet.
- **RDY needs a pull-down.** Unmerged pull request #3 reports keyboard hang-ups without it. Use `rdy-gpios = <&xiao_d 1 (GPIO_ACTIVE_HIGH | GPIO_PULL_DOWN)>;`, no fork needed.
- **Startup risk.** The driver writes its settings once, without waiting for RDY or retrying. Unmerged pull request #4 reports that this can fail.

Needed before starting:

- [ ] OLED size (0.96", 0.91" or 1.3"). Many 1.3" modules use an SH1106 instead of an SSD1306.
- [ ] OLED pin labels, in order. GND and VCC are swapped on some modules.
- [ ] OLED address: 0x3C (printed as 0x78) or 0x3D (0x7A)
- [ ] How the TPS65 flat cable connects. Some adapters reverse the pin order.
- [ ] Whether the OLED or the trackpad board has I2C pull-up resistors
