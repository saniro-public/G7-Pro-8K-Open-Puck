# OpenPuck nRF52840 Test Builds (GameSir G7 Pro 8K BLE)

Prebuilt `.uf2` test firmware images for **nRF52840** boards using the Adafruit UF2 bootloader (UF2 family ID `0xADA52840`, start address `0x26000` — e.g. Feather nRF52840, Pro Micro nRF52840, SuperMini nRF52840, Nice!Nano).

Built from `OpenPuck` (`xbox-ble-input` / PR #371 base) with added BLE HOGP support for the **GameSir G7 Pro 8K** (specifically verified against the **V5.08 / GyroFix** BLE GATT database and HID report descriptor). No proprietary firmware files from `Jakey-Jakey/GyroFix` are included in this repository.

## Files

| File | Size | Blocks | Start | SHA-256 | Purpose |
| --- | ---: | ---: | --- | --- | --- |
| `OpenPuck-G7Pro8K-standard.uf2` | 712,704 B | 1,392 | `0x26000` | `b73669341ec97175bec5a61da6ee405176856a135870454e00e4046612a6d1a2` | Main OpenPuck firmware with Xbox BLE + GameSir G7 Pro 8K BLE support. |
| `OpenPuck-G7Pro8K-factory-reset.uf2` | 713,216 B | 1,393 | `0x26000` | `bba3608dafd8fef710d0f6818fcedc152c002174e01242347efedeebb828a670` | Recovery build (`-DOPK_FACTORY_RESET=1`) that wipes persistent config and bonds once on first boot. Flash `standard` afterward. |
| `BLE-Sniffer-nRF52840.uf2` | 111,104 B | 217 | `0x26000` | `6b74901dab5269970c1bad2f6301577cba1e4047b23391a9f20004cf2702691f` | Passive BLE advertising-channel sniffer (USB CDC only) for debugging pairing adverts. |

All files were built with `arduino-cli 1.6.1`, `adafruit:nrf52 1.7.0`, and `adafruit-nrfutil 0.5.3.post16` via the repository `Makefile` targets (`make uf2`, `make ble-sniffer`) and stamped with `OPK_BUILD_VERSION="0.9.x-g7pro8k-test"`.

## Flashing

1. Put the nRF52840 board into UF2 bootloader mode by **double-tapping `RST`** (a USB mass-storage drive such as `NRF52BOOT` or `NICENANO` will mount).
2. Drag and drop `OpenPuck-G7Pro8K-standard.uf2` onto the drive.
3. The board will reboot automatically into OpenPuck.

> If you need to clear old bonds or config, flash `OpenPuck-G7Pro8K-factory-reset.uf2` once, let it boot for a few seconds so it wipes LittleFS, then double-tap `RST` and flash `OpenPuck-G7Pro8K-standard.uf2`.

## Pairing the GameSir G7 Pro 8K (V5.08 / GyroFix)

1. Put the controller into **Android BLE mode**: hold **`Home + A`** until the indicator **flashes yellow**.
   - **G-Touch BLE mode** (`Home + RB`, cyan) exposes the same GATT database and is also recognized (`GameSir-G7 Pro 8K_G`).
   - **Switch mode** (`Home + Y`, red) and **DS4 mode** use Classic Bluetooth (BR/EDR), which the **nRF52840 radio cannot receive**. Only the BLE modes above work with OpenPuck.
2. On a clean boot with **no BLE pads bonded**, OpenPuck automatically opens a **60-second BLE pairing scan** ~1.5 seconds after startup.
   - You can also start pairing manually via the WebUSB panel or by sending `XB PAIR` over the USB serial console.
3. Once connected, the controller LED turns **solid yellow**. The bond is stored in flash and OpenPuck will automatically reconnect when the controller is powered back on (including if the controller rejects SMP pairing with reason `0x05`, which falls back to unencrypted HOGP and remembers `XBT_BF_NOENC`).

## USB Serial Console Diagnostics

When OpenPuck exposes its USB CDC serial port, you can send the following line-terminated commands (case-sensitive):

| Command | Action |
| --- | --- |
| `XB STATUS` | Print pairing state, bonded slot flags (`XBT_BF_GAMESIR=0x01`, `XBT_BF_NOENC=0x02`), VID/PID, discovered GATT handles/report IDs, and battery %. |
| `XB PAIR` | Start a 60-second BLE pairing scan. |
| `XB CANCEL` | Cancel an active pairing scan. |
| `XB UNPAIR` | Unpair both BLE controller slots and wipe `/xbt_bonds.bin`. |
| `XB DUMP` | Toggle throttled hex dumps of scanned BLE adverts (`# XB ADV ...`) and incoming HID/Consumer reports (`# XB IN ...`, `# XB IN2 ...`). |

## Known Limitations (V5.08 BLE Mode)

- **No BLE rumble**: The GameSir G7 Pro 8K V5.08 BLE GATT database exposes four `0x2A4D` characteristics (IDs `1..4`), all `INPUT` (`type = 1`), and **no `OUTPUT` (`type = 2`)** characteristic. Host rumble messages are drained safely without issuing GATT writes.
- **No 8 kHz polling / gyro / back paddles over BLE**: Android BLE HOGP exposes standard gamepad inputs (sticks, hat/D-pad, ABXY, LB/RB, L3/R3, analog + digital LT/RT, View, Menu, and Home via both Gamepad bit and Consumer Control AC Home `0x0223`).
- **Existing Xbox BLE controllers**: Standard Xbox Wireless Controller BLE support remains enabled and unchanged alongside GameSir support.

## Verification Status

These test images are verified by:
- Host-side UBSan / loopback test suites (all passed):
  - `python3 tools/test-xboxbt.py` (`xbox_hid`, `xbox_smp`, `usb_order`, `xbox_link` — including new GameSir G7 Pro 8K HID decoding, Consumer Home, no-output rumble safety, reconnect with identical `ADV_IND`, and SMP `0x05` unencrypted fallback tests)
  - `python3 tools/test-joycon2.py` (dual-header gate + 10/10 suites)
  - `python3 tools/test-ble-console.py` (5/5 suites)
  - `python3 tools/test-xinput.py --check-fixtures`
- Formatting and trailing-comment lint (`make format && make check`).
- Full ARM compilation (`make uf2`, factory-reset `make uf2`, `make ble-sniffer`) and block-by-block UF2 validation (`0xADA52840`).

**Pending real-hardware testing**: This build has not yet been flashed onto a physical nRF52840 board and paired with a physical GameSir G7 Pro 8K controller. If pairing or button mapping behaves unexpectedly on hardware, capture output from `XB STATUS` and `XB DUMP` over USB serial (or `BLE-Sniffer-nRF52840.uf2`).
