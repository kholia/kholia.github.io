---
title: "A ₹17,000 Lie: Thoughts on 'GPS' Security"
date: 2026-12-25
draft: false
tags:
- GNSS
- GPS
- NavIC
- OSNMA
- Security
- Spoofing
- RF
- EW
- Counter-EW
---

A curious high-school student - or a dropout with spare time and a soldering
iron - could pull off a GPS spoofing attack. The parts are commodity, the
physics is high-school level, and the entry price is around **₹17,000**.

That is the uncomfortable thing about GPS security: it is no longer a
nation-state-only problem. *The Times of India* explained how GPS spoofing
disrupted flights around Delhi, and Shieldworkz looked at the coordinated
incidents reported at several Indian airports. The details differ, but the
point is the same: satellite navigation has become cheap to lie to, and a
receiver's own confidence flag is not enough. This is not a how-to; it is a
look at why the defence has to become just as cheap.

![Teleportation exists!?](/images/Teleportation-1.jpg)

## The cost asymmetry

A basic spoofing setup can be assembled for roughly **₹17,000**. Using
techniques already common in aviation, GPS can be denied over a very large
geographical area for **under ₹1 lakh**.

That is not an argument for alarm. It is an argument for proportionate
defence. Interference is getting cheaper relative to the systems that depend
on it, so resilience has to be cheap too.

## From Kargil to NavIC

In the 1999 Kargil War, Indian forces had to pin down positions on steep,
high-altitude ridgelines along the Line of Control. India reportedly asked the
United States for access to its military-grade GPS service and was turned down.
The request and refusal are [reported in accounts of India's space
policy](https://www.swp-berlin.org/en/publication/indias-space-policy), and
[MP-IDSA found no official confirmation in the public
record](https://idsa.in/askanexpert/bhumish-khudkhudia-asked-is-it-true-that-the-united-states-had-denied-gps-to-india-during-the-kargil-war-did-the-denial-lead-to-the-development-of-irnss-by-isro).

Civilian GPS still worked over Kargil. At the time, the US deliberately degraded
its accuracy worldwide under [Selective
Availability](https://www.gps.gov/selective-availability), a policy it ended in
May 2000. B. S. Dhanoa, who commanded an Indian Air Force squadron during the
war, [recalled another source of
error](https://indianexpress.com/article/explained/explained-history/operation-safed-sagar-netflix-dhanoa-real-story-pakistan-kargil-10828563/):
the Army's maps used the Indian Everest datum, while handheld GPS sets used
WGS 84. Crews had to reconcile the two to put a reported position in the right
place. Dhanoa attributed the errors to those limitations and doubted that the
US had deliberately manipulated GPS over the conflict zone.

Export controls shaped the receivers, too. Many commercial GPS receivers
enforce thresholds of 18,000 metres (roughly 60,000 feet) and 1,000 knots
(about 1,850 km/h or 515 m/s). These are commonly called COCOM limits, after
the Coordinating Committee for Multilateral Export Controls. The idea was to
keep off-the-shelf receivers from being repurposed for intercontinental
ballistic missile guidance. The limits are enforced by the receiver while
the satellites continue broadcasting. [FAA assessment of GPS receiver
limits](https://www.faa.gov/sites/faa.gov/files/uas/advanced_operations/upper_class_etm/ETM_NAV_Existing_Capabilities_Assessment.pdf#page=29).

Kargil sharpened the case for a navigation service India could operate itself.
ISRO launched the first satellite of the Indian Regional Navigation Satellite
System (IRNSS) in July 2013. The system, now called NavIC, was designed to
serve India and extend roughly 1,500 km beyond its borders. Running the
constellation gives India control over the service. Receivers still need a way
to verify the data they get from it.

## Authentication: OSNMA and NavIC NMA

Both Galileo and NavIC now point in the same direction: authenticate the
navigation message instead of hoping the receiver notices something is wrong.

Galileo's **Open Service Navigation Message Authentication (OSNMA)** is the
more mature option. It is broadcast in the E1-B I/NAV signal, uses delayed key
disclosure, and lets a receiver verify that the navigation data it is using is
authentic and fresh. There is no new satellite, no subscription, and no
per-device service fee. The marginal cost is the receiver: OSNMA-capable GNSS
modules are now in the region of **₹4,500**, so the same authentication can be
deployed from a single device to a large extended network without recurring
cost.

This is no longer exotic hardware. Quectel's **LC29H (AA)**, for example, is a
dual-band L1+L5, multi-constellation module that lists optional Galileo OSNMA
support, has a dedicated OSNMA application note, and also integrates AIC and
jamming detection. It is a commodity part rather than a lab instrument: module
pricing is in the single-digit euro range, and breakout boards sell for a few
thousand rupees. The useful lesson is not that one module "solves" spoofing,
but that authenticated navigation has reached hobbyist prices - and its
OSNMA status and jamming flags are exactly the kind of inputs an MCU should
consume, rather than blindly trust.

**NavIC NMA** (Navigation Message Authentication) is ISRO's home-grown
counterpart. ISRO selected a TESLA-based scheme for NavIC's Standard
Positioning Service. Authentication data is
carried in secondary subframes, with over-the-air root key distribution. In
the scheme described by ISRO, a 128-bit key chain is derived from truncated
SHA-256 and each message carries a 32-bit truncated HMAC-SHA-256 tag; a
220-bit payload is carried in secondary message identifier 51 on the L5, S
and L1 signals. It is designed to fit the existing message structure and to
work with both first- and second-generation NavIC satellites. An earlier
design had a key-disclosure delay of around 96 seconds, which is a useful
reminder that authentication is not an instantaneous veto.

For Indian receivers, NavIC provides a navigation solution from a separately
operated constellation to cross-check against GPS or Galileo. NavIC NMA is
still less mature than OSNMA, but it is aimed at the same problem.

What both schemes share is a boundary. They authenticate the *navigation
data* - ephemeris, clock and similar fields - rather than the ranging signal
itself. Neither stops jamming. Both involve delayed verification and depend on
receiver support and key management. Authentication raises the cost of a
naive spoof, but it does not make spoofing impossible.

That is not merely a theoretical caveat. A 2025 arXiv paper by Wang et al.,
*Practical Spoofing Attacks on Galileo Open Service Navigation Message
Authentication* (arXiv:2501.09246v1), identifies two weaknesses -
artificially manipulated time synchronization (ATS) and interruptible message
authentication (IMA) - and demonstrates replay and forgery attacks that pass
OSNMA on commercial hardware under specific conditions. The details matter,
but the takeaway is simple: even authenticated data is only as strong as the
receiver's assumptions about time and message continuity.

There is also a blunter route. An attacker who does not care about elegance
can jam the authenticated signal, or spoof non-OSNMA messages at high power,
and let the receiver fall back to a constellation or service that is not
authenticated. Many receivers treat OSNMA as optional; if it is not required
for a fix, it is not much of a defence. The scale is modest: a 30×30 km
footprint fits inside the horizon of a 50–100 m mast (or any airborne
platform), and as little as 5 W EIRP is enough to be heard across a good
extent of it in clear sky; comfortable outdoor spoofing is nearer 10–100 W
EIRP, with robust jamming at 100 W–1 kW EIRP. This is the GNSS version of SSL
stripping: the attacker does not break the lock, they make sure it is never
used. The lesson is that optional authentication is only a suggestion; a
receiver must refuse the downgrade.

## Diversity reception

Diversity is the practical complement. A ground spoofer is usually one
transmitter pretending to be a constellation, which tends to leave
inconsistencies:

- **Spatial diversity:** two antennas or two receivers on a known baseline
  should agree with each other. A single spoofing source arrives from one
  direction; genuine satellites do not.
- **Frequency diversity:** L1/E1 and L5/E5 are harder to spoof coherently
  together than one band alone.
- **Constellation diversity:** GPS, Galileo, GLONASS, BeiDou and NavIC should
  agree on position and time. A lie in one becomes visible against the others.
- **Receiver diversity:** different chipsets or firmware reduce the chance of a
  common-mode failure.

A second ₹4,500 receiver and antenna is far cheaper than hardening one
receiver alone, and it gives the system something to compare rather than
simply something to trust. Diversity does not prevent interference, but it
detects and helps localise it, and it raises the attacker's cost. Field tests
back this up: u-blox's fascinating [account of Jammertest
2022](https://www.u-blox.com/en/blogs/insights/gnss-gps-jamming-spoofing)
shows multi-frequency receivers holding on via L2 while L1 was jammed, with
dead reckoning covering gaps when a single-frequency receiver lost lock.

The threat is not confined to airports. Sathaye et al.'s USENIX Security 2022
paper, [An Experimental Study of GPS Spoofing and Takeover Attacks on
UAVs](https://www.usenix.org/conference/usenixsecurity22/presentation/sathaye),
showed that commercial DJI and Autel drones could be manipulated through GPS
spoofing alone, though complete takeover required careful real-time control.
Cross-checking against other sensors is part of what makes that harder.

ADS-B is the same story in another form. The public feed is unauthenticated and
can be used to cue interference against a specific aircraft, but it is a coarse
pointer rather than a precision guidance system: beam footprint, feed latency,
aircraft speed and antenna placement all get in the way. More importantly, the
same data is what defenders use to spot anomalies. ADS-B cuts both ways.

## Let the MCU make the call

The GNSS hardware should supply evidence, not the final verdict. Chip-level
jamming flags, RAIM and signal-strength heuristics are useful inputs, but they
see only one receiver's narrow view and can be mistaken or gamed.

The more robust architecture is to pass the raw NMEA stream - GGA, RMC, GSA,
GSV, VTG, ZDA - to an MCU or application processor that has a much wider
context. That processor can cross-check:

- position, speed and altitude against IMU, barometer, odometry and map data;
- reported DOP and satellite count against expected geometry;
- GSV signal-strength patterns for an unusually clean single source;
- time and constellation consistency across receivers;
- OSNMA or NavIC NMA authentication status per satellite;
- disagreement between two antennas or receivers;
- other navigation aids such as VOR/DME, ILS, radar or ADS-B.

Where the receiver can also expose raw observables (UBX/RTCM), give those to
the processor too. NMEA is a practical baseline, but it is already a solved
output and should be treated as evidence rather than gospel.

The result can be a trust score rather than a binary flag, followed by fallback
to dead reckoning, conventional aids, or conservative operating procedures.
The processor can also log the sequence of events and support prompt reporting,
which is increasingly expected after an incident.

None of this has to stay local. The pioneering public tracking work by
[@giammaiot2](https://x.com/giammaiot2) is a good example of what shared
evidence can look like: aircraft-derived and reference-station data turned
into an ongoing global picture of GNSS jamming and spoofing. One receiver with
context is useful; a network of them is better.

## A sensible stack

1. Multi-constellation, dual-band GNSS with OSNMA enabled - for example, a
   Quectel LC29H (AA).
2. NavIC NMA support where available, especially for Indian deployments.
3. A second antenna or receiver where cost and space allow.
4. An MCU/processor that ingests raw NMEA, authentication status and other
   sensors.
5. A fusion and consistency layer that treats diversity as evidence.
6. Logging, rapid reporting, and shared anomaly data across the network.

Navigation security is not a single product. It is a layered design: OSNMA at
around ₹4,500 raises the floor, NavIC NMA extends the same idea with an
independent regional constellation, diversity raises the ceiling, and moving
the decision to a processor with broader context makes cheap interference much
less useful. None of those steps is expensive; together, they are a measured
response to a changing cost curve.

## Next steps

The Quectel LC29H (AA) is proving hard to source, so the next step is to use
GNSS-SDR to capture and work with OSNMA data directly. A software-defined
receiver should make the authentication flow easier to inspect and experiment
with.

Quectel L89:

```
Galileo | $GAGSV, 1 page(s) | 4 SV(s) shown, 4 in source sequence | signal ID 7 | E1 (1575.42 MHz nominal)
  Last GSA: 3D fix | PDOP 1.96, HDOP 1.0, VDOP 1.69
  SV 33 | C/N0 27 dB-Hz | elevation 70° | azimuth 257° true | used in last GSA fix: yes
  SV 23 | C/N0 36 dB-Hz | elevation 69° | azimuth 17° true | used in last GSA fix: yes
  SV 21 | C/N0 36 dB-Hz | elevation 40° | azimuth 116° true | used in last GSA fix: yes
  SV 31 | C/N0 21 dB-Hz | elevation 26° | azimuth 326° true | used in last GSA fix: no
Galileo | $GAGSV, 1 page(s) | 4 SV(s) shown, 4 in source sequence | signal ID 7 | E1 (1575.42 MHz nominal)
  Last GSA: 3D fix | PDOP 1.96, HDOP 1.0, VDOP 1.69
  SV 33 | C/N0 27 dB-Hz | elevation 70° | azimuth 257° true | used in last GSA fix: yes
  SV 23 | C/N0 36 dB-Hz | elevation 69° | azimuth 17° true | used in last GSA fix: yes
  SV 21 | C/N0 36 dB-Hz | elevation 40° | azimuth 116° true | used in last GSA fix: yes
  SV 31 | C/N0 21 dB-Hz | elevation 26° | azimuth 326° true | used in last GSA fix: no
Galileo: 33 matching GSV sentences, 30 complete sequences, 5 distinct SV IDs.
```

```
NavIC (IRNSS) | $GIGSV, 2 page(s) | 6 SV(s) shown, 6 in source sequence | signal ID 1 | L5 (1176.45 MHz nominal)
  Last GSA: 3D fix | PDOP 2.21, HDOP 1.98, VDOP 0.99
  SV 02 | C/N0 30 dB-Hz | elevation 73° | azimuth 288° true | used in last GSA fix: yes
  SV 03 | C/N0 unreported | elevation 60° | azimuth 158° true | used in last GSA fix: no
  SV 05 | C/N0 unreported | elevation 45° | azimuth 108° true | used in last GSA fix: no
  SV 12 | C/N0 34 dB-Hz | elevation 43° | azimuth 104° true | used in last GSA fix: yes
  SV 09 | C/N0 28 dB-Hz | elevation 36° | azimuth 199° true | used in last GSA fix: yes
  SV 10 | C/N0 29 dB-Hz | elevation 24° | azimuth 103° true | used in last GSA fix: yes
```

## Research updates

26-Dec-2026:

We now have Galileo OSNMA working on the common Quectel L89 hardware! Thus bringing down the 
cost of "Authenticated GPS" to 600 to 1000 INR only!

u-Blox ZED-R20P pricing and availability must be a joke - screw u-Blox ;)

```
$ python3 verify_kroot_live.py
public key PKID=2 point=02219204b5ca6c46b623eeed6cdd2cddb1f7d6a7532767e5b8da0de1ebd695fc99
recovered missing block-1 byte: 0x7b
fields: {'NB_DK': 2, 'PKID': 2, 'CIDKR': 1, 'NMACK': 1, 'HF': 0, 'MF': 0, 'KS': 4, 'TS': 9, 'MACLT': 34, 'KROOT_R': 0, 'MO': 0, 'WN_K': 1426, 'TOWH_K': 139, 'ALPHA': 217634099849458}
KROOT (128 bits): 0x8446a4ea5ed831ae38ed66607ba0a38e
DS (512 bits):    0x06ed4136f3f1b51ef53bd1ad40939630e34e5cc7ed2827d9c1c062d4182ea7f614330c7595270faaf11708af5b53bb98c6db53b65106e15f8629e78598ce3c75
padding (88 bits): 0xc0d20c28cdedac1ba8e43c
OSNMAlib DSMKroot.kroot_verification(): True
```

## References

- *The Times of India*: [Explained: What is GPS spoofing and how it disrupted Delhi flights](https://timesofindia.indiatimes.com/city/delhi/explained-what-is-gps-spoofing-and-how-it-disrupted-delhi-flights/articleshow/125121593.cms)
- Shieldworkz: [Deciphering the coordinated GPS spoofing attacks on Indian airports](https://shieldworkz.com/blogs/deciphering-the-coordinated-gps-spoofing-attacks-on-indian-airports)
- [@itsarnavb on X](https://x.com/itsarnavb/status/1856382430715724019)
- Stiftung Wissenschaft und Politik: [India’s Space Policy](https://www.swp-berlin.org/en/publication/indias-space-policy)
- MP-IDSA: [Was India denied GPS access during the Kargil War?](https://idsa.in/askanexpert/bhumish-khudkhudia-asked-is-it-true-that-the-united-states-had-denied-gps-to-india-during-the-kargil-war-did-the-denial-lead-to-the-development-of-irnss-by-isro)
- GPS.gov: [Selective Availability](https://www.gps.gov/selective-availability)
- FAA: [Existing Navigation Capabilities for Upper Class E Traffic Management](https://www.faa.gov/sites/faa.gov/files/uas/advanced_operations/upper_class_etm/ETM_NAV_Existing_Capabilities_Assessment.pdf#page=29)
- *The Indian Express*: [B. S. Dhanoa on GPS during the Kargil War](https://indianexpress.com/article/explained/explained-history/operation-safed-sagar-netflix-dhanoa-real-story-pakistan-kargil-10828563/)
- ISRO: [IRNSS-1A launch](https://www.isro.gov.in/IRNSS_1A.html) and [NavIC coverage and services](https://www.isro.gov.in/SatelliteNavigationServices.html)
- ISRO: [NavIC Messaging Service and Authentication for NavIC SPS - An Update](https://www.unoosa.org/documents/pdf/icg/2021/ICG15/WGS/icg15_wgs_11.pdf)
- Wang et al.: [Practical Spoofing Attacks on Galileo Open Service Navigation Message Authentication](https://arxiv.org/html/2501.09246v1), arXiv:2501.09246v1, 2025
- Quectel: [GNSS LC29H series](https://www.quectel.com/product/gnss-lc29h/)
- GiamMa-based researchers: [@giammaiot2 on X](https://x.com/giammaiot2)
- u-blox: [GNSS/GPS jamming and spoofing tests under actual conditions](https://www.u-blox.com/en/blogs/insights/gnss-gps-jamming-spoofing)
- Sathaye et al.: [An Experimental Study of GPS Spoofing and Takeover Attacks on UAVs](https://www.usenix.org/conference/usenixsecurity22/presentation/sathaye), USENIX Security 2022
- GNSS-SDR: [Open-source GNSS software-defined receiver](https://github.com/gnss-sdr/gnss-sdr)
- https://osnmalib.eu/
- https://www.gsc-europa.eu/support-to-developers/galileo-compatible-devices/receivers-implementing-galileo-osnma
