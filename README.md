# M5StickC Plus2 with 433 MHz Modules on Bruce

How to wire a cheap 433 MHz receiver (XY-MK-5V) and transmitter (FS1000A) to an M5StickC Plus2 and use them from the RF menu of the [Bruce](https://github.com/BruceDevices/firmware) firmware. There is no code in this repository, only the guide.

## What it does

- Gives Bruce a 433 MHz receive pin and a transmit pin
- Lets you capture, view and send ASK/OOK codes from the Bruce RF menu

## Hardware

| Part | Qty | Note |
|---|---|---|
| M5StickC Plus2 (ESP32) | 1 | |
| XY-MK-5V receiver | 1 | ASK/OOK |
| FS1000A transmitter | 1 | ASK/OOK |
| 10 kΩ and 20 kΩ resistors | 1 each | Level divider for the receiver output |
| Wire antenna, about 17.3 cm | 2 | One for each module |

M5StickC Plus2

![M5StickC Plus2](https://github.com/user-attachments/assets/d1fcc52d-9726-43db-9bda-8e3f6fd4c575)

XY-MK-5V receiver

![XY-MK-5V receiver](https://github.com/user-attachments/assets/56337e56-3088-44e0-908b-31ee0d595c4e)

FS1000A transmitter

![FS1000A transmitter](https://github.com/user-attachments/assets/afad11bd-2ea5-41a2-bc68-7a08bf63b70c)

## Wiring

| M5StickC Plus2 | Goes to |
|---|---|
| GPIO26 | Receiver DATA, through the divider below |
| GPIO25 | Transmitter DATA |
| 5V | VCC of both modules |
| GND | GND of both modules |

The receiver runs at 5 V and the ESP32 pins take 3.3 V only, so divide its output:

- Receiver DATA, 10 kΩ, GPIO26
- GPIO26, 20 kΩ, GND

If your XY-MK-5V has two DATA pins, either one works.

Solder a wire of about 17.3 cm to the ANT pad of each module. Without antennas it can look as if nothing works.

## Build and upload

Nothing to build. Flash Bruce on the M5StickC Plus2:

- Releases: https://github.com/BruceDevices/firmware/releases
- To go back to the stock firmware: https://docs.m5stack.com/en/guide/restore_factory/m5stickc_plus2

## Usage

1. Open the **RF** menu in Bruce.
2. Set **RF TX Pin** to 25 and **RF RX Pin** to 26.
3. Choose the module profile for simple single-pin ASK/OOK modules.
4. Use the RF functions (capture, view, send, replay, depending on your Bruce build).

Bruce RF menu reference: https://github.com/BruceDevices/firmware/wiki/RF

## Notes

- Powering the FS1000A from 5 V gives it more range than 3.3 V.
- Only fixed codes can be replayed. Rolling-code remotes will not work.

## Responsible use

This is an educational project. Capture, read or replay only signals, cards and devices that are yours or that you have permission to test. Radio rules differ from country to country, and following them is up to you.

## License

MIT. See [LICENSE](LICENSE).

## Contact

Schematrix, independent electronics design studio.

- Email: theindustriesofengineering@gmail.com
- Instagram: https://www.instagram.com/schematrix.io/
- YouTube: https://www.youtube.com/@schematrix
- TikTok: https://www.tiktok.com/@schematrix
- Patreon: https://www.patreon.com/c/schematrix
- Buy Me a Coffee: https://buymeacoffee.com/schematrix

Issues and pull requests are welcome.
