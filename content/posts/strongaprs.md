---
title: StrongAPRS - Same Signal, More Gets Through
date: 2026-12-21
description: A proposal to recover more APRS messages by adding forward error correction (FEC) within the existing AX.25 frame.
draft: false
tags:
- APRS
- AX.25
- Amateur Radio
- StrongAPRS
- Coding Theory
---

A single flipped bit can make a readable APRS message disappear. The receiver detects the error, drops the frame, and leaves the operator with silence. StrongAPRS asks a simple question: how many of those messages could we save without replacing a single radio?

Keep Bell 202 and the existing AX.25 framing. For APRS text messages, append a marked, printable forward error correction (FEC) suffix inside the information field. Put it right before the standard AX.25 frame check sequence (FCS), which covers the suffix too.

```text
+------+--------------+-------------------+--------------+------+------+
| Flag | AX.25 header | APRS message text | FEC suffix   | FCS  | Flag |
+------+--------------+-------------------+--------------+------+------+
                      |<----- AX.25 information field -->|
```

A legacy receiver can still accept a clean frame and display the message, with the suffix visible as extra text. A StrongAPRS receiver can keep a frame that fails its FCS check, use the parity to repair damaged bits, and check the FCS again before delivering the message.

Plan: Start with short and long parity options. Try LDPC and turbo codes on the same recordings, then measure **how many more messages get through and how much extra airtime they cost**.

APRS already has the radios, the network, and the operators. StrongAPRS gives that network a way to get more messages through on the hardware already in the field.

Update: Heh - FX.25 already does this!

```
% echo -n 'VU3CER>WORLD:Hello, world!' | gen_packets -X 1 -o strongaprs.wav -r 48000 -
Output file set to strongaprs.wav
Audio sample rate set to 48000 samples / second.
Reading from stdin ...
VU3CER>WORLD:Hello, world!

% atest strongaprs.wav
48000 samples per second.  16 bits per sample.  1 audio channels.
80682 audio bytes in file.  Duration = 0.8 seconds.
Fix Bits level = 0
Channel 0: 1200 baud, AFSK 1200 & 2200 Hz, A, 48000 sample rate, Tx AX.25.

DECODED[1] 0:00.835 VU3CER audio level = 50(14/14)   FX.25  0
[0] VU3CER>WORLD:Hello, world!

1 from strongaprs.wav
1 packets decoded in 0.048 seconds.  17.6 x realtime
```

Enabling `FX.25 transmit` in Direwolf configuration file:

```
CHANNEL 0
# ... other channel settings ...
FX25TX 1
```

OR

```bash
direwolf -X 1 -c /path/to/direwolf.conf
```

Note: FX.25 receive is always on - you don't need to enable anything to decode it.

APRS tips and notes:

1. On the `Baofeng UV-5R Mini` set `Squelch` to 0.

2. Keep the `Bandwidth` to `Narrow`.

3. Pune's (PNQ) APRS frequency is 144.630 MHz.
