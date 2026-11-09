---
title: "AM DRM (DRM30) decoding under 10 dollars"
date: 2026-12-23
description: "An RP2350B samples medium-wave RF directly, decodes DRM30 on the board, and sends the audio over USB."
draft: false
tags:
- DRM
- SDR
- medium-wave
- RP2350
- embedded
- DRM30
- MicroDRM
---

After the [five-dollar WCH receiver]({{< ref "/posts/am-drm-drm30-decoding-under-5-dollars.md" >}}), I wanted to try the same 1 MHz DRM station on a Raspberry Pi microcontroller. The Adafruit Fruit Jam locked onto the signal, and a few seconds later the sound came out of my laptop. The board was sampling the RF and decoding the station itself. The laptop saw a USB microphone.

![Adafruit Fruit Jam assembled with its top plate and labeled connectors](/images/microdrm-fruit-jam.png)

*Adafruit Fruit Jam. [Photo by Tim C, Adafruit Learning System](https://learn.adafruit.com/assets/139687), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).*

## The ADC is the RF input

MicroDRM takes a filtered medium-wave signal straight into **GPIO42 / ADC2** on the RP2350B. A coupling capacitor and a bias network put the RF swing around half the ADC reference. DMA moves the 12-bit samples into a ring. At 1 MHz the ADC runs at **480 kS/s**, so the wanted carrier appears at **40 kHz** in the sampled data. A fixed-point digital mixer brings that image to zero frequency and the decimator produces complex I/Q. The ADC also folds other parts of the band into that same range. A signal at 920 kHz, for instance, folds to the same 40 kHz as the bench station. That's why a tuned preselector matters when I swap the signal source for an antenna. [RP2350 ADC documentation](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf)

One core handles capture, mixing, USB and the audio decoder. The other runs the DRM demodulator and extracts compressed audio from the multiplex. We use [DecDRM](https://github.com/CasualArclamp/DecDRM), adapted for our own ADC and downconverter. For the xHE-AAC bench stream, FFmpeg decodes the audio on the RP2350B. The USB build sends **24 kHz mono PCM** to the host and exposes separate serial ports for tuning and diagnostics.

## The 1 MHz bench station

DecDRM and a HackRF supplied a Mode B signal in a 10 kHz channel with mono xHE-AAC encoded at 10 kbit/s. On the Fruit Jam, I tuned to 1000 kHz and got **DecDRM Test** as the service label. Getting the label came first. Keeping the PCM queue full took more work, especially with spectral band replication (SBR) enabled. [DecDRM](https://github.com/CasualArclamp/DecDRM)

<audio controls autoplay aria-label="Fruit Jam DRM30 bench recording">
  <source src="/audio/fruit-jam.wav" type="audio/wav">
  <a href="/audio/fruit-jam.wav">Download the Fruit Jam recording</a>
</audio>

![HackRF One software-defined radio in its enclosure with a USB cable](/images/microdrm-hackrf-one.jpg)

*HackRF One reference photo. [Alexander Neumann, Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hackrf-one-img_0005.jpg), public domain.*

On the 1 MHz Fruit Jam test stream, median logged decode time fell from **229 ms per frame with FDK-AAC** to **42 ms with our optimized FFmpeg xHE-AAC build**, a **5.4× speedup** with half-rate SBR on FFmpeg.

In one run, the debug log showed **209 FAC, 70 SDC and 204 MSC frames**, with **935 successful audio decodes**, and zero USB audio underruns or dropped audio units at that point. The codec was running half-rate SBR. That was a controlled bench signal and a snapshot of one run. Weak-signal sensitivity and adjacent-channel rejection still need measurements. The current firmware also logs the peak PSRAM allocation since boot so we can see how much memory the receiver actually needs.

## Where the ten dollars go

The cheaper hardware target is the **Waveshare Core2350B2 kit**. Select **8 MB PSRAM** and **USB port adapter included**. Waveshare lists the board and kit variants at **$4.99 to $7.99**, so using the top of that range leaves about **$2 for the coupling and bias passives**. That's the target for the module, USB adapter and basic RF input, before shipping and tax. It assumes a USB cable and a filtered RF source are already on the bench. The Fruit Jam used for the tests and the custom carrier below are separate builds. [Waveshare Core2350B kit options and pricing](https://www.waveshare.com/product/raspberry-pi/core2350b.htm)

![Waveshare Core2350B2 module with 8 MB of PSRAM](/images/microdrm-core2350b2.jpg)

![Waveshare Core2350B2 module with 8 MB of PSRAM](/images/Core2350B0-Helper-1.jpg)

*The Waveshare Core2350B2 module. [Waveshare product photo](https://www.waveshare.com/product/raspberry-pi/core2350b.htm).*

For a wired prototype, the module exposes **GPIO42 on P4 pin 13**. For a low-level, filtered RF source, feed the pin through a 10 nF coupling capacitor. Connect the midpoint of a pair of 2.2 kΩ resistors between 3.3 V and ground to the same pin. Connect the source ground to the module ground and check that the waveform stays within the ADC input range. The 8 MiB part is the one the current firmware expects. The receiver builds use an overclock, while the stock-clock PSRAM diagnostic is the first check for a new module. [Waveshare schematic](https://files.waveshare.com/wiki/Core2350B0/Core2350B.pdf)

## Why not a custom PCB from scratch?

For a handful of prototypes, we found it cheaper to buy the assembled Core2350B2 than to source the RP2350B, flash, PSRAM, crystal, regulator and passives individually and pay for PCB fabrication and assembly. We can solder the module onto a simple carrier and spend our board work on the RF input. [Waveshare module schematic](https://files.waveshare.com/wiki/Core2350B0/Core2350B.pdf)

## Putting it in a dongle

**DongleSDR-v2** is our 54 × 27 mm carrier for the Core2350B2. USB-C is on one end and the SMA is on the other. The latest revision filters the USB supply, adds a jumper-selectable 5 V antenna bias tee, and bypasses the ADC's DC bias on a separate node so the large capacitors stay out of the RF signal path. The KiCad checks and enclosure fit are done.

![DongleSDR v2 Render-1](/images/DongleSDR-v2-Render-2.png)

## Demo

RX:

```bash
$ # rigctl -m 41001 -r /dev/ttyACM0 -s 115200 f F 1000000 f

❯ python3 SW_RP2350/cat_drm.py --khz 1000 --mode b --wait-lock 15; sleep 5 && make debug
Tuned to 1000 kHz DRM. Waiting for lock.
DRM locked at 1000 kHz (DecDRM Test)
[2026-12-24T14:53:09+05:30] Connected /dev/serial/by-id/usb-MicroDRM_Fruit_Jam_DRM_Audio_CAT_314712567F6D0720-if04 (/dev/ttyACM1)
MicroDRM USB diagnostics
Boot reset chip=0x00010000 watchdog=0x00000001 uptime-ms=11516 usb-epoch=2 recovery=0 previous-stage=none
Clocks sys=384 MHz adc=48 MHz psram-qmi=76800 kHz flash-qmi=96000 kHz core-mV=1300 requested=384 MHz flash-id=ef4018 flash-cmd=eb flash-rxdelay=6
CPU work core0=n/a core1=n/a
PSRAM bytes used=1552076 peak=1557004 total=8388608 heap-free=6779924 reserved=131072 tables=74464
11519ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=724 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=16 SDC=5 MSC=11 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=48 errors=4 preplay-errors=4 PCM-queued=77256 USB-samples=21768 host-open=1 underruns=0 unit-drops=0 decode-us=40224 peak-us=43002 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=48 qmf-c0-us=0 qmf-c1-us=4193 qmf-claim-us=2313
CPU work core0=78.6% core1=39.9%
PSRAM bytes used=1551684 peak=1557004 total=8388608 heap-free=6780316 reserved=131072 tables=74464
12521ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=818 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=18 SDC=6 MSC=13 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=60 errors=4 preplay-errors=4 PCM-queued=77088 USB-samples=45840 host-open=1 underruns=0 unit-drops=0 decode-us=38312 peak-us=43547 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=60 qmf-c0-us=0 qmf-c1-us=4074 qmf-claim-us=21
CPU work core0=82.4% core1=46.4%
PSRAM bytes used=1553732 peak=1557004 total=8388608 heap-free=6778268 reserved=131072 tables=74464
13523ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=911 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=21 SDC=7 MSC=16 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=74 errors=4 preplay-errors=4 PCM-queued=81688 USB-samples=69888 host-open=1 underruns=0 unit-drops=0 decode-us=40355 peak-us=43547 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=74 qmf-c0-us=0 qmf-c1-us=4095 qmf-claim-us=4369
CPU work core0=77.3% core1=40.6%
PSRAM bytes used=1551684 peak=1557004 total=8388608 heap-free=6780316 reserved=131072 tables=74464
14526ms I/Q cmd=401 ready=401 queued=4 decoded-blocks=1004 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=23 SDC=8 MSC=18 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=84 errors=4 preplay-errors=4 PCM-queued=78120 USB-samples=93960 host-open=1 underruns=0 unit-drops=0 decode-us=41138 peak-us=43547 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=84 qmf-c0-us=0 qmf-c1-us=4239 qmf-claim-us=2396
CPU work core0=81.2% core1=46.0%
PSRAM bytes used=1551948 peak=1557004 total=8388608 heap-free=6780052 reserved=131072 tables=74464
15529ms I/Q cmd=401 ready=401 queued=1 decoded-blocks=1099 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=26 SDC=9 MSC=21 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=96 errors=4 preplay-errors=4 PCM-queued=79392 USB-samples=118032 host-open=1 underruns=0 unit-drops=0 decode-us=36830 peak-us=44421 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=97 qmf-c0-us=0 qmf-c1-us=4468 qmf-claim-us=27
CPU work core0=77.4% core1=41.4%
PSRAM bytes used=1551684 peak=1557008 total=8388608 heap-free=6780316 reserved=131072 tables=74464
16532ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1194 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=28 SDC=10 MSC=23 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=107 errors=4 preplay-errors=4 PCM-queued=77104 USB-samples=142104 host-open=1 underruns=0 unit-drops=0 decode-us=43020 peak-us=44421 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=107 qmf-c0-us=0 qmf-c1-us=4124 qmf-claim-us=2676
CPU work core0=80.5% core1=47.8%
PSRAM bytes used=1552076 peak=1557008 total=8388608 heap-free=6779924 reserved=131072 tables=74464
17534ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1288 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=31 SDC=11 MSC=26 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=119 errors=4 preplay-errors=4 PCM-queued=76568 USB-samples=166152 host-open=1 underruns=0 unit-drops=0 decode-us=42397 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=119 qmf-c0-us=0 qmf-c1-us=4302 qmf-claim-us=3115
CPU work core0=80.1% core1=42.9%
PSRAM bytes used=1553732 peak=1557008 total=8388608 heap-free=6778268 reserved=131072 tables=74464
18536ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1381 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=33 SDC=11 MSC=28 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=131 errors=4 preplay-errors=4 PCM-queued=78112 USB-samples=190200 host-open=1 underruns=0 unit-drops=0 decode-us=39735 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=131 qmf-c0-us=0 qmf-c1-us=4138 qmf-claim-us=21
CPU work core0=82.5% core1=47.4%
PSRAM bytes used=1551816 peak=1557008 total=8388608 heap-free=6780184 reserved=131072 tables=74464
19539ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1476 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=36 SDC=12 MSC=31 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=144 errors=4 preplay-errors=4 PCM-queued=81168 USB-samples=214272 host-open=1 underruns=0 unit-drops=0 decode-us=39489 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=144 qmf-c0-us=0 qmf-c1-us=4133 qmf-claim-us=25
CPU work core0=77.3% core1=42.1%
PSRAM bytes used=1551684 peak=1557008 total=8388608 heap-free=6780316 reserved=131072 tables=74464
20541ms I/Q cmd=401 ready=401 queued=12 decoded-blocks=1566 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=38 SDC=13 MSC=33 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=154 errors=4 preplay-errors=4 PCM-queued=77120 USB-samples=238320 host-open=1 underruns=0 unit-drops=0 decode-us=39757 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=154 qmf-c0-us=0 qmf-c1-us=4273 qmf-claim-us=27
CPU work core0=81.4% core1=44.7%
PSRAM bytes used=1551948 peak=1557008 total=8388608 heap-free=6780052 reserved=131072 tables=74464
21543ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1664 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=41 SDC=14 MSC=36 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/pcm ok=166 errors=4 preplay-errors=4 PCM-queued=78584 USB-samples=262368 host-open=1 underruns=0 unit-drops=0 decode-us=38323 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=167 qmf-c0-us=0 qmf-c1-us=4276 qmf-claim-us=31
CPU work core0=77.4% core1=41.0%
PSRAM bytes used=1553732 peak=1557008 total=8388608 heap-free=6778268 reserved=131072 tables=74464
22546ms I/Q cmd=401 ready=401 queued=4 decoded-blocks=1756 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=43 SDC=15 MSC=38 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=177 errors=4 preplay-errors=4 PCM-queued=76104 USB-samples=286440 host-open=1 underruns=0 unit-drops=0 decode-us=39302 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=0 qmf-c1=177 qmf-c0-us=0 qmf-c1-us=4228 qmf-claim-us=28
CPU work core0=82.3% core1=47.3%
PSRAM bytes used=1553864 peak=1559052 total=8388608 heap-free=6778136 reserved=131072 tables=74464
23550ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1851 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=46 SDC=16 MSC=41 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=190 errors=4 preplay-errors=4 PCM-queued=79064 USB-samples=310512 host-open=1 underruns=0 unit-drops=0 decode-us=39824 peak-us=47944 sbr-div=2 sbr-core-limit=0 qmf-c0=1 qmf-c1=189 qmf-c0-us=5918 qmf-c1-us=4148 qmf-claim-us=27
CPU work core0=78.2% core1=42.2%
PSRAM bytes used=1553732 peak=1559052 total=8388608 heap-free=6778268 reserved=131072 tables=74464
24552ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=1946 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=48 SDC=16 MSC=43 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=201 errors=4 preplay-errors=4 PCM-queued=77088 USB-samples=334584 host-open=1 underruns=0 unit-drops=0 decode-us=41306 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=1 qmf-c1=200 qmf-c0-us=5918 qmf-c1-us=4200 qmf-claim-us=1357
CPU work core0=83.0% core1=48.5%
PSRAM bytes used=1555908 peak=1559052 total=8388608 heap-free=6776092 reserved=131072 tables=74464
25555ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=2039 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=51 SDC=17 MSC=46 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/pcm ok=214 errors=4 preplay-errors=4 PCM-queued=80528 USB-samples=358656 host-open=1 underruns=0 unit-drops=0 decode-us=39105 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=1 qmf-c1=214 qmf-c0-us=5918 qmf-c1-us=4189 qmf-claim-us=21
CPU work core0=76.4% core1=42.8%
PSRAM bytes used=1556436 peak=1559052 total=8388608 heap-free=6775564 reserved=131072 tables=74464
26558ms I/Q cmd=401 ready=401 queued=8 decoded-blocks=2131 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=53 SDC=18 MSC=48 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=224 errors=4 preplay-errors=4 PCM-queued=76144 USB-samples=382728 host-open=1 underruns=0 unit-drops=0 decode-us=43344 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=1 qmf-c1=223 qmf-c0-us=5918 qmf-c1-us=4125 qmf-claim-us=24
CPU work core0=83.1% core1=48.2%
PSRAM bytes used=1553732 peak=1559052 total=8388608 heap-free=6778268 reserved=131072 tables=74464
27560ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=2228 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=56 SDC=19 MSC=51 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=238 errors=4 preplay-errors=4 PCM-queued=80672 USB-samples=406776 host-open=1 underruns=0 unit-drops=0 decode-us=38701 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=1 qmf-c1=237 qmf-c0-us=5918 qmf-c1-us=4348 qmf-claim-us=1437
CPU work core0=77.9% core1=42.4%
PSRAM bytes used=1553732 peak=1559052 total=8388608 heap-free=6778268 reserved=131072 tables=74464
28562ms I/Q cmd=401 ready=401 queued=8 decoded-blocks=2319 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=58 SDC=20 MSC=53 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=248 errors=4 preplay-errors=4 PCM-queued=77104 USB-samples=430824 host-open=1 underruns=0 unit-drops=0 decode-us=41548 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=2 qmf-c1=246 qmf-c0-us=6699 qmf-c1-us=4305 qmf-claim-us=2012
CPU work core0=81.5% core1=48.4%
PSRAM bytes used=1553996 peak=1559052 total=8388608 heap-free=6778004 reserved=131072 tables=74464
29564ms I/Q cmd=401 ready=401 queued=3 decoded-blocks=2415 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=61 SDC=21 MSC=56 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=260 errors=4 preplay-errors=4 PCM-queued=78424 USB-samples=454872 host-open=1 underruns=0 unit-drops=0 decode-us=40061 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=2 qmf-c1=259 qmf-c0-us=6699 qmf-c1-us=4412 qmf-claim-us=1252
CPU work core0=77.3% core1=41.8%
PSRAM bytes used=1555780 peak=1559052 total=8388608 heap-free=6776220 reserved=131072 tables=74464
30568ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=2509 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=63 SDC=21 MSC=58 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=271 errors=4 preplay-errors=4 PCM-queued=76064 USB-samples=478968 host-open=1 underruns=0 unit-drops=0 decode-us=39297 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=2 qmf-c1=269 qmf-c0-us=6699 qmf-c1-us=4087 qmf-claim-us=21
CPU work core0=83.4% core1=50.7%
PSRAM bytes used=1553732 peak=1559068 total=8388608 heap-free=6778268 reserved=131072 tables=74464
31570ms I/Q cmd=401 ready=401 queued=0 decoded-blocks=2604 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=66 SDC=22 MSC=61 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=ready ok=285 errors=4 preplay-errors=4 PCM-queued=80664 USB-samples=503016 host-open=1 underruns=0 unit-drops=0 decode-us=38286 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=2 qmf-c1=283 qmf-c0-us=6699 qmf-c1-us=4339 qmf-claim-us=27
CPU work core0=79.0% core1=43.7%
PSRAM bytes used=1554256 peak=1559068 total=8388608 heap-free=6777744 reserved=131072 tables=74464
32573ms I/Q cmd=401 ready=401 queued=4 decoded-blocks=2696 adc=480000 fifo=0 dma=0 ring=0 adc-errors=0 stalls=0
DRM FAC=68 SDC=23 MSC=63 timer-backsteps=0 max-backstep-us=0 mode=B
Audio stage=decoding/send ok=295 errors=4 preplay-errors=4 PCM-queued=77744 USB-samples=527064 host-open=1 underruns=0 unit-drops=0 decode-us=38158 peak-us=48269 sbr-div=2 sbr-core-limit=0 qmf-c0=3 qmf-c1=292 qmf-c0-us=6661 qmf-c1-us=4328 qmf-claim-us=25
CPU work core0=81.8% core1=45.4%
``` 

Notes: PSRAM RAM usage is under 2MB and we even have `Spectral band replication (SBR)` working - w00t!

TX:

```
❯ DecDRM/scripts/tx-hackrf-am.sh --favorite
    Finished `release` profile [optimized + debuginfo] target(s) in 0.28s
mode B / 10 kHz (SO 3), MSC 16-QAM protection 0, SDC 4-QAM, long interleaving
MSC 582 bytes per frame (11.65 kbit/s), SDC 37 bytes per super frame
stream 0: 582 bytes (11.64 kbit/s) part B - service 0 "DecDRM Test": xHE-AAC mono, 48 kHz (12 kHz core), encoder 10.00 kbit/s
hackrf: 1.0000 MHz (LO 1.2500 MHz + IF -250 kHz), 2 Msps, TX gain 42 dB, resampler fast
hackrf: 1.0000 MHz (LO 1.2500 MHz, IF -250 kHz), 2 Msps, TX gain 42 dB, resampler fast
        occupied band: 995.2..1004.8 kHz
[   5.2s] output -17.0 dBFS rms,  -4.7 dBFS peak, 0 clipped; SDC 27/37 bytes, time 2026-12-23 13:19 UTC
          hackrf: 4.2 s transmitted, 1.0 s buffered
          service 0 000042 "DecDRM Test" 11.64 kbit/s: xHE-AAC mono, 48 kHz (12 kHz core), input -23.5 dBFS
[  10.0s] output -17.0 dBFS rms,  -5.0 dBFS peak, 0 clipped; SDC 27/37 bytes, time 2026-12-23 13:19 UTC
          hackrf: 9.0 s transmitted, 1.0 s buffered
          service 0 000042 "DecDRM Test" 11.64 kbit/s: xHE-AAC mono, 48 kHz (12 kHz core), input -20.0 dBFS
[  15.2s] output -17.0 dBFS rms,  -4.7 dBFS peak, 0 clipped; SDC 27/37 bytes, time 2026-12-23 13:19 UTC
          hackrf: 14.2 s transmitted, 1.0 s buffered
```

## References

- https://github.com/CasualArclamp/DecDRM

- [Simple, best, extensible CAT protocol](https://github.com/Hamlib/Hamlib/blob/master/rigs/simplecat/simplecat.c)

- https://github.com/ur8us/lionel-firmware (uses additional 'expensive' radio chip)
