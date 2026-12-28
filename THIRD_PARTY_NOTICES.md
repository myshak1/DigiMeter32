# Third-party notices

DigiMeter32 by SP2KMO is licensed as described in the [README](README.md#license).
The firmware is built with, and its binary image contains, the third-party
components listed below. They keep their own licenses. Their source code is not
stored in this repository — ESP-IDF is installed separately and LVGL is
downloaded by the ESP-IDF Component Manager at build time.

All of these licenses are compatible with distributing the combined firmware
under GPL-3.0-or-later.

## ESP-IDF — Apache License 2.0

Espressif IoT Development Framework, Copyright Espressif Systems (Shanghai) Co., Ltd.
<https://github.com/espressif/esp-idf>

Licensed under the Apache License, Version 2.0 — full text:
[`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt).
ESP-IDF bundles further components under their own permissive licenses
(e.g. FreeRTOS — MIT, newlib — BSD-style); see the license files in ESP-IDF.
The firmware does not use the Wi-Fi or Bluetooth stacks.

## LVGL — MIT License

LVGL graphics library, Copyright (c) LVGL Kft. <https://github.com/lvgl/lvgl>

Full text: [`LICENSES/LVGL-MIT.txt`](LICENSES/LVGL-MIT.txt).

## Fonts — SIL Open Font License 1.1

The display fonts in `firmware/main/fonts/` are bitmap conversions (Modified
Versions) of:

- **DSEG7 Classic Bold** — Copyright (c) 2017, keshikan (http://www.keshikan.net),
  with Reserved Font Name "DSEG". <https://github.com/keshikan/DSEG>
- **Barlow Semi Condensed** (Medium, SemiBold) — Copyright 2017 The Barlow
  Project Authors. <https://github.com/jpt/barlow>

They remain under the SIL Open Font License 1.1 and are not named after the
original fonts. Copyright notices and the full license:
[`firmware/main/fonts/OFL.txt`](firmware/main/fonts/OFL.txt).
