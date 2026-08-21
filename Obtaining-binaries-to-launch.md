# Where to get firmware binaries

Launcher installs ESP32 firmware binaries. The most common sources are the Launcher online catalog, M5Burner, GitHub releases, and binaries you compile yourself.

Use firmware built for your exact device or a compatible target. A binary for the wrong chip, flash size, screen, touch controller, keyboard, or pinout may fail to boot or may not work correctly. If you are unsure which target your board is, check [Supported devices](https://github.com/bmorcelli/Launcher/wiki/Supported-devices).

## Launcher catalog

The easiest path is the Launcher catalog:

- Online catalog: https://bmorcelli.github.io/Launcher/catalog.html
- Flasher and project page: https://bmorcelli.github.io/Launcher/

Launcher itself also uses the online firmware API through the `OTA` menu. From the device you can browse firmware, search, filter starred entries, pick versions, install directly, download to SD, or add entries to Favorites.

Firmware downloaded to the SD card is tracked in `downloaded.json` inside your downloads folder. `OTA > Check for Updates` compares that list against LauncherHub and lists the entries with a newer version, so you can update one firmware or pick `[Update All]` to fetch every new file at once.

Some catalog entries are published as several files — `bootloader.bin`, `partitions.bin`, `firmware.bin`, and `data.bin`. Launcher downloads each part and merges them into one file on the SD card before flashing. No extra steps are needed on your side.

## M5Burner

M5Burner is still a useful firmware source for M5Stack devices.

1. Download M5Burner from https://docs.m5stack.com/en/download.
2. Open M5Burner and find the firmware you want.
3. Click `Download`.
4. In the M5Burner folder, open `packages/firmware`.
5. Find the downloaded `.bin` file.
6. Rename it to something readable.
7. Copy it to the SD card or upload it through the WebUI.

Many M5Burner files are merged binaries. Launcher can inspect merged firmware and extract the app and supported data partitions when possible.

## GitHub releases

Many ESP32 projects publish precompiled binaries on their GitHub release page.

1. Open the project repository.
2. Go to `Releases`.
3. Download the `.bin` for your device.
4. Copy it to the SD card, upload it through WebUI, or add the direct URL to Favorites.

If the project publishes several files, prefer the application binary or the merged binary that matches your board. Avoid factory images for a different device.

## Build your own firmware

You can install binaries produced by Arduino IDE, PlatformIO, or ESP-IDF.

### Arduino IDE

1. Open the `.ino` project.
2. Select the correct board and settings.
3. Use `Sketch > Export Compiled Binary`.
4. Open the generated `build` folder.
5. Copy the app binary, usually named like `ProjectName.ino.bin`.

### PlatformIO

1. Select the correct environment.
2. Run `pio run`.
3. Find the app binary under `.pio/build/[environment]/firmware.bin`.
4. Rename it if useful, then copy or upload it to Launcher.

### ESP-IDF

1. Configure the project for the target board.
2. Build the project.
3. Use the generated app `.bin`, or a merged binary if the project intentionally produces one.

## Installing from SD

1. Put the `.bin` file on a FAT32 SD card.
2. Insert the SD card into the device.
3. Open `SD` in Launcher.
4. Select the file.
5. Choose `Install`.

Launcher checks the image and chooses or creates a suitable app partition when possible.

On devices with a keyboard, the same file menu offers `Bind to key`. A bound binary can then be installed from the main menu with a single key press. Bindings are managed in `CFG > Manage shortcuts`.

## Installing from WebUI

1. Open `WUI` in Launcher.
2. Connect to the displayed address from a browser.
3. Log in with the configured WebUI credentials.
4. Upload the firmware file or select an existing SD file.
5. Start the update.

The WebUI is useful when the device has WiFi but you do not want to remove the SD card.

## Installing from OTA or Favorites

Use `OTA` for online firmware. The normal list comes from LauncherHub. Favorites can store LauncherHub firmware IDs or direct links.

A manual favorite can point to a raw `.bin` URL, for example a GitHub release asset. The URL must be directly downloadable by the device.

## What kind of binary should I use?

Use one of these:

- app binary: starts with the ESP image header and is written into an OTA app partition
- merged binary: contains bootloader, partition table, app, and sometimes data sections
- firmware package from LauncherHub: includes metadata so Launcher knows which app and data partitions are needed

Avoid these unless you know the layout:

- random full flash dumps
- binaries for another board
- images that require custom flashing steps not represented in the file
- firmware that depends on an unsupported external filesystem layout

## UIFlow, Tactility, and MicroPython notes

UIFlow2, CircuitPython, Tactility, and MicroHydra-style firmware often need FAT data partitions such as `vfs` or `sys`. Launcher can create and restore FAT partitions when the install layout requires them.

FAT partitions labelled `sys` or `system` are copied whole. Other data partitions, FAT or LittleFS, are copied and resized instead of being reformatted, which is what keeps this class of firmware working after an install. Data partitions are created with the label declared in the firmware's own partition table, so firmware with non-standard labels — xiaozhi-esp32, for example — installs correctly.

UIFlow 1 is a known compatibility problem and is not expected to work reliably with Launcher.

## Keeping your data across reinstalls

When a firmware owns a data partition, Launcher can back it up to the SD card under `/bkp` and remember which firmware it belongs to. Reinstalling that firmware then offers to restore its data.

- Turn on `CFG > Auto Backup` so removing or overwriting an app offers a backup first.
- Back up or restore manually from the app's menu entry (`Backup Data`), from `PMan`, or from the WebUI `Partitions` page.
- Use `Associate to Bin` in `PMan` to link an existing data partition to the firmware that owns it.

An SD card is required for backups.

## Troubleshooting

If a binary does not install:

- confirm it is for the same chip family, for example ESP32, ESP32-S3, ESP32-C3, or ESP32-P4
- confirm it fits the flash size and partition layout
- try installing from OTA or WebUI instead of SD
- check that the SD card is FAT32 and MBR
- rename files with simple characters if the source used special characters
- use the Partition Manager to confirm there is enough app space
- on a device with no keyboard or touchscreen, set up WiFi over the serial port with `wifi add <SSID> <PWD>` — see [Serial interface](https://github.com/bmorcelli/Launcher/wiki/Serial-interface)

If a firmware boots but its files are missing, back up the current data partition, reinstall with SPIFFS/FAT data enabled, or restore the required data partition from a known-good backup.
