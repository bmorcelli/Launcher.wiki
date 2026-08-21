# Supported devices

This list is generated from `src/manifest.json` on the Launcher `WebPage` branch, which is the same manifest that drives the device picker in the [Launcher Flasher](https://bmorcelli.github.io/Launcher/). It currently covers **79 builds across 9 vendors**.

The flasher is the authoritative, always-current source. If a device was added after this page was written, it will appear there first.

Some product links are affiliate links, which support the project at no extra cost to you.

## How to read this list

- **Device** is the name shown in the flasher's device picker.
- **Chip** must match your hardware. A build for a different chip family will not boot.
- **Added in** is the Launcher version that introduced the port, when the manifest records it. A blank cell means the manifest does not record one, which is common for recent ports and for merged multi-model environments. A version newer than the latest [release](https://github.com/bmorcelli/Launcher/releases) means the port is merged but has not shipped in a stable build yet.
- Entries marked † are not listed by default in the flasher. Select the **Beta** release channel to reach them, or pick a release that actually shipped that binary.

Some entries cover several models at once, for example `StickC & Plus` or `T-Embed All Models`. Where a merged and a per-model build both exist, either one works.

## Jump to a vendor

- [M5Stack and compatibles](#m5stack-and-compatibles)
- [Headless builds](#headless-builds)
- [CYD (Cheap Yellow Display) and clones](#cyd-cheap-yellow-display-and-clones)
- [LilyGo](#lilygo)
- [Custom and community boards](#custom-and-community-boards)
- [Elecrow](#elecrow)
- [SeeedStudio](#seeedstudio)
- [Waveshare](#waveshare)
- [XTeink](#xteink)

## M5Stack and compatibles

| Device | Chip | Notes | Added in |
|---|---|---|---|
| [Cardputer and Cardputer ADV](https://shop.m5stack.com/products/m5stack-cardputer-kit-w-m5stamps3?ref=Pirata) | ESP32-S3 |  | 2.0.0 |
| [StickCPlus2](https://shop.m5stack.com/products/m5stickc-plus2-esp32-mini-iot-development-kit?ref=Pirata) | ESP32 |  | 2.0.0 |
| [StickC & Plus](https://shop.m5stack.com/products/m5stickc-plus-esp32-pico-mini-iot-development-kit?ref=Pirata) | ESP32 | Common to StickC and StickCPlus |  |
| [StickCPlus](https://shop.m5stack.com/products/m5stickc-plus-esp32-pico-mini-iot-development-kit?ref=Pirata) | ESP32 |  | 2.0.0 |
| [StickC](https://shop.m5stack.com/collections/m5-controllers?ref=Pirata) | ESP32 |  | 2.0.0 |
| [Core2](https://shop.m5stack.com/products/m5stack-core2-esp32-iot-development-kit?ref=Pirata) | ESP32 |  | 2.1.0 |
| [Core16mb](https://shop.m5stack.com/products/esp32-basic-core-lot-development-kit-v2-7?ref=Pirata) | ESP32 |  | 2.1.0 |
| [Core4mb](https://shop.m5stack.com/products/esp32-basic-core-lot-development-kit-v2-7?ref=Pirata) | ESP32 |  | 2.1.0 |
| [CoreS3](https://shop.m5stack.com/products/m5stack-cores3-esp32s3-lotdevelopment-kit?ref=Pirata) | ESP32-S3 |  | 2.2.4 |
| [Tab5](https://shop.m5stack.com/products/m5stack-tab5-iot-development-kit-esp32-p4?ref=Pirata) | ESP32-P4 |  | 2.6.0 |
| [PaperS3](https://shop.m5stack.com/products/m5papers3-esp32s3-development-kit?ref=Pirata) | ESP32-S3 |  | 2.6.3 |
| [Paper](https://shop.m5stack.com/products/m5paper-esp32-development-kit-v1-1-960x540-4-7-eink-display-235-ppi?ref=Pirata) | ESP32 |  | 2.8.1 |
| [StickS3](https://shop.m5stack.com/products/m5sticks3-esp32s3-mini-iot-dev-kit?ref=Pirata) | ESP32-S3 |  | 2.6.6 |
| [Arduino Nesso n1](https://docs.arduino.cc/hardware/nesso-n1) | ESP32-C6 |  | 2.7.0 |
| [DinMeter](https://shop.m5stack.com/products/m5stack-din-meter-w-m5stamps3?ref=Pirata) | ESP32-S3 |  | 2.7.0 |

## Headless builds

Headless builds have no display or button UI. Pick the one that matches your chip and flash size, then manage the device through the WebUI or the serial console.

| Device | Chip | Notes | Added in |
|---|---|---|---|
| ESP32-S3-4mb | ESP32-S3 |  | 2.3.0 |
| ESP32-S3-8mb | ESP32-S3 |  | 2.3.0 |
| ESP32-S3-16mb | ESP32-S3 |  | 2.3.0 |
| ESP32-4mb | ESP32 |  | 2.3.0 |
| ESP32-8mb | ESP32 |  | 2.3.0 |

## CYD (Cheap Yellow Display) and clones

CYD boards look alike but differ in panel size, touch controller (Resistive or Capacitive), and chip. Check the code printed on your board before flashing.

| Device | Chip | Notes | Added in |
|---|---|---|---|
| CYD-2432S028R | ESP32 | (OTA) | 2.2.2 |
| CYD-2432S028R Inverted Colors | ESP32 | (OTA) | 2.2.2 |
| CYD-2432W328C Inverted Colors and 2.4in | ESP32 | (Capacitive)(OTA) | 2.4.0 |
| CYD-2432W328C | ESP32 | (Capacitive)(OTA) | 2.4.0 |
| CYD-2432W328R | ESP32 | (Resistive)(OTA) | 2.4.5 |
| CYD-2432S024R | ESP32 | (Resistive)(OTA) | 2.4.5 |
| CYD-2432S022C | ESP32 | (Capacitive) | 2.4.5 |
| CYD-2432S032C | ESP32 | (3.2in, Capacitive) | 2.4.5 |
| CYD-2432S032R | ESP32 | (3.2in, Resistive) | 2.4.5 |
| CYD-3248S035R | ESP32 | (3.5in, Resistive) | 2.4.6 |
| CYD-3248S035C | ESP32 | (3.5in, Capacitive) | 2.4.6 |
| CYD-8048S043C | ESP32-S3 | (ESP32S3, 4.3in, 800x480, Capacitive) | 2.4.8 |
| CYD-8048W550C | ESP32-S3 | (ESP32S3, 5.5in, 800x480, Capacitive) | 2.4.8 |
| CYD-3248W535C | ESP32-S3 | (ESP32S3, 3.5in, 320x480, Capacitive) |  |
| CYD-4827S043R | ESP32-S3 | (ESP32S3, 4.3in, 480x272, Resistive) | 2.7.0 |
| NM-CYD-C5 | ESP32-C5 | (ESP32-C5, 2.8in, 320x240, Resistive) |  |
| [ES3C28P](https://www.lcdwiki.com/2.8inch_ESP32-S3_Display) | ESP32-S3 | aka. Cheap Black Display |  |

## LilyGo

| Device | Chip | Notes | Added in |
|---|---|---|---|
| [T-Dongle S3 (tft)](https://www.lilygo.cc/products/t-dongle-s3?bg_ref=sDI8Bh4HmO) | ESP32-S3 | (single press, double press and long press logic) | 2.4.7 |
| [T-Dongle C5 (tft)](https://www.lilygo.cc/products/t-dongle-c5?bg_ref=sDI8Bh4HmO) | ESP32-C5 | (single press, double press and long press logic) |  |
| [T-Display-S3](https://www.lilygo.cc/products/t-display-s3?bg_ref=sDI8Bh4HmO) | ESP32-S3 | Touch and no touch (single press and longpress logic on both buttons ) | 2.2.1 |
| [T-Display_S3_PRO](https://www.lilygo.cc/products/t-display-s3-pro?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.4.1 |
| [T-Display-C5](https://www.lilygo.cc/products/t-display-c5?bg_ref=sDI8Bh4HmO) | ESP32-C5 | (single press and longpress logic on both buttons) |  |
| [T-Display P4](https://www.lilygo.cc/products/t-display-p4?bg_ref=sDI8Bh4HmO) | ESP32-P4 | (TFT and AMOLED) |  |
| [T-Embed All Models](https://www.lilygo.cc/products/t-embed-cc1101-plus?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  |  |
| [T-Embed](https://www.lilygo.cc/products/t-embed?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.3.0 |
| [T-Embed CC1101](https://www.lilygo.cc/products/t-embed-cc1101-plus?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.3.0 |
| [T-LoRa-Pager](https://www.lilygo.cc/products/t-lora-pager-meshtastic?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.5.0 |
| [T-Deck Plus](https://www.lilygo.cc/products/t-deck-plus-ca?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.6.1 |
| [T-Deck](https://www.lilygo.cc/products/t-deck?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.3.0 |
| [T-Deck Pro](https://www.lilygo.cc/products/t-deck-pro-meshtastic?bg_ref=sDI8Bh4HmO) | ESP32-S3 | e-Paper display | 2.4.8 |
| [T5_E-Paper_S3_Pro](https://www.lilygo.cc/products/t5-e-paper-s3-pro?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.4.3 |
| [T-HMI](https://www.lilygo.cc/products/t-hmi?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.6.0 |
| [T-Display-S3 AMOLED 1.9in](https://www.lilygo.cc/products/t-display-s3-amoled?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.6.9 |
| [T-Display-S3 AMOLED Plus](https://www.lilygo.cc/products/t-display-s3-amoled-plus?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  |  |
| [T-Watch S3](https://www.lilygo.cc/products/t-watch-s3?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.6.8 |
| [T-Watch ULTRA](https://www.lilygo.cc/products/t-watch-ultra?bg_ref=sDI8Bh4HmO) | ESP32-S3 |  | 2.6.8 |

## Custom and community boards

Boards from smaller vendors and community projects.

| Device | Chip | Notes | Added in |
|---|---|---|---|
| Smoochie Board | ESP32-S3 |  | 2.5.0 |
| [Reaper Board](https://www.elecrow.com/bruce-pcb-rf-reaper.html) | ESP32-S3 | Bruce Firmware board | 2.7.0 |
| [Marauder V4-OG and V6](https://github.com/justcallmekoko/ESP32Marauder/wiki/esp32-marauder-kit) | ESP32 |  | 2.4.8 |
| [Marauder V6.x](https://justcallmekokollc.com/products/esp32-marauder-v6) | ESP32 |  | 2.4.8 |
| [Marauder V7](https://justcallmekokollc.com/products/esp32-marauder-v7-pre-order) | ESP32 |  | 2.4.8 |
| [Marauder V8](https://justcallmekokollc.com/products/marauder-v8) | ESP32-C5 |  |  |
| [Marauder Mini](https://justcallmekokollc.com/products/marauder-mini) | ESP32 |  | 2.4.8 |
| [Awok Dual Mini v2](https://awokdynamics.com/products/dual-mini-v2) | ESP32 |  | 2.4.8 |
| [Awok Dual Touch v2](https://awokdynamics.com/products/dual-touch-v2) | ESP32 |  | 2.4.8 |
| [RabbitLabs The Phantom](https://rabbit-labs.com/product/the-phantom-by-rabbit-labs/?v=dc634e207282) | ESP32 |  | 2.4.8 |
| [WaveSentry](https://opensourcesdrlab.com/products/aifw-wavesentry-esp32?VariantsId=10330) | ESP32 |  | 2.6.5 |
| [Pancake](https://github.com/C5Lab/pancake) | ESP32-C5 |  |  |
| Xueersi XiaoMiao | ESP32 |  |  |

## Elecrow

| Device | Chip | Notes | Added in |
|---|---|---|---|
| [Elecrow ESP32 2.4in](https://www.elecrow.com/wiki/esp32-display-242727-intelligent-touch-screen-wi-fi26ble-240320-hmi-display.html) † | ESP32 |  |  |
| [Elecrow ESP32 2.8in](https://www.elecrow.com/wiki/esp32-display-282727-intelligent-touch-screen-wi-fi26ble-240320-hmi-display.html) † | ESP32 |  |  |
| [Elecrow ESP32 3.5in](https://www.elecrow.com/wiki/esp32-display-352727-intelligent-touch-screen-wi-fi26ble-320480-hmi-display.html) † | ESP32 |  |  |
| [Elecrow ESP32 3.5in v2.2](https://www.elecrow.com/wiki/esp32-display-352727-intelligent-touch-screen-wi-fi26ble-320480-hmi-display.html) † | ESP32 |  |  |
| [Crowpanel Advance S3 5in](https://www.elecrow.com/crowpanel-advanced-5inch-esp32-p4-hmi-ai-display-800x480-ips-touch-screen-with-wifi-6.html) | ESP32-S3 |  |  |
| [Crowpanel Advance P4 7in](https://www.elecrow.com/crowpanel-advanced-7inch-esp32-p4-hmi-ai-display-1024x600-ips-touch-screen-with-wifi-6-compatible-with-arduino-lvgl-micropython.html) | ESP32-P4 |  |  |

## SeeedStudio

| Device | Chip | Notes | Added in |
|---|---|---|---|
| [reTerminal Sticky](https://www.seeedstudio.com/reTerminal-Sticky-p-6861.html) | ESP32-S3 |  |  |

## Waveshare

| Device | Chip | Notes | Added in |
|---|---|---|---|
| [Waveshare ESP32-S3 LCD 1.47in](https://www.waveshare.com/wiki/ESP32-S3-LCD-1.47) | ESP32-S3 |  |  |

## XTeink

| Device | Chip | Notes | Added in |
|---|---|---|---|
| [xteink x3 (and x4)](https://www.xteink.com/products/xteink-x3) † | ESP32-C3 |  |  |
| [xteink x4 Pro](https://www.xteink.com/products/xteink-x4-pro-pocket-ereader) † | ESP32-S3 |  |  |

## Choosing the right build

1. Find your device in the list above and note its chip family.
2. Open the [Launcher Flasher](https://bmorcelli.github.io/Launcher/), pick the vendor and the device, then flash from the browser.
3. If you would rather flash by hand, download `Launcher-{YourDevice}.bin` from the [releases page](https://github.com/bmorcelli/Launcher/releases) and use [ESPHome Web Tools](https://web.esphome.io/) or `esptool.py`.

For CYD boards, match the panel size and the touch controller as well as the chip — a `2432S028R` build will not drive a `2432S028C` panel correctly.

## My device is not listed

Launcher ports need only two files plus a CI entry, so new boards are not hard to add:

- `boards/[board]/platformio.ini` — the build environment
- `boards/[board]/interface.cpp` — board-specific setup

DIY boards should also carry a `boards/[board]/connections.md` documenting the pinout. Per-board PlatformIO JSON files are no longer needed: there is one JSON per chip family under `boards/_jsonfiles/`.

See `boards/README.md` in the repository, ask on the [Discord](https://discord.gg/BE9by2a2FF), or open an issue with your board's schematic and pinout.

## Related pages

- [Launcher features and menus](https://github.com/bmorcelli/Launcher/wiki/Functionalities-explained)
- [How Launcher works](https://github.com/bmorcelli/Launcher/wiki/Explaining-the-project)
- [Where to get firmware binaries](https://github.com/bmorcelli/Launcher/wiki/Obtaining-binaries-to-launch)
- [Serial interface](https://github.com/bmorcelli/Launcher/wiki/Serial-interface)
