---
title: "ARPS++ Quick Start"
date: 2026-12-23
slug: aprs-plus-plus-quick-start
description: "Set up APRS++ on Android with a Baofeng UV-5R Mini, install RNS TNC and TNC BLE, and send a test packet on Pune's 144.630 MHz APRS channel."
draft: false
tags:
- APRS
- Amateur Radio
- Baofeng
- Bluetooth
---

The Baofeng UV-5R Mini can send and receive APRS packets with Open-UV5R-Mini firmware and the APRS++ Android app. Use a ready-made or homemade K1 USB programming cable to flash the firmware and install the radio apps. For everyday use, the radio's packet modem (TNC) can connect to your phone over Bluetooth. [Open-UV5R-Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/) · [APRS++ for Android](https://play.google.com/store/apps/details?id=com.bunzee.aprsplusplus)

## Build your own K1 programming cable

A homemade K1 cable works in place of the Baofeng-branded cable. Use a **WCH CH340G USB-to-TTL UART adapter** with a **2.54 mm male header** for female Dupont leads. Robu lists two low-cost CH340G modules. For the radio end, use a Kenwood-style K1 plug with **3.5 mm and 2.5 mm TRS** connectors. [Robu CH340G adapter](https://robu.in/product/usb-rs232-pl2303-ttl-converter-adapter-aurdino-nano-raspberry-pi/) · [Robu CH340G auto converter](https://robu.in/product/ch340g-usb-to-rs232-ttl-auto-converter-adapter-module-for-arduino/) · [DIY cable guide on Instructables](https://www.instructables.com/Baofeng-UV-5R-Data-Cable/)

| Adapter pin | K1 plug contact |
| --- | --- |
| **TXD** (output to radio) | **3.5 mm sleeve** |
| **RXD** (input from radio) | **2.5 mm ring** |
| **GND** | **2.5 mm sleeve** |

Use a multimeter to identify the contacts and check for shorts before plugging into the radio. Set the adapter to **3.3 V**. With the adapter powered by USB and the radio disconnected, measure between idle **TXD** and **GND**. Some boards switch only the supply pin. If TXD still reads around **5 V**, use an adapter that provides **3.3 V UART logic**. Connect only **TXD**, **RXD**, and **GND** to the radio and power it from its battery. Select the adapter's serial port in the web flasher or Apps page. [K1 contact assignments](https://miklor.com/COM/UV_Technical.php) · [UV-5R Mini programming cable](https://www.miklor.com/COM/Review_UV5R_Mini.php)

For this build, skip older FTDI-based adapters and use the CH340G. FTDI drew criticism from the maker community in 2014 when a Windows driver update left some FT232-compatible adapters unusable. [Ars Technica's coverage](https://arstechnica.com/information-technology/2014/10/windows-update-drivers-bricking-usb-serial-chips-beloved-of-hardware-hackers/)

## 1. Flash Open-UV5R-Mini

Skip this section if the radio already runs a build that supports app installs. If it runs 1.0.22 or older, the flasher says to do one full cable update first. [Open-UV5R-Mini web flasher](https://megathelegend.github.io/Open-UV5R-Mini/flash.html)

1. On stock firmware, check **MENU → Radio Info** for the hardware and firmware versions. Power on while holding **8** to see **NRF** or **NRFB**. Match all three values in the flasher, including **V0.04** or **V0.05** on NRFB. Upstream targets hardware **V1.7** and treats **V1.0** as experimental. [Supported variants](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/#which-radio)
2. Make a full flash backup before proceeding. It contains the radio's calibration. If the radio stops booting, recovery may require opening the case and using ROM mode. [Backup instructions](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/blob/main/docs/DUMP.md) · [Recovery notes](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/blob/main/docs/TESTING.md)
3. In desktop Chrome or Edge, open the flasher, select the matching variant and choose **Build firmware**. Connect the K1 cable. With the radio off, hold **PTT-A** and **`=`** while powering on. Some models require **PTT-B** and **`=`**. If **UPDATE...** doesn't appear, power off and try that combination. Release the keys when **UPDATE...** appears, then click **Flash** and select the cable's serial port. [Web flasher](https://megathelegend.github.io/Open-UV5R-Mini/flash.html)

## 2. Install RNS TNC and TNC BLE

1. Boot the radio normally and leave it on the main screen. Connect the K1 programming cable to the computer. In Chrome or Edge, open the **Apps** page and choose **Use cable**. [Open-UV5R-Mini Apps page](https://megathelegend.github.io/Open-UV5R-Mini/remote.html#apps)
2. Search for **RNS TNC** (`rns_tnc`) and **TNC BLE** (`tnc_ble`). If the cards are missing, add the UV-5R-Mini-Apps repository under **Apps from other people**. Click **Install** on each card and press **MENU** on the radio when prompted. Open the installed app from the radio's menu. [UV-5R-Mini-Apps repository](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps) · [RNS TNC instructions](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/rns_tnc) · [TNC BLE instructions](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/tnc_ble)

## 3. Set up the Pune APRS channel

| Radio setting | Value |
| --- | --- |
| VFO frequency for Pune (PNQ) | **144.630 MHz** |
| Bandwidth | **Narrow** |
| Squelch | **0** (fully open) |
| Repeater shift | **Off** (simplex) |
| RX and TX CTCSS/DCS | **Off** |
| VOX | **Off** |

Tune the active VFO before opening the TNC app. On the TNC screen, check for **RX 1200/2200** (Bell 202). Press **`*`** to switch if it shows **1200/2400**. [RNS TNC controls](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/rns_tnc) · [TNC BLE controls](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/tnc_ble)

## 4. Connect to APRS++

- **RNS TNC over Bluetooth.** On the radio, turn on Bluetooth under **MENU → BLUETOOTH** and pair the phone using the six-digit code on the radio. Open **RNS TNC** and press **4** to select BLE. In APRS++, open **Connection Preferences → BLE KISS TNC** and select the radio. If it's missing from the scan, check **Paired devices**.
- **RNS TNC over USB.** Press **4** to select **CABLE**. Connect the K1 programming cable to the phone using USB OTG, allow USB access, and choose **UV-5R Mini RNS TNC (USB)** in APRS++.
- **Trying TNC BLE.** Press **4** until the radio shows **BLE** to try its paired Nordic UART mode with APRS++'s **BLE KISS TNC**. Follow the receive test below to confirm the link. Upstream also documents the separate **APRS** mode and `UV5R TNC` device for aprs.fi on iOS. [TNC BLE controls](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/tnc_ble)

## 5. Receive first, then send a test position

1. Enable **Receive only** before tapping **Start Tracking**. With RNS TNC over Bluetooth, look for **BLE OK** on the radio. Wait for a known APRS packet on the channel and check that it decodes in APRS++.
2. To transmit, set your licensed **Callsign**, **SSID**, and APRS path. Allow location access and wait for a fix. Tap **Stop Tracking**, then turn off **Receive only**. When the channel is clear, tap **Send Position** once and confirm reception on a second APRS receiver.
3. Use **Start Tracking** for periodic reports. If a packet fails to go out, check **Diagnostics → Field Ready**. If the RNS TNC link stalls waiting for `READY`, press **5** on the radio to resync it.
