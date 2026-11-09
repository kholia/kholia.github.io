---
title: "Cost-effective BPSK signal generation in microwave bands"
date: 2026-12-29
tags:
- BPSK
- Microwave
- Signal Generator
- SDR
- RF Hacking
- Amateur Radio
- Ismo
---

A modest DAC and a low-IF upconverter could make a useful microwave BPSK
source, including **multiple independent carriers from one DAC**. Here is a
proposed architecture centered on a 45 MHz IF.

```text
Independent data streams → pulse shaping + digital IF carriers → sum
  → MS9714 DAC → LC reconstruction filter → MAX2671 → RF BPF → PA → output filter
                                               ↑
                                           ADF4351 LO
```

The idea of using a non-IQ mixer comes from Ismo (OH2FTG).

The [MS9714](https://cdn.promelec.ru/upload/items/2023/10/16/MS9708.pdf) is a
14-bit, 125 MSPS DAC. An FPGA can generate independent BPSK signals at different
offsets around 45 MHz, add them digitally, and feed the composite waveform to
the DAC. Each carrier gets its own data and symbol timing. Scale the sum to
avoid clipping; more carriers share the available DAC headroom.

**45 MHz IF + discrete LC reconstruction filter is a sensible baseline for this design.**
At 125 MSPS, a 2 MHz composite occupies 44–46 MHz, comfortably below the
62.5 MHz Nyquist limit; its nearest DAC image lies at 79–81 MHz. An LC low-pass
filter can pass the wanted band and suppress that image. An **LC band-pass
filter centered on 45 MHz** is another option, adding rejection below the IF.
Keep its passband wide and flat enough for the complete composite signal.
Choose the filter order and band edges from the required rejection,
source/load impedances, and component tolerances. A suitable SAW band-pass
remains an option if available. Pulse
shaping controls each carrier's sidelobes and helps adjacent carriers coexist.

The **MAX2671EUT active mixer** translates the entire composite to microwave
frequencies. Its specified IF range is 40–500 MHz, with RF operation up to
2.5 GHz; the [datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/max2660-max2673.pdf)
provides the matching and drive requirements.

For example, an [ADF4351](https://www.analog.com/en/products/adf4351.html) LO at
2355 MHz translates the 45 MHz center to **2400 MHz**. The unwanted copy is
centered at 2310 MHz. The RF band-pass filter must reject that copy and LO
leakage while passing every wanted carrier. The IF reconstruction filter cannot remove
products created by the mixer.

For GNSS L1 filtering, the **TST (Tai-Saw) TA1575IG** is worth a look:
a 1575.42 MHz SAW filter in a 3 × 3 mm package, with a 2.4 MHz passband
and 2 dB maximum insertion loss across 1574.22–1576.62 MHz. See the
[datasheet](https://static.chipdip.ru/lib/526/DOC042526192.pdf) and
[LCSC listing, C498206](https://www.lcsc.com/product-detail/C498206.html).
Its narrow passband suits GPS L1 C/A applications; check bandwidth needs for
other GNSS signals.

Use a **10 MHz OCXO or GPSDO** as the common reference for the LO synthesizer
and a low-jitter DAC clock synthesizer. Referencing both keeps IF and LO drift
under control. Frequency accuracy still needs a separate phase-noise and spur
budget.

The **INNOTION YG602020** is another useful candidate for RF gain or a lower-power
output stage. Its [datasheet](https://www.qualsky.com/upfile/pro_pdf/youyuan/zengyimokuai/innotionyg602020datasheet_wzk5.pdf)
specifies 50 MHz–4 GHz coverage, a SOT-89 package, and typical 5 V / 72 mA bias.
At 2.45 GHz, typical gain is 15.4 dB and output P1dB is 21 dBm (about 126 mW).
It could also drive a larger PA, with attenuation as needed to set the drive level.

For a nominal **1 W output stage**, the **INNOTION YP3630W** is a candidate:
its [datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20251009/883445DEA7F43AE1B7404D5B9C056316.pdf)
lists 1.4–3.5 GHz operation with frequency-specific matching. Multiple BPSK
carriers produce a varying composite envelope, so allow PA backoff for peaks
and intermodulation. **1 W is a device-class target, not guaranteed clean
average multicarrier output.** Validate spectrum, output power, and thermals
on the bench.
