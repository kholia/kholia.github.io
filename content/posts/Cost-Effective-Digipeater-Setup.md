---
title: "Cost-effective APRS Digipeater Setup"
date: 2026-12-30
draft: false
tags:
- APRS
- VHF
- BaoFeng
- Digipeater
- PoE
---

The plan is to mount a BaoFeng APRS digipeater in an **IP65 enclosure** near
the top of the tower, close to the planned **Diamond X-50 antenna**. A very
short coax jumper connects the radio to the antenna, keeping feedline loss low.
The long run up the tower is Cat 6 LAN cable, which carries DC power from
inside the building to the radio.

[![Diamond X-50 antenna on a test mast, showing the vertical element and radials](/images/Diamond-X50A.jpg)](/images/Diamond-X50A.jpg)

*Diamond X-50 antenna on a test mast. [Photo from Diamond Antenna](https://www.diamondantenna.net/x50a.html).*

## Powering the BaoFeng over Cat 6

A low-cost passive PoE injector inside the building feeds DC onto the Cat 6
cable. At the top of the tower, the matching extractor takes DC off the cable
for the BaoFeng's external power input. The
[Adafruit passive PoE cable set from Evelta](https://evelta.com/passive-poe-injector-cable-set/)
includes both the injector and the extractor.

To distribute DC power to the radio and the APRS controller, we can use a
5.5 × 2.1 mm barrel splitter on the extractor's DC output. Sharvi Electronics
carries a [1-to-2 splitter](https://sharvielectronics.com/product/dc-jack-1-female-to-2-male-dc-power-splitter-extension-cable-5-5-x-2-1mm/)
and a [1-to-4 splitter](https://sharvielectronics.com/product/dc-jack-1-female-to-4-male-dc-power-splitter-extension-cable-5-5-x-2-1mm/).
Both pass the same supply voltage to every branch, so each device gets its
required voltage from its own regulator where needed.

At the tower, we'll put a CC/CV DC–DC buck module between the PoE extractor and
the battery shim. We'll set the output voltage to match the BaoFeng's battery
input and set the current limit high enough for the radio's transmit peaks.
The voltage at the extractor needs to stay above the buck module's output by
enough for the module to regulate while the radio transmits. [Planned buck module from Robu](https://robu.in/product/10a-dc-dc-step-down-adjustable-constant-voltage-module/).

At the radio, a [3D-printed battery shim](https://www.thingiverse.com/thing:7347264)
fits onto the BaoFeng in place of its battery pack. The shim makes it easy to
connect external power and holds the connection **very securely**.
For the shim contacts, QuartzComponents carries several strip options, including
[8 mm × 0.15 mm pure nickel strip](https://quartzcomponents.com/products/nickel-strip-pure-18650-8mm-thickness-0-15mm)
and lower-cost [nickel-coated strip](https://quartzcomponents.com/products/8mm-0-15mm-nickel-coated-battery-strip-for-18650-cells-spot-welding-strip).

[![Adafruit passive PoE injector and extractor with RJ45 and DC barrel connectors](/images/Adafruit-435-Passive-PoE.jpg)](/images/Adafruit-435-Passive-PoE.jpg)

*Passive PoE injector and extractor. [Product photo from Adafruit](https://www.adafruit.com/product/435).*

With passive PoE, the injector puts the supply voltage directly onto the cable.
Use a clean DC supply and check the voltage at the radio while it transmits to
account for voltage drop over the run. A noisy switching supply can couple RF
noise onto a long Cat 6 cable, so a linear supply is a good option for this setup.

## Running APRS on an MCU

We will replace the Raspberry Pi with a **Pico 2 MCU board** running the digipeater
and iGate firmware. That should cut idle power draw and remove the dependency
on a microSD card for unattended operation.

The Pico 2 MCU will run the new **Super Wolf™** decoder, which offers exceptional
decoding performance compared with the hardware FSK decoding engine built into
Beken radio chips.

### Traditional BaoFeng with stock firmware

A traditional BaoFeng with stock firmware needs an analog audio interface. The
MCU acts as the packet modem. It decodes the radio's receive audio, sends
modulated audio back through the mic input, and keys the radio through PTT.

For the audio interface, [APRS++ from Bunzee Labs](https://bunzee-labs.com/products/aprs-plus-plus)
offers the best performance for this setup.

[![3D render of the Bunzee Labs RadioLink APRS++ interface](https://bunzee-labs.com/static/images/RadioLink-3D-Render.png)](https://bunzee-labs.com/static/images/RadioLink-3D-Render.png)

*RadioLink APRS++ interface. [3D render from Bunzee Labs](https://bunzee-labs.com/products/aprs-plus-plus).*

We recently got common **CM108 USB sound cards** working directly on Raspberry
Pi RP2350 boards in USB Audio Class (UAC) host mode. Our upstreaming work is
tracked in [TinyUSB PR #4948](https://github.com/hathach/tinyusb/pull/4948),
[Pico-PIO-USB PR #220](https://github.com/sekigon-gonnoc/Pico-PIO-USB/pull/220),
and [TinyUSB PR #4949](https://github.com/hathach/tinyusb/pull/4949).

For a wired build, a [USB-A female to 2.54 mm breakout from Sharvi Electronics](https://sharvielectronics.com/product/usb-female-to-2-54mm-breakout-board-with-direct-4-pin-adapter-board/)
can provide the socket for the CM108. It's a passive breakout. Connect D+ and
D− to the board's native USB data lines, share ground, and supply regulated
5 V to USB VBUS. Keep the data pair short and run the RP2350 firmware in UAC
host mode. On a Pico 2, the underside pads are TP3 for D+, TP2 for D−, and
TP1 for ground. Use the breakout or the onboard USB socket for this port, one
at a time. [Pico 2 datasheet](https://pip-assets.raspberrypi.com/categories/1005-raspberry-pi-pico-2/documents/RP-008299-DS-3-pico-2-datasheet.pdf).

The RP2350's built-in ADC gives roughly 9–10 effective bits. For the radio
audio, we plan to use a dedicated stereo codec with 16-bit or 24-bit samples.
The CM108 test gives us a working USB audio path on the MCU. [RP2350 datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf).

### Flashable BaoFeng UV-5R Mini

A compatible UV-5R Mini running Open-UV5R-Mini can act as its own packet modem.
The controller can exchange packets with the radio over Bluetooth or over a
wired serial connection through the K1 programming cable. Either packet link
lets the radio handle modulation and decoding internally. Both connection
options are covered in the [APRS++ quick start]({{< relref "aprs-plus-plus-quick-start.md" >}}).

## Adding iGate capability

The same Cat 6 cable can carry Ethernet data alongside DC power. Connect the
injector's Ethernet port to the home LAN and the extractor's Ethernet port to
the [W5500 Ethernet module from Hubtronics](https://hubtronics.in/w5500-ethernet-converter-module)
at the tower. The W5500 connects to the RP2350 over SPI, giving the controller
internet access to forward received packets to APRS-IS as an iGate. I use the
same single-cable approach in [ADS-B decoding under 1W and US$25]({{< relref "Sub-1W-ADS-B-Receiver.md" >}}).

[![ADS-B prototype in an open enclosure with the passive PoE extractor connected](/images/ADS-B-3.jpg)](/images/ADS-B-3.jpg)

*The earlier ADS-B prototype using the same passive PoE approach.*

## Solar power option

For a solar-powered version, we plan to pair a suitable nominal **12 V solar
panel** with the [Waveshare Solar Power Manager (D)](https://www.waveshare.com/solar-power-manager-d.htm).
The module charges a 3.7 V lithium battery and provides a regulated 5 V output
rated at up to 3 A. We'll check the panel's open-circuit voltage against the
module's input limit and measure the setup's idle draw and transmit peaks before
sizing the panel and battery. The BaoFeng will need a power adapter that matches
its external input voltage and can supply enough current during transmit.

## Build references

- [Simplest APRS Digipeater and iGate on MCU]({{< relref "Simplest-APRS-Digipeater-iGate-On-MCU.md" >}})
