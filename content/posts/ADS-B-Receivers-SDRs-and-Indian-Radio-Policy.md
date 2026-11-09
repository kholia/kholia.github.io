---
title: "Receiving the Sky: ADS-B, SDRs, and India's Radio Policy Dilemma"
date: 2026-12-30
description: "Tracking flights locally is one thing. Streaming live domestic airspace to FR24 and global aggregators in troubling times is another. Two RTI replies expose why both sides of India's radio debate need a reality check."
draft: false
tags:
- ADS-B
- SDR
- Policy
- Commentary
- RF
- Aviation
- Security
- India
---

For a change from circuits and firmware, this is a policy piece.

Two documents recently circulated on Reddit: a DGCA letter to the Wireless
Planning and Coordination (WPC) Wing on public ADS-B receivers, and a WPC RTI
reply on receive-only Software Defined Radios (SDRs) and 1090 MHz reception.

Together, they expose a mess that neither side wants to confront honestly.
Regulators are reaching for blanket possession restrictions on passive radio
receivers. Hobbyists are dismissing real national security risks as mere
bureaucratic paranoia.

Both sides are wrong where it counts. Let's split the problem wide open.

**A note upfront before anyone quote-mines this:** This is an engineering and
national-security trade-off, not fodder for partisan point-scoring. Detractors
and ideological commentators with no RF or security background will be tempted
to strip one half of this piece out of context: either waving the critique of
WPC/DGCA around as cheap anti-state outrage while pretending national security
is a myth, or waving the critique of live FR24 feeds around to justify banning
every student's ₹2,000 SDR. Both readings are lazy and dishonest. If you cannot
hold two technical facts in your head at the same time - that live external
airspace feeds carry real security risks, *and* that blanket bans on passive
receivers cripple our own engineering base - this article is not for you.

## What the two documents say

The first document is a DGCA letter (`DGCA-21020(14)/1/2018-ANS`, dated 19 June
2025, received by WPC on 26 June 2025), copied to AAI, WPC's Mumbai office, and
Customs at Mumbai's Airport Special Cargo Commissionerate.

[![DGCA letter dated 19 June 2025 on possession and use of ground-based ADS-B receivers by the general public](/images/RTI-ADSB-Reddit-1.jpeg)](/images/RTI-ADSB-Reddit-1.jpeg)

*DGCA comments to WPC Wing on ground-based ADS-B receivers (click to view full size). Image borrowed from Reddit.*

DGCA's stance is blunt:

1. An ADS-B receiver is a restricted ("Negative") item in the DGFT list under
   **Radar apparatus**.
2. It receives secondary radar signals on **1090 MHz** broadcast by
   ADS-B-equipped aircraft.
3. **AAI** is the only authorized user of ground-based ADS-B receivers for
   surveillance and air traffic control in India.
4. DGCA does not issue clearances to individuals; it only issues NOCs to AAI.

The second document is a WPC Wing RTI reply covering receive-only USB SDRs and
1090 MHz ADS-B receivers.

[![RTI reply from WPC Wing citing the Telecommunications Act, 2023 and the Radio Equipment Possession Authorisation Rules, 2026](/images/RTI-ADSB-Reddit-2.jpeg)](/images/RTI-ADSB-Reddit-2.jpeg)

*WPC Wing RTI replies on receive-only SDRs and 1090 MHz ADS-B receivers (click to view full size). Image borrowed from Reddit.*

Three points jump off the page:

- **Regulated by default:** Citing Section 3(1)(c) of the [Telecommunications
  Act, 2023](https://www.indiacode.nic.in/) and the **Telecommunications (Radio
  Equipment Possession Authorisation) Rules, 2026** (G.S.R. 592(E), notified 8
  July 2026), WPC states that *"possession of radio equipment is regulated
  unless specifically exempted"* - even for personal, receive-only USB SDRs.
- **No legal path for individuals:** On 1090 MHz ADS-B receivers, WPC repeats
  DGCA's AAI-only line. Individuals get no clearance.
- **The glaring contradiction (Question 4):** Asked for copies of any licence,
  permission, or NOC granted to **Flightradar24 AB** (or any entity acting for
  it in India) to install or operate 1090 MHz receivers, WPC replies: *"No
  information available with this CPIO."*

Read that again. On paper, individual ADS-B receivers are banned and WPC has no
record of approving Flightradar24. In reality, Flightradar24, FlightAware,
ADS-B Exchange, and adsb.lol carry dense, near-real-time coverage of Indian
airspace fed by thousands of ground receivers inside India.

That gap between written law and street reality is the worst possible place to
be.

## To hobbyists: local tracking is fine; feeding live aggregators is not

I am not writing this from the sidelines. I built my own standalone 1090 MHz
receiver - MLAT included - for under US$25 and 1 W ([ADS-B decoding under 1W
and US$25]({{< relref "Sub-1W-ADS-B-Receiver.md" >}})). Receiving 1090 MHz on
your desk to learn RF or track local flights is fine. Piping near-real-time
domestic air traffic straight to **Flightradar24 (FR24)** and other global
aggregators and data collectors is a completely different act - especially in
troubling times.

Hobbyists love to say *"combat jets turn off their transponders anyway."* That
is naive. Open-source intelligence (OSINT) does not need a fighter jet to squawk
ADS-B:

- **Support fleets still fly in civil airspace.** Heavy airlifters, tankers,
  maritime patrol aircraft, VIP transports, and chartered logistics flights
  routinely broadcast Mode-S or ADS-B in shared corridors.
- **Airspace patterns betray intent.** Sudden civil diversions, unusual
  airfield tempo, holding patterns, and logistics surges around forward bases
  telegraph operational moves hours or days early.
- **Ground feeders expose what satellites miss.** Space-based ADS-B does not
  negate ground-feeder risk. Volunteer ground stations capture low-altitude
  tracks, helicopter corridors, terminal approaches, and taxiway movement. Worse,
  synchronized ground feeders enable **multilateration (MLAT)** - locating
  aircraft that are *not* broadcasting ADS-B position at all.

And connect this directly to electronic warfare. As I wrote in [A ₹17,000 Lie:
Thoughts on 'GPS' Security]({{< relref "Thoughts-on-GPS-Security.md" >}}),
**ADS-B cuts both ways**:

- **It can cue attacks.** Unauthenticated live ADS-B streams give any hostile
  party aircraft identity, altitude, heading, and timing in real time - coarse
  enough to cue corridor-level GNSS jamming or spoofing without expensive
  sensors of their own.
- **It gives attackers a free scoreboard.** Public ADS-B feeds carry navigation
  integrity flags (NIC/NACp) alongside reported positions. When tracks jump or
  degrade on a live public map, volunteer feeders have handed an adversary
  instant confirmation that their GPS jammer or spoofer is working.

Yes, if an attacker can already run a GPS spoofer from inside Indian territory,
they can trivially run a local ADS-B receiver too. That misses the point. A
single covert receiver only sees its own radio horizon. We do not have to gift
hostile actors an always-on, always-listening, nationwide, wide-coverage
real-time map - complete with multi-station MLAT - that they never had to
deploy, power, or hide. There is no reason to hand them a ready-made cake.

Nobody wires up a Raspberry Pi and a ₹2,000 dongle intending to assist a hostile
actor. Most feeders think they are being helpful to the aviation community, or
they simply want a free FR24 Business subscription. In intelligence terms,
though, that is the thin line between a well-meaning **helpful idiot** and an
adversary's **useful idiot** - someone who deploys, powers, and maintains a
24/7 collection node out of enthusiasm while insisting it is just an innocent
hobby. When it comes to national security, ignorance is not bliss: not knowing
how OSINT, MLAT, or EW cueing works does not change what an adversary can pull
out of your feed.

In a tense security environment, handing foreign collectors and open public APIs
a continuous, low-latency, ground-level picture of internal air traffic has real
consequences. Hobbyists must own that fact instead of hiding behind "it's
unencrypted, so it's harmless."

## To policymakers: banning passive receivers cuts the wrong way

Now flip the coin. If hobbyists are too casual about live data exfiltration,
regulators are wildly off-target in trying to solve it by restricting passive
radio hardware.

### ADS-B is also a defensive sensor

The exact same ADS-B telemetry is how independent researchers, airlines, and
monitoring tools like [GPSJam](https://gpsjam.org/) and [Flightradar24's GPS
jamming map](https://www.flightradar24.com/data/gps-jamming) detect GNSS jamming
and spoofing in real time. Because an aircraft's ADS-B position comes from its
onboard GNSS receiver, interference shows up publicly in three ways: impossible
track jumps or zig-zags, mass drops in Navigation Integrity Category (`NIC`) and
accuracy (`NACp`), and mismatches between an aircraft's claimed ADS-B position
and its GPS-independent MLAT fix.

[![Flightradar24 screenshot of Air India AIC349 descending toward Chennai over the Bay of Bengal with a jagged track](/images/Spoofing-ADSB-Feedback-1.png)](/images/Spoofing-ADSB-Feedback-1.png)

*A jagged approach track offshore east of Chennai on Flightradar24 (click to view full size). Image borrowed from Reddit. Note: a cropped mobile view alone cannot separate direct GNSS spoofing from an offshore MLAT fallback with poor over-water receiver geometry; confirming spoofing requires checking the data source (`ADS-B` vs `MLAT`), `NIC`/`NACp` drops, and neighbouring aircraft.*

As documented in [A ₹17,000 Lie: Thoughts on 'GPS'
Security]({{< relref "Thoughts-on-GPS-Security.md" >}}), Delhi FIR, Chennai,
and northern border corridors have repeatedly shown up as GNSS interference
hotspots. Blinding civilian observers does not stop interference; it only hides
it longer - while reminding us that the same screen can act as both a defensive
detector and an attacker's feedback loop.

### You cannot build counter-EW without RF engineers

RF jamming and spoofing are now cheap. Defences have to become just as cheap
and widely understood.

India will not produce the next generation of RF engineers, avionics security
researchers, and counter-EW builders from textbook slides alone. Engineers learn
by putting a ₹2,000 SDR on a bench, decoding real signals, seeing how fragile
unauthenticated protocols are, and building countermeasures.

Hardware bans do not even make technical sense here. You do not need exotic
"radar apparatus" to receive 1090 MHz: a commodity USB TV-tuner dongle does it,
and as my own [under-US$25, sub-1W ADS-B build]({{< relref "Sub-1W-ADS-B-Receiver.md" >}})
and [VFM ADS-B Receiver]({{< relref "VFM-ADS-B-Receiver.md" >}}) show, a
working 1090 MHz receiver - even one capable of MLAT - can be put together from
an off-the-shelf LoRa module or discrete diodes and a microcontroller.

Ask who blanket possession rules and customs seizures actually stop:

- **Stopped:** Law-abiding Indian students, university labs, amateur radio
  operators, and domestic defensive researchers.
- **Untouched:** Hostile intelligence services and bad actors, who neither
  declare SDRs at Mumbai Customs nor apply for WPC forms.

Disarming your own future defenders while leaving adversaries untouched is bad
security policy.

### Thought-policing curiosity is a slippery slope

A receive-only USB SDR emits zero RF power. It is a spectrum oscilloscope. People
use it for weather satellites, DRM radio, APRS, EMI debugging, and DSP learning.

Treating mere possession of a passive receiver as regulated or suspect unless
explicitly whitelisted inches toward **policing technical curiosity** - treating
engineers and hobbyists as guilty of thought-crime for owning general-purpose
test gear.

India already walked away from that reflex forty years ago. Under the colonial
Indian Telegraph Act (1885) and Indian Wireless Telegraphy Act (1933), owning an
ordinary household radio required a **Broadcast Receiver Licence** from the Post
Office, an annual fee, and inspections by Wireless Inspectors. India rightly
abolished domestic radio and TV licences in **March 1985** (*Radio, Television
and Video Cassette Recorder Sets (Exemption from Licensing Requirements) Rules,
1985*).

In 2026, putting passive receive-only SDRs back under a default-prohibition
shadow feels like regressing to the Broadcast Receiver Licence era. We cannot go
backward.

## Split the problem properly

The whole mess exists because four completely different activities are jammed
into one legal bucket:

| Activity | Transmits RF? | Leaks live airspace externally? | Verdict |
| :--- | :--- | :--- | :--- |
| **1. Local passive RX & R&D** (desk SDR, no external feed) | No | No | Should be explicitly legal and exempt |
| **2. Live feeding to FR24 / global aggregators** (real-time ADS-B & MLAT) | No | **Yes (high risk)** | Real security issue; needs direct rules, not denial |
| **3. Active RF TX / jamming / spoofing** (1090 MHz, GNSS, airband) | **Yes** | N/A | Direct safety hazard; must stay strictly illegal |
| **4. Operational ATC surveillance** | Ground infra | Regulated | Rightly exclusive to AAI and DGCA |

Look how cleanly that breaks the deadlock:

- **Nobody defends Rows 3 and 4.** Unlicensed transmission, spoofing, and
  unofficial ATC are obviously out of bounds.
- **The state's legitimate concern is Row 2 - yet the law swings its hammer at
  Row 1**, while quietly failing to enforce Row 2 anyway.

And do not buy the excuse that the state *has* to ban passive hardware (Row 1)
because it cannot enforce rules on live feeds (Row 2). The exact opposite is
true. An offline desk SDR emits nothing on the air and nothing on the wire. A
live aggregator feeder, by contrast, leaves a loud, unmistakable network
footprint round the clock. Most stock Raspberry Pi feeder setups use plain
system DNS, meaning **ISPs can easily trace DNS queries** straight to FR24's
feed domains and the small handful of other known aggregator endpoints to see
exactly who is feeding them. Even if someone switches to encrypted DNS
(DoH/DoT), destination IP addresses, TLS SNI, recognizable feed ports, and
continuous 24/7 upload flows to those same collector servers still stand out in
ISP logs - and very few casual feeders run a VPN (not least because MLAT is
sensitive to VPN latency and jitter).

That cuts both ways. Policymakers have no technical excuse for attacking Row 1
when Row 2 is far easier to spot and regulate at the network layer. And
hobbyists feeding from home broadband are fooling themselves if they think
nobody knows: if enforcement ever shifts from dormant paper bans to active
crackdowns during a crisis, domestic feeders are trivial to identify.

## What needs to happen

Stop pretending this tension does not exist, and fix the right layer:

1. **Explicitly exempt passive, receive-only SDRs and RF test receivers** for
   personal, academic, amateur-radio, and R&D use under the Telecommunications
   Act, 2023. Stop seizing ₹2,000 USB receivers as "radar apparatus."
2. **Regulate live external airspace redistribution directly.** If streaming
   real-time domestic ADS-B and MLAT data to FR24 and other collectors is a
   national security problem - and in troubling times, it is - write clear,
   targeted rules for *redistribution*: feed delays, a ban on external MLAT
   sharing, geofencing around sensitive airfields, or emergency blackout
   directives during crises.
3. **Protect defensive research.** Give universities, licensed radio amateurs
   (ASOC holders), and independent RF engineers a clear, frictionless path to
   study aviation RF security and GNSS interference detection without fearing a
   legal ambush.
4. **End the grey zone.** Strict paper bans paired with selective enforcement
   and silent tolerance of foreign tracking networks give us the worst of both
   worlds: unaddressed operational security leaks *and* a chilled domestic
   engineering base.

## Bottom line

Tracking flights locally as a hobby or learning RF on a bench should not make
anyone a suspect. Streaming real-time, ground-level Indian airspace telemetry
to FR24 and global collectors during troubling times is not a harmless hobby
either.

Name both problems plainly, separate passive reception from live external data
collection, and build rules that protect India's skies without taking Indian
radio policy back to 1984.

## Related reading & references

- [A ₹17,000 Lie: Thoughts on 'GPS' Security]({{< relref "Thoughts-on-GPS-Security.md" >}})
- [ADS-B decoding under 1W and US$25]({{< relref "Sub-1W-ADS-B-Receiver.md" >}})
- [A VFM ADS-B Receiver]({{< relref "VFM-ADS-B-Receiver.md" >}})
- [The Telecommunications Act, 2023 (India Code)](https://www.indiacode.nic.in/)
- [Department of Telecommunications - eServices / Authorisation Portal](https://eservices.dot.gov.in/)
- [Flightradar24 GPS Jamming and Interference Map](https://www.flightradar24.com/data/gps-jamming)
- [GPSJam - Daily GPS Interference Maps](https://gpsjam.org/)
