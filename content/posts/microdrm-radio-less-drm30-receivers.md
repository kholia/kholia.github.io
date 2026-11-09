---
title: "MicroDRM: A series of radio-less DRM30 receivers"
date: 2026-12-28
description: "Progressive constraints: start with working DRM reception, then keep simplifying the hardware until a microcontroller becomes the receiver."
draft: false
tags:
- MicroDRM
- DRM30
- SDR
- embedded
- engineering
---

MicroDRM is a series of DRM30 digital-radio receivers built around ordinary microcontrollers. "Radio-less" means **no dedicated radio receiver IC**: the MCU's ADC samples the RF, and software does the receiving.

The central engineering idea is **progressive constraints**. Get interested in a problem. Find the easiest working solution. Add a constraint, solve it, and repeat until the result is simple enough to build, understand and share.

That is my problem-solving method. MicroDRM is one example. :)

1. **PC + Airspy HF+ Discovery + DREAM.** Hear the station using existing tools. Easiest to start with!

2. **Direct sampling: AD9226 SDR + FPGA + ESP32-P4.** An existing **65 MS/s AD9226 ADC module** proved the embedded direct-sampling concept: ADC for RF capture, FPGA for front-end processing, MCU for decoding.

3. **Airspy → I/Q streaming → ESP32-S3.** Keep the known-good RF source and make decoding fit a smaller MCU. Returning to the Airspy isolates the compute problem from the RF front end.

4. **Direct sampling on the MCU: STM32H7 → CH32H417 → RP2350A.** Remove the external RF ADC and FPGA. Sampling, digital mixing, filtering, DRM demodulation and audio decoding now fit on the MCU.

The path doubles back when that makes the next question easier to answer. **Add one constraint, preserve a working reference, and simplify again.** Fewer parts on the board can demand more careful software: sample rates, memory placement and buffering become central to continuous audio.

India is a particularly good fit for this constraint. The [DRM Reception Project's frequency list](https://www.drmrx.org/drm-broadcasts-all-by-frequency/) places Akashvani's listed DRM broadcasts on **medium wave, roughly 549-1512 kHz**. Those low carrier frequencies put direct sampling within reach of ordinary MCU ADCs, without a dedicated RF ADC. Bandpass sampling lets us capture a narrow DRM channel even below twice the carrier frequency, provided the ADC has sufficient analog input bandwidth and the RF filtering rejects unwanted aliases.

The constraints have produced concrete results:

- **Native radio-less reception:** the CH32H417 and RP2350 builds sample RF and decode DRM and xHE-AAC on the MCU. The CH32H417 drives an I²S DAC; the RP2350 sends decoded PCM over USB. The host is an audio sink, with reception and decoding on the board.
- **5.4× faster audio decoding in our Fruit Jam bench comparison:** median logged time fell from **229 ms/frame with FDK-AAC to 42 ms/frame with our optimized FFmpeg xHE-AAC build**, using half-rate spectral band replication (SBR) on FFmpeg. This measures the tested configurations, including the reduced synthesis rate.
- **Continuous playback:** the CH32H417 bench reference recorded **zero additional DAC underruns over five minutes** of locked playback. One RP2350 run reached **935 successful audio decodes with zero USB audio underruns or dropped audio units**, using half-rate SBR.

Working reception is **proven and reproducible across the MicroDRM30 platforms**, with code and build instructions available in [MicroDRM](https://github.com/kholia/MicroDRM). The figures above are platform-specific **1 MHz bench results**. Antenna reception needs filtering, coupling and biasing; sensitivity and adjacent-channel rejection still need measurements.

The next constraint is **wider DRM coverage at low cost**, extending into shortwave. We plan to reduce the proven AD9226 design's cost with a cheap **MS9280 ADC + small FPGA**, downconverting and decimating before the MCU. The other path is the **[dsPIC33AK](https://www.microchip.com/en-us/product/dspic33ak512mps512) with its 40 MS/s ADC**, for direct sampling into the lower HF bands without an external RF ADC. Both need suitable filtering and gain; their usable coverage remains to be measured.

The direction we are pursuing is a **USB-C dongle**: phone, PC or laptop on one end, **SMA antenna input** on the other, and DRM30 simply works. We aren't trying to sell you a traditional radio. The dongle handles reception and decoding; the device you already carry provides the interface and audio output. With compatible USB audio support and routing, your phone could even send the programme to your home theater or Bluetooth/BLE Audio speakers. An inexpensive dongle lets you try DRM with the phone, speakers and suitable antenna you already own. Fun times. :D

The **Android app is already ready and tested**: [DRM SoftRadio on Google Play](https://play.google.com/store/apps/details?id=com.bunzee.drm). The phone side is part of the working system too. You need a compatible phone with USB host/audio support, a suitable antenna, and a receivable DRM30 broadcast.

For implementation details, see [AM DRM (DRM30) decoding under 5 dollars]({{< ref "/posts/am-drm-drm30-decoding-under-5-dollars.md" >}}) and [AM DRM (DRM30) decoding under 10 dollars]({{< ref "/posts/am-drm-drm30-decoding-under-10-dollars.md" >}}).

Get interested. Find the easiest solution. Add constraints. **Simplify, simplify, and simplify more.** Arrive at an agreeable solution, publish it, and let someone else build on it.

**Each prototype earns the next constraint.**

Side note: *IEEE Transactions on Broadcasting* would have been the perfect home for a concluding paper on our DRM journey. In September 2003, the same journal published Frank Hofmann, Christian Hansen and Wolfgang Schäfer's ["Digital Radio Mondiale (DRM) Digital Sound Broadcasting in the AM Bands"](https://doi.org/10.1109/TBC.2003.818718), which laid out the DRM system for longwave, medium wave and shortwave. A MicroDRM paper there would have brought our receiver work full circle by showing how far the hardware could be simplified: on medium wave, an ordinary microcontroller can sample the signal and decode it all the way to audio.

As practising researchers and engineers, we publish our work so people can use it. We want students, radio hobbyists and engineers to be able to read the design, reproduce the results and build on what we've learned. IEEE's subscription route puts the published paper behind a paywall, which makes it harder to reach readers without institutional access. IEEE lists a **US$2,800 article processing charge** for open access in this journal for 2026 submissions. Its published hybrid-journal rate for 2027 submissions is **US$2,995**, before applicable taxes. Paying that much to make the paper freely readable doesn't make sense for a project about making DRM reception affordable. Here, anyone can read the write-up, get the code and follow the build instructions. [IEEE's 2026 journal fee schedule](https://journals.ieeeauthorcenter.ieee.org/wp-content/uploads/sites/7/IEEE-Article-Processing-Charges-List.pdf#page=2) · [IEEE's 2027 rates](https://open.ieee.org/for-authors/article-processing-charges/#ieee-article-processing-charges-for-2027)
