---
title: "APRS++ Quick Start: A Cheap, Rugged APRS Setup"
date: 2026-12-23
slug: aprs-plus-plus-quick-start
description: "Set up APRS++ on Android with a Baofeng UV-5R Mini, use SOFT TNC, and send a test packet on Pune's 144.630 MHz APRS channel."
draft: false
tags:
- APRS
- Amateur Radio
- Baofeng
- Bluetooth
---

The most cost-effective, rugged and elegant way I know to get on APRS is a Baofeng UV-5R Mini and the Android phone you already carry. Open-UV5R-Mini turns the handheld into its own packet modem (TNC), and APRS++ talks to it over Bluetooth. Clip the radio to your pack, slip the phone into a pocket, and go. The radio has its own battery, and there's no extra box to mount or audio cable to snag.

The PicoAPRS Version 4 tops out at **1 W**, which can be plenty in a less built-up city. When you're surrounded by monstrous concrete buildings and your packet is barely making it to the digipeater, sometimes you want a bit of that **5 W** punch the UV-5R Mini is rated for on high power. That's where the PicoAPRS has nothing on this setup. [PicoAPRS V4 specs](https://www.picoaprs.de/index_en.php) · [Baofeng UV-5R Mini specs](https://www.baofengradio.com/products/5r-mini?variant=41326187446352)

Once you've tossed a radio and phone in a bag and called it done, a stack of boxes held together with Velcro starts to look janky. Add a tangle of patch leads and it's plain fugly.

![Elegant and cost-effective APRS setup](/images/Elegant-Easy-APRS-1.jpg)

Use a ready-made or homemade K1 USB programming cable to flash the firmware and install the radio apps. Once Bluetooth is paired, the cable can stay on the bench. [Open-UV5R-Mini](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/) · [APRS++ for Android](https://play.google.com/store/apps/details?id=com.bunzee.aprsplusplus)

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

## 2. Install SOFT TNC

1. Boot the radio normally and leave it on the main screen. Connect the K1 programming cable to the computer. In Chrome or Edge, open the **Apps** page and choose **Use cable**. [Open-UV5R-Mini Apps page](https://megathelegend.github.io/Open-UV5R-Mini/remote.html#apps)
2. Search for **SOFT TNC** (`softtnc`), click **Install**, and press **MENU** on the radio when prompted. If the card is missing, add the UV-5R-Mini-Apps repository under **Apps from other people**. Also install **BT SERIAL** (`btserial`) if it is missing from the radio's Bluetooth menu; use it for pairing in step 4. [UV-5R-Mini-Apps repository](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps) · [SOFT TNC app and controls](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/softtnc)

SOFT TNC decodes received APRS audio in software and provides a KISS connection to the phone. No internal wire modification is needed.

## 3. Set up the Pune APRS channel

| Radio setting | Value |
| --- | --- |
| VFO frequency for Pune (PNQ) | **144.630 MHz** |
| Bandwidth | **Narrow** |
| Squelch | **0** (fully open) |
| Repeater shift | **Off** (simplex) |
| RX and TX CTCSS/DCS | **Off** |
| VOX | **Off** |

Tune the active VFO before opening **SOFT TNC**. In the app, use **UP/DOWN** to select **VFO** and confirm **144.630 MHz** on its screen. Alternatively, type **144630** (six digits in kHz) to set the frequency directly. SOFT TNC handles Bell 202 APRS at 1200 baud. [SOFT TNC controls](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/tree/main/softtnc)

## 4. Pair the phone, then connect APRS++

1. On the radio, open **MENU → BLUETOOTH → BT SERIAL** and press **5** to enable pairing mode. The screen shows **PAIRING ON** with a 60-second countdown.
2. On Android, open Bluetooth settings, scan for new devices, and select the radio's name (shown under **MENU → SYSTEM → RADIO NAME**). Enter the six-digit **KEY** displayed on the radio when prompted. Wait for **PAIRED, ENCRYPTED**. Pairing mode ends automatically after success; if it times out, press **5** and try again. [Official pairing instructions](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/blob/main/docs/BLUETOOTH.md#pairing-mode)
3. Exit **BT SERIAL** and open **SOFT TNC**. Confirm the operating frequency again. Bluetooth starts enabled on current versions; **V/M** toggles it if needed.
4. In APRS++, open **Preferences → Connection Preferences**, set **Operating Mode → BLE KISS TNC**, then tap **Choose BLE TNC**. Allow **Nearby devices** access if prompted, select **UV-5R Mini TNC**, and choose **Use without pairing**. SOFT TNC's BLE KISS service is separate from the paired BT SERIAL service. Keep SOFT TNC open. [SOFT TNC BLE implementation](https://github.com/MegaTheLEGEND/UV-5R-Mini-Apps/blob/main/softtnc/softtnc_ble.c)
5. Return to APRS++'s radio screen, enable **Receive only**, and tap **Start Tracking** to connect. After the receive test below, use **Send Position** for a single beacon or leave tracking running for periodic reports.

For one-tap access to **SOFT TNC**, go to **MENU → SYSTEM → BUTTON MAP → `= PRESS`**. Press **MENU** to edit, use **UP/DOWN** to choose **SOFT TNC**, then press **MENU** to save. Back on the main screen, tap **`=`** to open the app. **V/M HOLD** and **A/B HOLD** work too. [Button Map guide](https://github.com/MegaTheLEGEND/Open-UV5R-Mini/blob/main/docs/RADIO.md#keys)

## 5. Receive first, then send a test position

1. Enable **Receive only** in APRS++ before tapping **Start Tracking**. Wait for a known APRS packet on the channel and check that it appears in SOFT TNC and decodes in APRS++.
2. To transmit, set your licensed **Callsign**, **SSID**, and APRS path. Allow location access and wait for a fix. Tap **Stop Tracking**, then turn off **Receive only**. SOFT TNC enables phone transmit by default on current versions; **0** toggles it for the session. If it reports **BT TX: PRESS 0**, press **0** and check the displayed transmit frequency. When the channel is clear, tap **Send Position** once and confirm reception on a second APRS receiver.
3. Use **Start Tracking** for periodic reports. If a packet fails to go out, check **Diagnostics → Field Ready** in APRS++, then confirm SOFT TNC is still open, Bluetooth is enabled, and phone transmit is allowed on the intended frequency.
