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
nation-state-only problem. [*The Times of
India*](https://timesofindia.indiatimes.com/city/delhi/explained-what-is-gps-spoofing-and-how-it-disrupted-delhi-flights/articleshow/125121593.cms)
reported how GPS spoofing disrupted flights around Delhi, and
[Shieldworkz](https://shieldworkz.com/blogs/deciphering-the-coordinated-gps-spoofing-attacks-on-indian-airports)
analysed coordinated spoofing incidents reported across several Indian
airports. The details differ, but the point is the same: satellite navigation
has become cheap to lie to, and a receiver's own confidence flag is not enough.
This is not a how-to; it is a look at why the defence has to become just as
cheap.

For the Indian policy and hybrid-warfare framing, see Soumya Awasthi's ORF
Expert Speak, [Securing India's Skies: Countering the Threat of GPS Spoofing
and Hybrid
Warfare](https://www.orfonline.org/expert-speak/securing-india-s-skies-countering-the-threat-of-gps-spoofing-and-hybrid-warfare).
For the official aviation-safety picture, the [ICAO 14th Air Navigation
Conference working paper on GNSS
interference](https://www.icao.int/sites/default/files/Meetings/2024/AN-CONF-14/WP/wp_063_en.pdf)
and the [Airports Authority of India / ICAO APAC analysis of GNSS RFI in
India](https://www.icao.int/sites/default/files/APAC/Meetings/2025/2025%20ICAO%20APAC%20Radio%20Navigation%20Symposium%20%20Radio%20N/6-Addressing%20GNSS%20RFI-Challenges/SP04-GNSS-RFI-in-India-Challenges-Regulations-and-Analysis-thereof.pdf)
are useful primaries; [The Hindu's report on the 465 incidents confirmed in
the Lok
Sabha](https://www.thehindu.com/news/national/several-airlines-operating-aircraft-in-and-around-amritsar-report-gps-interference-government/article69354141.ece)
and the [OPSGROUP GPS Spoofing Workgroup final
report](https://ops.group/dashboard/wp-content/uploads/2024/09/GPS-Spoofing-Final-Report-OPSGROUP-WG-OG24.pdf)
cover the operational and airline-side evidence.

The 2026 numbers sharpen the picture rather than changing it. IATA's [2025
Safety
Report](https://www.iata.org/en/pressroom/2026-releases/2026-03-09-01/)
(March 2026) says reported jamming events rose 67% and spoofing incidents 193%
between 2023 and 2025, while IATA's [AGM 2026 safety
briefing](https://www.iata.org/en/iata-repository/pressroom/presentations/media-briefing-safety-operations-agm-2026/)
counts more than 71,000 reported interference cases, 2.1 million GPS
signal-loss events and 31.8 million abnormal satellite-navigation events,
with the India–Pakistan border among the named hotspots. In India, an
[Airports Authority of India paper for ICAO
SAIOSEACG/5](https://www.icao.int/sites/default/files/APAC/Meetings/2026/SAIOSEACG5/Papers/A4%20Flimsy03_India-s-Preparedness-for-Mitigation-of-GNSS-RFI-India.pdf)
(January 2026) recorded 1,951 GNSS RFI reports from November 2023 to November
2025, peaking at 298 in November 2025; by March 2026 the Civil Aviation
Ministry [told the Lok
Sabha](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/187/AU3233_OJcXSG.pdf?source=lsapps)
that airlines reported 2,354 interference cases in November 2023–December 2025
and another 623 in January–February 2026 alone. The FAA's [2026 GNSS
interference resource
guide](https://www.faa.gov/about/office_org/headquarters_offices/avs/offices/afx/afs/afs400/afs410/GNSS/GPS_GNSS_Interference_Resource_Guide.pdf)
lists Delhi FIR among the world's top spoofing hotspots, with 7,498 incidents
from March to September 2026.

Regulators are moving as well: EASA and EUROCONTROL published a [joint
European Action
Plan](https://www.easa.europa.eu/en/newsroom-and-events/press-releases/easa-and-eurocontrol-publish-joint-action-plan-ensure-safe-operations-during-gnss-interference)
in March 2026, and EASA revised [SIB
2022-02R4](https://ad.easa.europa.eu/blob/EASA_SIB_2022_02R4.pdf/SIB_2022-02R4_1)
in July 2026. For the strategic framing, CSIS's [Challenges to Security in
Space 2026](https://aerospace.csis.org/wp-content/uploads/2026/10/Challenges_Security_Space_2026.pdf)
and the Atlantic Council's [January 2026 report on Russian counterspace
escalation](https://www.atlanticcouncil.org/wp-content/uploads/2026/01/countering-russian-escalation-in-space.pdf)
place GNSS jamming and spoofing inside the wider electronic-warfare picture;
RUSI's [March 2026
commentary](https://www.rusi.org/news-and-comment/in-the-news/gps-jamming-invisible-battle-middle-east)
covers the Middle East case.

![Teleportation exists!?](/images/Teleportation-1.jpg)

## The cost asymmetry

A bare-bones, single-band (L1 C/A) spoofing setup—an entry-level transmit-capable
SDR, a temperature-compensated crystal oscillator (TCXO), and a basic antenna—can
be assembled for roughly **₹17,000** in commodity parts, excluding test
equipment. At the denial end, commodity RF signal sources and modest power
amplifiers capable of disrupting GNSS reception over a wide line-of-sight area
sit **under ₹1 lakh**.

Those numbers are indicative hardware floors, not turnkey capabilities, and
attack classes differ sharply in engineering difficulty. Crude replay,
noise jamming, or unsynchronised single-band spoofing against an unguarded
receiver is cheap. By contrast, **coherent, multi-satellite, real-time drag-off
spoofing**—tracking live satellite code and carrier phases to take over a locked
receiver without C/N₀ jumps, and doing so across multiple bands or constellations
against inertial cross-checks—demands disciplined oscillators (OCXO/rubidium),
tightly synchronised receiver-spoofer tracking loops, calibrated RF chains, and
far more sophisticated DSP. Actual denial or spoofing range also depends heavily
on transmitter elevation, terrain, urban clutter, and the victim antenna's
horizon roll-off rather than raw amplifier wattage alone.

One regulatory boundary deserves stating explicitly: transmitting in GNSS bands
or possessing, selling, or operating wireless jammers and GPS blockers without
government authorisation is illegal in India (see the [Department of
Telecommunications advisory on wireless jammers and GPS
blockers](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1839030) and the
Telecommunications Act, 2023) and in most other jurisdictions. Defensive
receiver testing belongs strictly over cabled attenuators or inside a shielded
enclosure (such as a [DIY Faraday
cage](https://x.com/itsarnavb/status/1856382430715724019)), never over the air.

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

Key point: The legacy COCOM limits for civilian GPS/GNSS receivers are 18,000
meters (altitude), 515 m/s (velocity), and 4g (acceleration) - meaning a
receiver must disable or restrict navigation output if it exceeds both the
altitude and velocity thresholds at the same time. I wonder how 'serious hobby'
rockets and drones manage with these limits!?

The regulatory framing has also moved on. Modern u-blox chips, for example,
follow the Wassenaar Arrangement, which restricts operation above 500 m/s to
600 m/s depending on the specific chip generation. The legacy COCOM numbers
were 18,000 m and 1,000 knots (about 514 m/s), and implementations have
differed on whether those limits are ANDed or ORed - which is why some
receivers cut out above 18 km even on slow-moving balloons. In the L89
firmware analysed below, the active gate checks a 500 m/s (Wassenaar-style)
limit first; the older 515 m/s / 18,288 m (60,000 ft) constants sit in a later
branch that the 500 m/s check shadows. No 600 m/s variant or 4g acceleration
gate appears in the plaintext L89 MCU firmware.

Kargil sharpened the case for a navigation service India could operate itself.
ISRO launched the [first satellite of the Indian Regional Navigation Satellite
System (IRNSS-1A)](https://www.isro.gov.in/IRNSS_1A.html) in July 2013. The
system, now called [NavIC](https://www.isro.gov.in/SatelliteNavigationServices.html),
was designed to serve India and extend roughly 1,500 km beyond its borders.
Running the constellation gives India control over the service. Receivers still
need a way to verify the data they get from it.

India also operates **GAGAN**, a satellite-based augmentation system developed
by ISRO and the Airports Authority of India. It adds corrections and integrity
information to GPS for aviation. NavIC supplies its own navigation signals,
while the authentication schemes below verify the origin and integrity of
broadcast navigation messages.
[PIB backgrounder on GAGAN](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2279810&reg=3&lang=1)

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

This is no longer exotic hardware. Quectel's [**LC29H
(AA)**](https://www.quectel.com/product/gnss-lc29h/), for example, is a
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
the [scheme described by
ISRO](https://www.unoosa.org/documents/pdf/icg/2021/ICG15/WGS/icg15_wgs_11.pdf),
a 128-bit key chain is derived from truncated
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
[*Practical Spoofing Attacks on Galileo Open Service Navigation Message
Authentication*](https://arxiv.org/html/2501.09246v1) (arXiv:2501.09246v1),
identifies two weaknesses -
artificially manipulated time synchronization (ATS) and interruptible message
authentication (IMA) - and demonstrates replay and forgery attacks that pass
OSNMA on commercial hardware under specific conditions. The details matter,
but the takeaway is simple: even authenticated data is only as strong as the
receiver's assumptions about time and message continuity.

There is also a blunter route. An attacker who does not care about elegance
can jam the authenticated signal, or spoof non-OSNMA messages at high power,
and let the receiver fall back to a constellation or service that is not
authenticated. Many receivers treat OSNMA as optional; if it is not required
for a fix, it is not much of a defence. The free-space link budget explains why
the power scale is modest: genuine GPS L1 C/A arrives at the ground around
−130 dBm, and free-space path loss at 15 km on 1575.42 MHz is roughly 120 dB.
A 50–100 m mast (or any airborne platform) has a radio horizon of ~29–41 km,
easily spanning a 30×30 km line-of-sight footprint; at 5 W (+37 dBm) EIRP, the
unobstructed signal at 15 km is roughly −83 dBm—still well above −130 dBm even
after 20–30 dB of horizon antenna roll-off and polarisation mismatch—while
10–100 W EIRP (outdoor spoofing) and 100 W–1 kW EIRP (broad jamming) supply the
extra margin needed against urban clutter, foliage, or receiver processing gain.
This is the GNSS version of SSL stripping: the attacker does not break the lock,
they make sure it is never used. The lesson is that optional authentication is
only a suggestion; a receiver must refuse the downgrade.

Even mandatory message authentication leaves physical-layer gaps. A **meaconer**
receives live, authentic satellite signals and rebroadcasts them at higher power
with a slight delay: because every navigation bit and cryptographic tag is
genuinely signed by the satellite, NMA alone will pass it, pulling the victim's
computed position toward the meaconer's receive antenna and shifting receiver
time forward by the replay delay. Catching meaconing and sophisticated
drag-off spoofing requires signal-level checks—monitoring **code-phase versus
carrier-phase consistency** (a spoofer pulling pseudoranges off-track often
breaks the physical coupling with integrated carrier Doppler or distorts the
correlation peak), watching for sudden C/N₀ or clock-bias jumps, and, where
budgets allow, using multi-element **Controlled Reception Pattern Antennas
(CRPAs)** to steer spatial nulls toward terrestrial emitters while preserving
gain toward satellites across the sky ([Psiaki & Humphreys, *Proceedings of the
IEEE*, 2016](https://doi.org/10.1109/JPROC.2016.2526658)).

## Commercial GNSS receivers in recovered weapons

UN monitors document civilian deaths and injuries from both long-range attacks
and short-range drones in Ukraine. Their November 2026 figures group long-range
drones with missiles, so those totals give the scale of civilian harm across
both categories. Public forensic reports identify commercial navigation
hardware in individual recovered systems.
[UN November 2026 civilian protection report](https://ukraine.ohchr.org/en/Protection-of-Civilians-in-Armed-Conflict-November-2026)
· [UN report on short-range drones](https://ukraine.ohchr.org/en/Deadly-drones-Civilians-at-risk-from-short-range-drones-in-frontline-areas-of-Ukraine-24-February-2022-30-April-2025).

- **Orlan-10 reconnaissance drone.** Conflict Armament Research identified a
  u-blox LEA-6N and traced its distribution through commercial intermediaries.
  [Conflict Armament Research, *Weapons of the War in Ukraine*](https://www.conflictarm.com/wp-content/uploads/2021/11/Weapons-of-the-war-in-Ukraine-low.pdf#page=133).
- **Geran-2 (Shahed-136) strike drone.** Ukrainian military intelligence
  catalogued a u-blox NEO-M8N. OCCRP also reported finding u-blox receivers in
  Geran-2 wreckage and published the company's response.
  Conflict Armament Research examined two recovered Geran-2 specimens and
  documented the emergence of a Russian-produced Shahed-136 variant.
  [Component record](https://war-sanctions.gur.gov.ua/en/components/5466)
  · [OCCRP investigation](https://www.occrp.org/en/investigation/made-in-the-eu-dropped-on-kyiv-how-european-parts-are-enabling-russias-winter-drone-war)
  · [Conflict Armament Research on the Geran-2](https://storymaps.arcgis.com/stories/d3be20c31acd4112b0aecece5b2a283c).
- **Mohajer-6 military drone.** Ukrainian military intelligence catalogued an
  L86-M33 navigation module. The marking matches the GNSS receiver shown in
  Quectel's specification.
  [Component record](https://war-sanctions.gur.gov.ua/en/components/2854)
  · [Manufacturer listing](https://war-sanctions.gur.gov.ua/components?f%5Bcid%5D=223&page=374&per-page=12)
  · [Quectel L86 specification](https://quectel.com/content/uploads/sites/3/2022/06/Quectel_L86_GNSS_Specification_V1.3.pdf#page=2).
- **Iskander-M missile and UMPC guided-bomb kit.** Ukrainian military
  intelligence catalogued a u-blox M10050-KB in the missile and a u-blox
  MAX-M10S in the kit.
  [Iskander-M component record](https://war-sanctions.gur.gov.ua/en/components/4440)
  · [UMPC component record](https://war-sanctions.gur.gov.ua/en/components/4437).
- **Kh-101 cruise missile.** Ukrainian military intelligence published photos
  and a component inventory for the SN-99 satellite navigation unit, documenting
  commercial electronics at the subsystem level.
  [SN-99 subsystem record in Ukrainian](https://war-sanctions.gur.gov.ua/components/part/4820).

These reports establish the presence of commercial GNSS hardware. They leave
the receiver firmware state unknown, including whether anyone modified its
operating limits. Establishing that would require firmware evidence tied to
the recovered specimen and a comparison with the corresponding vendor release.
The Quectel receiver record here is for the Mohajer-6. The Shahed-family
sources cited here leave Quectel's presence unverified.

For manufacturers and distributors investigating diversion, photographs and
part markings are a starting point for authenticating a specimen and tracing
its lot through distribution records. Keeping those records and screening
downstream buyers and end users can help investigate diversion even when a
part runs factory firmware. Quectel publishes a channel for reporting
compliance concerns.
[Conflict Armament Research tracing methodology](https://www.conflictarm.com/methodology/)
· [Quectel compliance reporting](https://www.quectel.com/company/compliance-integrity/)
· [U.S. government advisory on preventing UAV component diversion](https://ofac.treasury.gov/system/files/2023-06/guidance_iran_uav_20230609.pdf).

## Diversity reception

Diversity is the practical complement. A ground spoofer is usually one
transmitter pretending to be a constellation, which tends to leave
inconsistencies:

- **Spatial diversity:** two antennas or two receivers on a known baseline
  should agree with each other. A single spoofing source arrives from one
  direction; genuine satellites do not. Multi-element antenna arrays (CRPAs)
  extend this from detection to active null steering against a terrestrial
  source.
- **Frequency diversity:** L1/E1 and L5/E5 are harder to spoof coherently
  together than one band alone.
- **Constellation diversity:** GPS, Galileo, GLONASS, BeiDou and NavIC should
  agree on position and time. A lie in one becomes visible against the others.
- **Receiver diversity:** different chipsets or firmware reduce the chance of a
  common-mode failure.

A second ₹4,500 receiver and antenna is far cheaper than hardening one
receiver alone, and it gives the system another set of measurements to compare.
Frequency diversity can preserve a fix during band-selective interference.
In u-blox's [account of Jammertest
2022](https://www.u-blox.com/en/blogs/insights/gnss-gps-jamming-spoofing)
multi-frequency receivers held on via L2 while L1 was jammed, with dead
reckoning covering gaps when a single-frequency receiver lost lock.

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

### Where the Quectel LG290P fits

I would put the **Quectel LG290P** on the availability side of this design.
Quectel lists concurrent reception across L1, L2, L5 and E6, support for six
constellations, and cancellation of narrowband interference. If interference
knocks out one band, the remaining signals may still provide enough satellite
geometry for a fix. That advantage depends on the antenna covering those bands
and on which signals remain usable. A shared antenna or RF front end can still
fail across bands, so four bands on one receiver give frequency diversity.
A second receiver with its own antenna adds another layer.
[Quectel LG290P specifications](https://www.quectel.com/product/gnss-lg290p/).

GPS L1 and Galileo E1 share a centre frequency, so comparing the two
constellations on that band still leaves a common exposure. During one
prolonged jamming event at a Finnish monitoring station, L1/E1 tracking was
lost while Galileo signals on other bands remained usable.
[Finnish monitoring-station study](https://doi.org/10.1080/17489725.2025.2587735).

Would a jammer that transmits across several bands be easier to locate?
Additional bands can give a monitoring network more usable observations of
the same emitter. It remains to be seen how much those observations improve
location accuracy for a given network. Sensor geometry and measurement
quality still matter. A single LG290P can flag interference. Locating its
source requires spatial information, such as differences in arrival time
measured by separated, synchronised receivers.
[GNSS interference localisation field demonstration](https://www.ion.org/publications/abstract.cfm?articleID=10114).

For the input blending experiment, I would keep the **LG290P's multi-band fix**
and the **L89 host's Galileo fix using OSNMA-verified navigation data** separate
until the host has compared them at the same measurement epoch. Where the
LG290P's firmware and operating mode expose per-signal observations, the host
can also compare fixes computed from separate band or constellation subsets
when each has enough satellites. A fix survives a bad band only if the
remaining measurements support it. An E6-B High Accuracy Service correction
can improve positioning accuracy. Galileo OSNMA authentication data arrive on
E1-B and apply to broadcast navigation data.
[Quectel protocol specification](https://www.quectel.com/content/uploads/2024/09/Quectel_LG29xPLGx80P_Series_GNSS_Protocol_Specification_V1.2.pdf).
[Galileo HAS](https://www.gsc-europa.eu/galileo/services/galileo-high-accuracy-service-has).
[Galileo OSNMA](https://www.gsc-europa.eu/galileo/services/galileo-open-service-navigation-message-authentication-osnma).

For a bench test, I'd start with three outputs. **Corroborated** means the
two fresh fixes fall within a measured agreement threshold. **Disagreement**
means the host flags a possible fault and holds off blending the fixes.
**No fix** means there is insufficient evidence for a corroborated position,
even if the LG290P still reports coordinates. If both paths use some of the
same Galileo signals, their errors can be correlated. Agreement is evidence
of consistency. Its value grows when the receivers, antennas, and signal
subsets have fewer failures in common.

#### Quad-band signal-strength corroboration

The next LG290P experiment will compare the receiver's reported signal
strength across L1, L2, L5 and E6 wherever the firmware exposes the relevant
observations. Quectel documents satellite-level carrier-to-noise density
(C/N₀) and signal IDs in its GSV output. C/N₀ describes the received carrier
relative to the noise density. A change can reflect the signal, the noise
floor, or both.
[Quectel GSV output specification](https://forums.quectel.com/uploads/short-url/6xmu7ol2mqq8NBBAKdxvPWVudu7.pdf#page=17).

If a fix jumps while the change in tracking and C/N₀ is confined to one band,
observations from the other bands can give the monitor grounds to withhold
corroboration, provided enough usable observations remain. A false fix would
have to remain consistent with more observations to pass that check. This
could make spoofing harder or more expensive than fooling a receiver that
uses a single band. A shared antenna or front end can still affect several
bands together, and agreement across bands gives evidence of consistency
only.
[Cross-frequency interference tests on GNSS receivers](https://web.stanford.edu/group/scpnt/gpslab/pubs/papers/Lo%20_ION_ITM_2023_CrossFrequency.pdf).

We'll first check which signals and update rates our LG290P firmware exposes,
including E6, then log C/N₀ and tracking status under open sky and ordinary
obstruction. The useful comparison is whether adding the cross-band check
flags more misleading fixes at an acceptable false-alert rate. Normal signal
levels vary with satellite elevation, antenna response and multipath, so the
experiment will compare each signal against its own baseline.

## What an A320neo uses?

The A320 family uses two avionics multi-mode receivers (MMRs). An MMR
combines satellite navigation with approach and landing functions. The exact
receiver and software depend on the aircraft configuration. For example, one
documented A320-family retrofit uses two Collins GLU-2100 units. Collins
lists satellite-based augmentation (SBAS) and GBAS Landing System (GLS)
capabilities, with dual-frequency, multi-constellation support described as
a future capability. The installed hardware and software determine which
signals a particular aircraft can use.
[Collins A320-family retrofit](https://prd-sc102-cdn.rtx.com/-/media/ca/product-assets/marketing/s/stcs/be-stcs/stc_st04520at_a319-a320-a321.pdf)
· [GLU-2100 capabilities](https://www.rtx.com/collinsaerospace/what-we-do/industries/commercial-aviation/flight-deck/navigation-and-guidance/gps-devices/glu-2100)
· [Collins presentation at the ICAO GNSS workshop](https://www.icao.int/sites/default/files/MID/MeetingDocs/2025/EURNAT%20-%20MID%20Workshop%20-%20GNSS/Presentations/Day%203/3.1%20Onboard%20software%20upgrades%20and%20anti-jamming%20antenna%20-%20Collins.pdf)

Airbus drawings show two GPS antennas on top of the A320neo fuselage,
depending on configuration. The Collins retrofit lists the Sensor Systems
S67-1575-145, an active, right-hand circularly polarised GPS/SBAS antenna for
L1. Two receiver chains provide hardware redundancy, but can both be affected
by the same interference. On loss of GPS, Airbus describes a fallback to
inertial navigation aided by DME/DME or VOR/DME where available, and to
inertial navigation alone when those aids are unavailable.
[Airbus antenna drawing](https://www.airbus.com/sites/default/files/2023-05/Airbus-techdata-AC-A320_0523.pdf#page=118)
· [Antenna specifications](https://www.seaerospace.com/sales/product/Sensor%20Systems/S67-1575-145/S67-1575-145)
· [Airbus GNSS interference guidance](https://safetyfirst.airbus.com/gnss-interference/)

For the LG290P and RP2354A prototype, I'd start with an independent advisory
monitor and its own active multiband antenna. On the bench, compare its
outputs with recorded or simulated avionics data using the same measurement
epoch and altitude datum. Include position, velocity, validity, data age,
and the corroboration verdict. An aircraft integration would use the approved
interface for that installation, including its ARINC 429 labels and validity
rules. ARINC 755 describes the MMR interface. Airworthiness approval covers
the installed navigation system and how its outputs are used.
[Quectel antenna guidance](https://quectel.com/content/uploads/2024/08/Quectel_LG290P03_Hardware_Design_V1.0.pdf#page=34)
· [ARINC 755](https://saemobilus.sae.org/standards/arinc755-5-755-5-multi-mode-receiver-mmr-digital)
· [FAA navigation installation guidance](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_20-138D.pdf)

## When the receiver never moves: telecom and grid timing

Aircraft and drones can cross-check GNSS against IMUs, barometers, and ground
radio aids. Critical infrastructure—cellular networks and electrical grids—has
a harder problem: its receivers are bolted to rooftops and substations, IMUs
cannot help, and the target is **time and phase**, not position. Unlike jamming,
which triggers a loss-of-lock alarm and clean fallback to holdover, subtle time
spoofing can walk a disciplined clock off true UTC while the receiver continues
to report a healthy lock.

In mobile networks, this turns a single rooftop antenna into a wide-area
blast radius. Modern 5G Time Division Duplex (TDD) networks share the same
frequency band for uplink and downlink, separated strictly by time. Under 3GPP
TS 38.104 and ITU-T timing profiles, neighbouring base stations (gNBs) must stay
aligned within **±1.5 µs** of a common time reference (3 µs cell-to-cell) so one
tower's downlink transmission does not drown out a neighbour's uplink receive
slot. Operators rarely install independent atomic clocks at every cell site;
instead, a single GNSS-disciplined **IEEE 1588v2 Precision Time Protocol (PTP)
grandmaster** typically distributes phase over fibre to dozens or hundreds of
boundary clocks and radio units across a city district. Slowly walking that
grandmaster's GNSS timing reference past ±1.5 µs propagates the phase skew
silently over PTP to every served cell site. Once overlapping cells drift out of
alignment—or diverge from unspoofed neighbouring sectors—cross-slot
self-interference spikes block error rates, drops handovers, and can degrade or
knock out mobile service across an entire city block or multi-site urban
cluster ([Sharma, Owens & Kiernan, 2026](https://arxiv.org/abs/2607.11398)).
Distributed cell towers (BTS, eNodeB, and gNB sites) that mount their own
rooftop GNSS timing antennas face direct local exposure as well: street-level
jamming, cross-border EW, or a vehicle-mounted time-push spoofer can push
individual towers out of sync, causing handover failures and localised cellular
outages ([Wührl et al., IEEE CANDO-EPE
2023](https://doi.org/10.1109/CANDO-EPE60507.2023.10417998); [Radoš, Brkić &
Begušić, *Sensors* 2024](https://doi.org/10.3390/s24134210)). Real-world
episodes have already shown this blast radius—from an unintentional 2007 U.S.
Navy jamming exercise in San Diego Harbor that disrupted cellular base-station
synchronization and hospital paging ([U.S. GAO,
GAO-14-15](https://www.gao.gov/products/gao-14-15)) to repeated North Korean
cross-border GPS jamming campaigns that disrupted hundreds to over a thousand
South Korean mobile base stations alongside aviation and maritime traffic.
Conversely, cellular base stations can also aid defence by giving mobile
receivers an independent cross-check against spoofed GNSS ([Bai et al., *IEEE
TAES* 2024](https://doi.org/10.1109/TAES.2024.3382074)).
How thin the margin is was shown without any adversary in January 2016, when a
software upload during GPS SVN-23 decommissioning skewed UTC offset parameters
on 15 satellites by roughly **13 µs**, triggering alarms and disruptions across
telecom timing, digital broadcasting, and public-safety networks
([Yao et al., NIST / ION PTTI 2017](https://doi.org/10.33012/2017.14989)).
Notably, cryptographic authentication alone would not have prevented that
failure—the ground segment would simply have signed the buggy offset—whereas
cross-constellation corroboration (for example, comparing GPS against an
OSNMA-verified Galileo or NavIC time solution) plus slew-rate gating and
holdover catches both spoofers and validly signed operator faults.

Power grids face a parallel risk through **Phasor Measurement Units (PMUs)**
that stamp transmission-line voltage and current phase angles to GNSS time.
Under IEEE C37.118, the 1% Total Vector Error limit corresponds to about 0.57°
of phase—just **~32 µs** of time error on a 50 Hz grid (as in India) or
**~26.5 µs** at 60 Hz. In an experimental demonstration, [Shepard, Humphreys,
and Fansler (2012)](https://doi.org/10.1016/j.ijcip.2012.09.003) showed that
civil GPS spoofing can quietly push a PMU's clock past standard phase-error
limits, making a healthy line appear overloaded or out-of-phase to state
estimators and automated protection schemes—risking unnecessary generator or
feeder trips and substation outages across the served area. Because inertial
cues are absent, stationary timing resilience relies on **fixed-coordinate
(position-hold) receivers** that reject solutions inconsistent with their
surveyed location, **high-stability holdover oscillators** (OCXO or rubidium) that bound allowable
clock slew rates and real-time time-attack rejection filters ([Khalajmehrabadi
et al., *IEEE TIE* 2018](https://doi.org/10.1109/TIE.2017.2787581)),
**PTP-vs-GNSS cross-monitoring** across geographically separated grandmasters and fibre SyncE links, and horizon-masked
or CRPA antennas—practices reflected in [NIST IR 8323 Rev.
1](https://csrc.nist.gov/pubs/ir/8323/r1/final) and [CISA's Time Guidance for
Network
Operators](https://www.cisa.gov/resources-tools/resources/time-guidance-network-operators-cios-cisos).

## Let the MCU make the call

The GNSS hardware should supply evidence, not the final verdict. Chip-level
jamming flags, RAIM and signal-strength heuristics are useful inputs, but they
see only one receiver's narrow view and can be mistaken or gamed.

The more robust architecture is to pass the raw NMEA stream - GGA, RMC, GSA,
GSV, VTG, ZDA - to an MCU or application processor that has a much wider
context. That processor can cross-check:

- Position, speed and altitude against IMU, barometer, odometry and map data;
- Reported DOP and satellite count against expected geometry;
- GSV signal-strength patterns for an unusually clean single source;
- Time and constellation consistency across receivers;
- OSNMA or NavIC NMA authentication status per satellite;
- Disagreement between two antennas or receivers;
- Other navigation aids such as VOR/DME, ILS, radar or ADS-B.

Where the receiver can also expose raw observables (UBX/RTCM—pseudorange,
carrier phase, Doppler, and clock bias), give those to the processor too. NMEA
is a practical baseline, but it is already a solved output and should be treated
as evidence rather than gospel.

The result can be a trust score rather than a binary flag, followed by fallback
to dead reckoning, conventional aids, or conservative operating procedures.
The processor can also log the sequence of events and support prompt reporting,
which is increasingly expected after an incident.

None of this has to stay local. The pioneering public tracking work by
[@giammaiot2](https://x.com/giammaiot2) is a good example of what shared
evidence can look like: aircraft-derived and reference-station data turned
into an ongoing global picture of GNSS jamming and spoofing. One receiver with
context is useful; a network of them is better.

## Handling cross-constellation corroboration at 20 Hz

The deployed system is two parts, an LG290P GNSS module and an MCU. At 20 Hz,
the module delivers a new measurement epoch every 50 ms. I'd keep its
multi-band fix as the primary position and have the MCU compute separate
GPS-only and Galileo-only fixes from the raw observations. The MCU compares
the two constellation fixes at the same epoch before letting the combined fix
through as **corroborated**. If they disagree, hold the verdict at
**disagreement**. If either fix is missing or stale, report **no fix** for
corroboration. Our prototype's 100 ms pairing window spans two 20 Hz epochs,
so the fast path should pair by the receiver's measurement epoch.

Quectel advertises up to 20 Hz position output on the LG290P. The first bench
test is to check that the selected firmware and serial configuration deliver
both constellations' raw observations at that rate without dropping epochs.
For MCU-side OSNMA, the module must also expose the Galileo I/NAV pages that
carry the authentication data. The L89 experiments validate that path on the
bench. The equivalent LG290P output still needs checking. The MCU can solve
each new epoch with still-valid ephemerides that have already passed OSNMA.
New authentication evidence arrives on Galileo's delayed key disclosure schedule.
[Quectel LG290P specifications](https://www.quectel.com/product/gnss-lg290p/)
· [Galileo OSNMA receiver guidelines](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo_OSNMA_Receiver_Guidelines_v1.3.pdf#page=13)

Python is the bench reference for capture, replay, and checking results.
The embedded target is the **RP2354A**, with 150 MHz Cortex-M33 cores and
2 MB of flash in the package. Its firmware would decode the module's output,
verify OSNMA, solve both positions, and issue the verdict. I'd replay the same
recording on the MCU and compare it with the Python results, then measure
worst-case processing time and dropped epochs before claiming 20 Hz.
Both constellation fixes share the LG290P's antenna and clock, so some errors
can affect both solutions. [Raspberry Pi RP2354A specifications](https://www.raspberrypi.com/documentation/microcontrollers/microcontroller-chips.html)

The first synthetic run on Renode's STM32H753 model passed all **192 epochs**.
With up to 16 satellites per constellation, the two position solves and the
agreement check took at most **1.46 ms of modeled time** against a **50 ms**
budget.
[Renode time model](https://renode.readthedocs.io/en/latest/advanced/time_framework.html)

I ran the same workload on one Cortex-M33 core in the RP2350-family
emulator at 150 MHz. It ran from SRAM with software double precision, so it
provides a compute estimate for the RP2354A. All **192 epochs** passed with
zero bad fixes and zero missed modeled deadlines.

| Satellites per constellation | Worst modeled time per epoch |
| --- | ---: |
| 8 | 18.982 ms |
| 12 | 27.688 ms |
| 16 | 36.151 ms |

The largest case left **13.849 ms** of the modeled 50 ms budget. The run
timed both position solves and their agreement check. The full 20 Hz path
still needs timing on the physical RP2354A with its flash, serial decoding,
and OSNMA processing active. The two simulators model timing differently,
so the results cannot establish a hardware speed ratio.
[RP2350-family emulator](https://docs.rs/crate/rp2350-emu/0.2.6)

### Starlink as an occasional cross-check

The ESP32 Space Observatory project uses custom receive-only firmware on an
ESP32-C6 to capture Starlink Direct to Cell LTE broadcasts near 1.99 GHz in
the US. An independent tester reported seven successful broadcast-message
decodes on a XIAO ESP32-C6. The experiment uses the cellular downlink.
Starlink's roughly 11 GHz broadband downlink requires different RF hardware.
[ESP32 Space Observatory](https://github.com/Keven-Crick/esp32-space-observatory)
· [Independent reception report](https://github.com/Keven-Crick/esp32-space-observatory/issues/5)

Doppler from these satellites could flag gross position discrepancies using a
different constellation and frequency band. The project reports position
errors of 17–130 km on one real recording and uses a host for live decoding.
That puts it in the category of an occasional coarse check. To use it in this
design, I'd first verify reception locally and measure how often an embedded
implementation produces a usable estimate. A check at 20 Hz and within
10–100 m would require separate validation.
[Positioning results and limitations](https://github.com/Keven-Crick/esp32-space-observatory/blob/main/docs/POSITIONING.md)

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
[GNSS-SDR](https://github.com/gnss-sdr/gnss-sdr) to capture and work with OSNMA
data directly. A software-defined receiver should make the authentication flow
easier to inspect and experiment with.

Quectel L89:

![Thanks for the QR code ;)](/images/Quectel-Thanks-For-QR-Code-1.jpg)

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

Host-side Galileo OSNMA verification is now working on a commodity **Quectel
L89HA** running firmware `L89HANR01A08S`—bringing the **bare GNSS module**
incremental cost of navigation-message authentication down to roughly
**₹600–₹1,000**.

A few scope caveats matter so that figure is not misread. There is no OSNMA
cryptography inside the L89 firmware itself: the module streams raw Galileo
I/NAV pages and verification runs on the host computer using
[OSNMAlib](https://osnmalib.eu/). The ₹600–₹1,000 figure therefore covers the
module/breakout alone—excluding the host or MCU, serial interface, power
supply, antenna, and an independent UTC reference (accurate within ≤1 s) needed
to anchor TESLA key verification. As noted earlier, OSNMA authenticates
navigation data rather than pseudorange measurements, and independent
replication across other module batches, RF environments, and an embedded MCU
port remains to be done.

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

```
// UART pages → KROOT → TESLA keys → tags → authenticated navigation data
{"event":"kroot_verified","pkid":2,"chain_id":1,"root_week":1426,"root_tow":500400}
{"event":"tesla_key_verified","svid":4,"gst":[1426,503490],"reconstructed":false}
{"event":"tag_verified","prn_a":4,"prn_d":4,"adkd":0,"GST":[1426,503520],"verification":true}
{"event":"navigation_data_authenticated","svid":4,"adkd":0,"iod":76,"words":[1,2,3,4,5],"payload_bits":549,"accumulated_tag_bits":80,"tag_gst_start":[1426,503520],"tag_gst_last":[1426,503550]}

Final totals:

Pages received:                       739
CRC/validity rejected:                107
Backward-time rejected:                 2
Pages forwarded:                      630

KROOT verified:                         1
TESLA keys verified / failed:      14 / 1
Tags verified:                         49
Navigation-data auth updates:          34

Navigation-data authentication observed: true
```

That shifts the hardware floor sharply compared to specialist timing and OSNMA
modules such as the u-blox ZED-R20P, whose pricing and availability remain
difficult for hobbyist and low-cost embedded builds—though integrated modules
still avoid the host compute, independent-clock, and firmware-coupling
trade-offs above.

27-Dec-2026:

Static analysis of the L89HA (`A08S`) firmware also shows that its altitude and
speed gating constants sit in plaintext and that its download-mode update path
relies on packet checksums and CRCs rather than cryptographic image
authentication—reinforcing why commercial receiver limits cannot be treated as
a durable proliferation control, as already seen in recovered battlefield
hardware.

Live results:

```
✗ make
# Live: assumes independent host UTC accurate within 1 second
uv run scripts/live_osnma.py --host-clock-uncertainty 1 --fast
  .--------------------------------------------------.
  |  L 8 9  //  O S N M A                  [ host ]  |
  |  raw I/NAV > root > TESLA > tag > navigation     |
  '--------------------------------------------------'
        [ position solution: unauthenticated ]
...
[ wait ] acquiring checksum-valid RMC and CRC-valid Galileo I/NAV ...
[ wait ] acquiring RMC + CRC-valid Galileo I/NAV ...
[ ready ] I/NAV stream online @ 921600 baud
[ rx   ] pages 11 / forwarded 5 / bad CRC 6 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 23 / forwarded 14 / bad CRC 9 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 37 / forwarded 19 / bad CRC 18 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 54 / forwarded 25 / bad CRC 29 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 63 / forwarded 29 / bad CRC 34 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 82 / forwarded 37 / bad CRC 45 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 94 / forwarded 43 / bad CRC 51 / repair candidates 0
[ nma  ] WARM_START / authenticated CED satellites []
[ fec  ] E10 / GST [1427, 30007] / 1-bit CRC candidate / crypto pending
[ rx   ] pages 114 / forwarded 52 / bad CRC 63 / repair candidates 1
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 127 / forwarded 58 / bad CRC 70 / repair candidates 1
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 144 / forwarded 67 / bad CRC 78 / repair candidates 1
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 156 / forwarded 73 / bad CRC 84 / repair candidates 1
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 177 / forwarded 82 / bad CRC 96 / repair candidates 1
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 191 / forwarded 87 / bad CRC 105 / repair candidates 1
[ nma  ] WARM_START / authenticated CED satellites []
[ fec  ] E10 / GST [1427, 30035] / 2-bit CRC candidate / crypto pending
[ rx   ] pages 207 / forwarded 94 / bad CRC 115 / repair candidates 2
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 219 / forwarded 100 / bad CRC 121 / repair candidates 2
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 237 / forwarded 108 / bad CRC 131 / repair candidates 2
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 252 / forwarded 114 / bad CRC 140 / repair candidates 2
[ nma  ] WARM_START / authenticated CED satellites []
[ rx   ] pages 1027 / forwarded 520 / bad CRC 515 / repair candidates 8
[ nma  ] WARM_START / authenticated CED satellites [] / DSM 1: 7/8 blocks [0, 1, 2, 3, 4, 5, 6]
[ rx   ] pages 1039 / forwarded 528 / bad CRC 519 / repair candidates 8
[ nma  ] WARM_START / authenticated CED satellites [] / DSM 1: 7/8 blocks [0, 1, 2, 3, 4, 5, 6]
[ ROOT OK ] PKID 2 / chain 1 -- waiting for navigation authentication
[ KEY  OK ] E16 / GST [1427, 30030]
[ KEY  OK ] E16 / GST [1427, 30060]
[ KEY  OK ] E10 / GST [1427, 30090]
[ KEY  OK ] E16 / GST [1427, 30120]
[ KEY  OK ] E16 / GST [1427, 30150]
[ KEY  OK ] E10 / GST [1427, 30180]
[ KEY  OK ] E16 / GST [1427, 30180]
[ KEY  OK ] E10 / GST [1427, 30210]
[ KEY  OK ] E16 / GST [1427, 30210]
[ KEY  OK ] E10 / GST [1427, 30240]
[ KEY  OK ] E16 / GST [1427, 30240]
[ KEY  OK ] E12 / GST [1427, 30240]
[ KEY  OK ] E10 / GST [1427, 30270]
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E25 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 4
[ TAG  OK ] E16 -> E25 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E25 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 4
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 4
[ TAG  OK ] E16 -> E25 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 4
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 4
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E25 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 4
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 4
[ TAG  OK ] E16 -> E25 / ADKD 0
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 48 / 40 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 47 / 40 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 48 / 240 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 48 / 40 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 4 / IOD None / 160 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 49 / 200 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 49 / 200 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 4 / IOD None / 120 tag bits
[ KEY  OK ] E16 / GST [1427, 30270]
[ KEY  OK ] E33 / GST [1427, 30270]
[ rx   ] pages 1058 / forwarded 539 / bad CRC 527 / repair candidates 8
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 1/? blocks [5]
[ fec  ] E12 / GST [1427, 30305] / 1-bit CRC candidate / crypto pending
[ fec  ] E12 / GST [1427, 30307] / 1-bit CRC candidate / crypto pending
[ rx   ] pages 1070 / forwarded 547 / bad CRC 533 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 1/? blocks [5]
[ rx   ] pages 1093 / forwarded 558 / bad CRC 545 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 1/? blocks [5]
[ rx   ] pages 1109 / forwarded 566 / bad CRC 553 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 1/? blocks [5]
[ rx   ] pages 1132 / forwarded 578 / bad CRC 564 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 1/? blocks [5]
[ rx   ] pages 1147 / forwarded 587 / bad CRC 570 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 1/? blocks [5]
[ KEY  OK ] E10 / GST [1427, 30300]
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E25 / ADKD 0
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 49 / 240 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 49 / 240 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 48 / 280 tag bits
[ KEY  OK ] E16 / GST [1427, 30300]
[ KEY  OK ] E33 / GST [1427, 30300]
[ rx   ] pages 1168 / forwarded 600 / bad CRC 578 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 3/8 blocks [0, 5, 6]
[ rx   ] pages 1184 / forwarded 607 / bad CRC 587 / repair candidates 10
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 3/8 blocks [0, 5, 6]
[ fec  ] E12 / GST [1427, 30341] / 2-bit CRC candidate / crypto pending
[ rx   ] pages 1204 / forwarded 621 / bad CRC 594 / repair candidates 11
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 3/8 blocks [0, 5, 6]
[ rx   ] pages 1226 / forwarded 638 / bad CRC 599 / repair candidates 11
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 3/8 blocks [0, 5, 6]
[ rx   ] pages 1242 / forwarded 650 / bad CRC 603 / repair candidates 11
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 3/8 blocks [0, 5, 6]
[ KEY  OK ] E10 / GST [1427, 30330]
[ TAG  OK ] E10 -> E10 / ADKD 12
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 4
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 4
[ TAG  OK ] E16 -> E25 / ADKD 0
[ NAV AUTHENTICATED ] E10 / ADKD 12 / IOD 48 / 40 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 49 / 280 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 4 / IOD None / 160 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 49 / 280 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 4 / IOD None / 200 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 48 / 320 tag bits
[ KEY  OK ] E16 / GST [1427, 30330]
[ KEY  OK ] E33 / GST [1427, 30330]
[ KEY  OK ] E12 / GST [1427, 30330]
[ rx   ] pages 1263 / forwarded 665 / bad CRC 609 / repair candidates 11
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 5/8 blocks [0, 1, 5, 6, 7]
[ fec  ] E12 / GST [1427, 30363] / 2-bit CRC candidate / crypto pending
[ rx   ] pages 1280 / forwarded 676 / bad CRC 616 / repair candidates 12
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 5/8 blocks [0, 1, 5, 6, 7]
[ rx   ] pages 1300 / forwarded 693 / bad CRC 619 / repair candidates 12
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 5/8 blocks [0, 1, 5, 6, 7]
[ rx   ] pages 1314 / forwarded 702 / bad CRC 624 / repair candidates 12
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 5/8 blocks [0, 1, 5, 6, 7]
[ fec  ] E05 / GST [1427, 30375] / 1-bit CRC candidate / crypto pending
[ rx   ] pages 1333 / forwarded 719 / bad CRC 627 / repair candidates 13
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 5/8 blocks [0, 1, 5, 6, 7]
[ rx   ] pages 1347 / forwarded 729 / bad CRC 631 / repair candidates 13
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25] / DSM 1: 5/8 blocks [0, 1, 5, 6, 7]
[ KEY  OK ] E10 / GST [1427, 30360]
[ TAG  OK ] E10 -> E10 / ADKD 12
[ TAG  OK ] E16 -> E16 / ADKD 12
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E25 / ADKD 0
[ TAG  OK ] E33 -> E33 / ADKD 0
[ NAV AUTHENTICATED ] E10 / ADKD 12 / IOD 48 / 80 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 12 / IOD 47 / 40 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 49 / 320 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 49 / 320 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 48 / 360 tag bits
[ NAV AUTHENTICATED ] E33 / ADKD 0 / IOD 49 / 40 tag bits
[ KEY  OK ] E16 / GST [1427, 30360]
[ KEY  OK ] E33 / GST [1427, 30360]
[ KEY  OK ] E12 / GST [1427, 30360]
[ rx   ] pages 1369 / forwarded 744 / bad CRC 638 / repair candidates 13
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25, 33] / DSM 1: 6/8 blocks [0, 1, 2, 5, 6, 7]
[ rx   ] pages 1384 / forwarded 755 / bad CRC 642 / repair candidates 13
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25, 33] / DSM 1: 6/8 blocks [0, 1, 2, 5, 6, 7]
[ rx   ] pages 1405 / forwarded 771 / bad CRC 647 / repair candidates 13
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25, 33] / DSM 1: 6/8 blocks [0, 1, 2, 5, 6, 7]
[ rx   ] pages 1418 / forwarded 781 / bad CRC 650 / repair candidates 13
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25, 33] / DSM 1: 6/8 blocks [0, 1, 2, 5, 6, 7]
[ fec  ] E33 / GST [1427, 30409] / 1-bit CRC candidate / crypto pending
[ rx   ] pages 1441 / forwarded 797 / bad CRC 658 / repair candidates 14
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25, 33] / DSM 1: 6/8 blocks [0, 1, 2, 5, 6, 7]
[ rx   ] pages 1458 / forwarded 807 / bad CRC 665 / repair candidates 14
[ nma  ] STARTED / authenticated CED satellites [10, 16, 25, 33] / DSM 1: 6/8 blocks [0, 1, 2, 5, 6, 7]
[ KEY  OK ] E10 / GST [1427, 30390]
[ TAG  OK ] E16 -> E16 / ADKD 12
[ TAG  OK ] E10 -> E10 / ADKD 0
[ TAG  OK ] E10 -> E10 / ADKD 4
[ TAG  OK ] E16 -> E16 / ADKD 0
[ TAG  OK ] E16 -> E16 / ADKD 4
[ TAG  OK ] E33 -> E33 / ADKD 0
[ TAG  OK ] E33 -> E33 / ADKD 4
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E16 -> E25 / ADKD 0
[ NAV AUTHENTICATED ] E16 / ADKD 12 / IOD 48 / 40 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 49 / 360 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 4 / IOD None / 200 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 49 / 360 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 4 / IOD None / 240 tag bits
[ NAV AUTHENTICATED ] E33 / ADKD 0 / IOD 49 / 80 tag bits
[ NAV AUTHENTICATED ] E33 / ADKD 4 / IOD None / 40 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 49 / 40 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 48 / 400 tag bits
[ KEY  OK ] E16 / GST [1427, 30390]
[ KEY  OK ] E33 / GST [1427, 30390]
[ KEY  OK ] E12 / GST [1427, 30390]
[ rx   ] pages 1478 / forwarded 822 / bad CRC 670 / repair candidates 14
[ nma  ] STARTED / authenticated CED satellites [10, 12, 16, 25, 33] / DSM 1: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
[ fec  ] E33 / GST [1427, 30423] / 2-bit CRC candidate / crypto pending
[ rx   ] pages 1494 / forwarded 832 / bad CRC 677 / repair candidates 15
[ nma  ] STARTED / authenticated CED satellites [10, 12, 16, 25, 33] / DSM 1: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
[ rx   ] pages 1516 / forwarded 847 / bad CRC 684 / repair candidates 15
[ nma  ] STARTED / authenticated CED satellites [10, 12, 16, 25, 33] / DSM 1: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
[ rx   ] pages 1532 / forwarded 857 / bad CRC 690 / repair candidates 15
[ nma  ] STARTED / authenticated CED satellites [10, 12, 16, 25, 33] / DSM 1: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
[ rx   ] pages 1556 / forwarded 872 / bad CRC 699 / repair candidates 15
[ nma  ] STARTED / authenticated CED satellites [10, 12, 16, 25, 33] / DSM 1: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
[ rx   ] pages 1575 / forwarded 882 / bad CRC 708 / repair candidates 15
[ nma  ] STARTED / authenticated CED satellites [10, 12, 16, 25, 33] / DSM 1: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
...
[ rx   ] pages 25419 / forwarded 15093 / bad CRC 10574 / repair candidates 251
[ nma  ] STARTED / authenticated CED satellites [3, 5, 6, 10, 11, 12, 16, 25, 31, 32, 33] / DSM 2: 4/8 blocks [0, 1, 6, 7] / DSM 3: 7/8 blocks [0, 1, 2, 3, 5, 6, 7]
```
Cross-constellation corroboration:

```
✗ make
# Live: assumes independent host UTC accurate within 1 second
uv run scripts/live_osnma.py --host-pvt \
        --pubkey ./keys/upstream/OSNMA_PublicKey_2026_05_13.xml --host-clock-uncertainty 1
  .--------------------------------------------------.
  |  L 8 9  //  O S N M A                  [ host ]  |
  |  raw I/NAV > root > TESLA > tag > navigation     |
  '--------------------------------------------------'
...
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E25 -> E25 / ADKD 4
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 4
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 61 / 160 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 61 / 160 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 61 / 40 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 4 / IOD None / 120 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 360 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 280 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 4 / IOD None / 80 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 80 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 120 tag bits
[ KEY  OK ] E12 / GST [1427, 37980]
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38013.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 5.6 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38014.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 8.3 m separation / 100 m threshold
[ rx   ] pages 851 / forwarded 564 / bad CRC 287
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 266/266 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 865 / forwarded 572 / bad CRC 293
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 271/271 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 881 / forwarded 583 / bad CRC 298
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 276/276 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 892 / forwarded 591 / bad CRC 301
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 281/281 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 909 / forwarded 603 / bad CRC 306
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 286/286 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 923 / forwarded 611 / bad CRC 312
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 291/291 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38015.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38016.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38017.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38018.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38019.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38020.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38021.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38022.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38023.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38024.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38025.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38026.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38027.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38028.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38029.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38030.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38031.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38032.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38033.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38034.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38035.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38036.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38037.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38038.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 20.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38039.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 20.5 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38040.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 10.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38041.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 9.2 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38042.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 10.5 m separation / 100 m threshold
[ KEY  OK ] E11 / GST [1427, 38010]
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 4
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 4
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 160 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 4 / IOD None / 160 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 40 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 4 / IOD None / 40 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 120 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 440 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 360 tag bits
[ KEY  OK ] E12 / GST [1427, 38010]
[ rx   ] pages 942 / forwarded 625 / bad CRC 317
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 296/296 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 958 / forwarded 638 / bad CRC 320
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 302/302 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 969 / forwarded 647 / bad CRC 322
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 307/307 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 989 / forwarded 659 / bad CRC 330
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 312/312 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1003 / forwarded 668 / bad CRC 335
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 317/317 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1025 / forwarded 681 / bad CRC 344
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 1/? blocks [2]
[ pvt  ] usable FA1 322/322 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38043.0] / delay 29s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38044.0] / delay 28s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38045.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38046.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38047.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38048.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38049.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38050.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38051.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38052.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38053.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38054.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38055.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38056.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38057.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38058.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38059.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38060.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38061.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38062.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38063.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38064.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38065.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38066.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38067.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38068.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 8.0 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38069.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 6.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38070.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 3.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38071.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 8.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38072.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 8.9 m separation / 100 m threshold
[ KEY  OK ] E11 / GST [1427, 38040]
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 200 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 520 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 400 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 80 tag bits
[ KEY  OK ] E12 / GST [1427, 38040]
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38073.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 8.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38074.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 6.3 m separation / 100 m threshold
[ rx   ] pages 1039 / forwarded 689 / bad CRC 350
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 3/? blocks [2, 3, 4]
[ pvt  ] usable FA1 327/327 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1060 / forwarded 701 / bad CRC 359
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 3/? blocks [2, 3, 4]
[ pvt  ] usable FA1 332/332 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1073 / forwarded 710 / bad CRC 363
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 3/? blocks [2, 3, 4]
[ pvt  ] usable FA1 337/337 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1091 / forwarded 723 / bad CRC 368
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 3/? blocks [2, 3, 4]
[ pvt  ] usable FA1 342/342 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1105 / forwarded 732 / bad CRC 373
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 3/? blocks [2, 3, 4]
[ pvt  ] usable FA1 347/347 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1122 / forwarded 745 / bad CRC 377
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 3/? blocks [2, 3, 4]
[ pvt  ] usable FA1 352/352 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38075.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38076.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38077.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38078.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38079.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38080.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38081.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38082.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38083.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38084.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38085.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38086.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38087.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38088.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38089.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38090.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38091.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38092.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38093.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38094.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38095.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38096.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38097.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38098.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 5.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38099.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 6.3 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38100.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 4.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38101.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 5.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38102.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 4.6 m separation / 100 m threshold
[ KEY  OK ] E11 / GST [1427, 38070]
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 4
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 4
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 240 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 4 / IOD None / 200 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 120 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 4 / IOD None / 80 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 600 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 480 tag bits
[ KEY  OK ] E12 / GST [1427, 38070]
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38103.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 4.9 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38104.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 9.8 m separation / 100 m threshold
[ rx   ] pages 1133 / forwarded 753 / bad CRC 380
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [2, 3, 4, 5]
[ pvt  ] usable FA1 357/357 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1155 / forwarded 768 / bad CRC 387
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [2, 3, 4, 5]
[ pvt  ] usable FA1 362/362 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1170 / forwarded 778 / bad CRC 392
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [2, 3, 4, 5]
[ pvt  ] usable FA1 367/367 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1189 / forwarded 791 / bad CRC 398
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [2, 3, 4, 5]
[ pvt  ] usable FA1 372/372 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1202 / forwarded 801 / bad CRC 401
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [2, 3, 4, 5]
[ pvt  ] usable FA1 377/377 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1222 / forwarded 816 / bad CRC 406
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [2, 3, 4, 5]
[ pvt  ] usable FA1 382/382 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38105.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38106.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38107.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38108.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38109.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38110.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38111.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38112.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38113.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38114.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38115.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38116.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38117.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38118.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38119.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38120.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38121.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38122.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38123.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38124.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38125.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38126.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38127.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38128.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 10.2 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38129.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 7.5 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38130.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 8.2 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38131.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 2.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38132.0] / delay 0s / range measurements unauthenticated
[ KEY  OK ] E25 / GST [1427, 38100]
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 280 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 680 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 560 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 160 tag bits
[ KEY  OK ] E11 / GST [1427, 38100]
[ KEY  OK ] E12 / GST [1427, 38100]
[ fix  ] CORROBORATED / 2.3 m separation / 100 m threshold
[ rx   ] pages 1238 / forwarded 826 / bad CRC 412
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [2, 3, 4, 5, 6]
[ pvt  ] usable FA1 387/387 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1255 / forwarded 841 / bad CRC 414
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [2, 3, 4, 5, 6]
[ pvt  ] usable FA1 392/392 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1266 / forwarded 851 / bad CRC 415
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [2, 3, 4, 5, 6]
[ pvt  ] usable FA1 397/397 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1284 / forwarded 866 / bad CRC 418
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [2, 3, 4, 5, 6]
[ pvt  ] usable FA1 402/402 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1298 / forwarded 876 / bad CRC 422
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [2, 3, 4, 5, 6]
[ pvt  ] usable FA1 407/407 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1316 / forwarded 891 / bad CRC 425
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [2, 3, 4, 5, 6]
[ pvt  ] usable FA1 412/412 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38133.0] / delay 29s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.3 / GST [1427, 38134.0] / delay 28s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38135.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38136.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38137.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38138.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38139.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38140.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38141.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38142.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38143.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38144.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38145.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38146.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38147.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38148.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38149.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38150.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38151.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38152.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38153.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38154.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38155.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38156.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38157.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38158.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 32.2 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38159.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 31.3 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38160.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 32.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38161.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 33.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38162.0] / delay 0s / range measurements unauthenticated
[ KEY  OK ] E25 / GST [1427, 38130]
[ TAG  OK ] E25 -> E25 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 12
[ TAG  OK ] E25 -> E25 / ADKD 4
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 4
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 4
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E25 / ADKD 12 / IOD 61 / 40 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 12 / IOD 61 / 40 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 4 / IOD None / 120 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 320 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 4 / IOD None / 240 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 200 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 4 / IOD None / 120 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 760 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 640 tag bits
[ KEY  OK ] E11 / GST [1427, 38130]
[ KEY  OK ] E12 / GST [1427, 38130]
[ fix  ] CORROBORATED / 39.0 m separation / 100 m threshold
[ rx   ] pages 1331 / forwarded 901 / bad CRC 430
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 6/? blocks [2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 417/417 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1348 / forwarded 916 / bad CRC 432
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 6/? blocks [2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 422/422 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1362 / forwarded 926 / bad CRC 436
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 6/? blocks [2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 427/427 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1383 / forwarded 941 / bad CRC 442
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 6/? blocks [2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 432/432 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1401 / forwarded 956 / bad CRC 445
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 6/? blocks [2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 438/438 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1418 / forwarded 965 / bad CRC 453
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 6/? blocks [2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 443/443 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38163.0] / delay 29s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38164.0] / delay 28s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38165.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38166.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38167.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38168.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38169.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38170.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38171.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38172.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38173.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38174.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38175.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38176.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38177.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38178.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38179.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38180.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38181.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38182.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38183.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38184.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38185.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38186.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38187.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38188.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 5.7 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38189.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 15.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38190.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 13.5 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38191.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 15.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38192.0] / delay 0s / range measurements unauthenticated
[ KEY  OK ] E25 / GST [1427, 38160]
[ TAG  OK ] E25 -> E25 / ADKD 12
[ TAG  OK ] E25 -> E16 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 12
[ TAG  OK ] E11 -> E10 / ADKD 12
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E25 -> E16 / ADKD 0
[ TAG  OK ] E25 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E25 / ADKD 12 / IOD 61 / 80 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 12 / IOD 57 / 40 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 12 / IOD 61 / 80 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 12 / IOD 59 / 40 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 160 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 760 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 880 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 360 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 240 tag bits
[ KEY  OK ] E11 / GST [1427, 38160]
[ fix  ] CORROBORATED / 23.8 m separation / 100 m threshold
[ rx   ] pages 1436 / forwarded 980 / bad CRC 456
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 7/8 blocks [0, 2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 448/448 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1450 / forwarded 990 / bad CRC 460
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 7/8 blocks [0, 2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 453/453 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1466 / forwarded 1003 / bad CRC 463
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 7/8 blocks [0, 2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 458/458 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1480 / forwarded 1012 / bad CRC 468
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 7/8 blocks [0, 2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 463/463 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1498 / forwarded 1025 / bad CRC 473
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 7/8 blocks [0, 2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 468/468 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1510 / forwarded 1032 / bad CRC 478
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 7/8 blocks [0, 2, 3, 4, 5, 6, 7]
[ pvt  ] usable FA1 473/473 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38193.0] / delay 29s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38194.0] / delay 28s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38195.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38196.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38197.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38198.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38199.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38200.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38201.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38202.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38203.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38204.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38205.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38206.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38207.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38208.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38209.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38210.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38211.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38212.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38213.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38214.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38215.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38216.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38217.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38218.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 20.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38219.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 31.9 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38220.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 20.3 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38221.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 25.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38222.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 27.6 m separation / 100 m threshold
[ KEY  OK ] E11 / GST [1427, 38190]
[ TAG  OK ] E25 -> E25 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 12
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E25 -> E25 / ADKD 4
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 4
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 4
[ TAG  OK ] E25 -> E16 / ADKD 0
[ TAG  OK ] E25 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E25 / ADKD 12 / IOD 61 / 120 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 12 / IOD 61 / 120 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 200 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 4 / IOD None / 160 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 400 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 4 / IOD None / 280 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 280 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 4 / IOD None / 160 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 880 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 1000 tag bits
[ ROOT OK ] PKID 2 / chain 1 -- waiting for navigation authentication
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38223.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 23.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38224.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 22.7 m separation / 100 m threshold
[ rx   ] pages 1528 / forwarded 1044 / bad CRC 484
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25]
[ pvt  ] usable FA1 478/478 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1539 / forwarded 1052 / bad CRC 487
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25]
[ pvt  ] usable FA1 483/483 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1559 / forwarded 1067 / bad CRC 492
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25]
[ pvt  ] usable FA1 488/488 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1570 / forwarded 1077 / bad CRC 493
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25]
[ pvt  ] usable FA1 493/493 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1586 / forwarded 1092 / bad CRC 494
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25]
[ pvt  ] usable FA1 498/498 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1601 / forwarded 1102 / bad CRC 499
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25]
[ pvt  ] usable FA1 503/503 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38225.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38226.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38227.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38228.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38229.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38230.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38231.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38232.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38233.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38234.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38235.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38236.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38237.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38238.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38239.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38240.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38241.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38242.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38243.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38244.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38245.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38246.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38247.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38248.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 3.9 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38249.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 5.8 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38250.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 7.7 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38251.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 6.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38252.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 16.6 m separation / 100 m threshold
[ KEY  OK ] E25 / GST [1427, 38220]
[ TAG  OK ] E25 -> E16 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 12
[ TAG  OK ] E11 -> E10 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E25 -> E16 / ADKD 0
[ TAG  OK ] E25 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E16 / ADKD 12 / IOD 57 / 80 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 12 / IOD 62 / 40 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 12 / IOD 59 / 80 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 440 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 1080 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 1000 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 320 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 240 tag bits
[ KEY  OK ] E11 / GST [1427, 38220]
[ KEY  OK ] E12 / GST [1427, 38220]
[ rx   ] pages 1618 / forwarded 1117 / bad CRC 501
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 2/? blocks [1, 7]
[ pvt  ] usable FA1 508/508 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1631 / forwarded 1127 / bad CRC 504
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 2/? blocks [1, 7]
[ pvt  ] usable FA1 513/513 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1649 / forwarded 1142 / bad CRC 507
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 2/? blocks [1, 7]
[ pvt  ] usable FA1 518/518 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1663 / forwarded 1152 / bad CRC 511
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 2/? blocks [1, 7]
[ pvt  ] usable FA1 523/523 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1679 / forwarded 1167 / bad CRC 512
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 2/? blocks [1, 7]
[ pvt  ] usable FA1 528/528 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1693 / forwarded 1177 / bad CRC 516
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 2/? blocks [1, 7]
[ pvt  ] usable FA1 533/533 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38253.0] / delay 29s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38254.0] / delay 28s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38255.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38256.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38257.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38258.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38259.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38260.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38261.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38262.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38263.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38264.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38265.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38266.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38267.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.4 / GST [1427, 38268.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38269.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38270.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38271.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38272.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38273.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38274.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38275.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38276.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38277.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38278.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 50.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38279.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 48.0 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38280.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 37.9 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38281.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 37.5 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38282.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 38.6 m separation / 100 m threshold
[ KEY  OK ] E11 / GST [1427, 38250]
[ TAG  OK ] E25 -> E25 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 12
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E25 -> E25 / ADKD 4
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E11 / ADKD 4
[ TAG  OK ] E25 -> E16 / ADKD 0
[ TAG  OK ] E25 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ NAV AUTHENTICATED ] E25 / ADKD 12 / IOD 62 / 40 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 12 / IOD 62 / 80 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 280 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 4 / IOD None / 200 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 480 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 4 / IOD None / 320 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 1080 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 1160 tag bits
[ KEY  OK ] E12 / GST [1427, 38250]
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38283.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 40.3 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38284.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 46.7 m separation / 100 m threshold
[ rx   ] pages 1712 / forwarded 1190 / bad CRC 522
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [1, 2, 3, 7]
[ pvt  ] usable FA1 538/538 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] NO_FIX / agreement expired
[ rx   ] pages 1727 / forwarded 1198 / bad CRC 529
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [1, 2, 3, 7]
[ pvt  ] usable FA1 543/543 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1742 / forwarded 1211 / bad CRC 531
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [1, 2, 3, 7]
[ pvt  ] usable FA1 548/548 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1753 / forwarded 1219 / bad CRC 534
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [1, 2, 3, 7]
[ pvt  ] usable FA1 553/553 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ rx   ] pages 1772 / forwarded 1231 / bad CRC 541
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 4/? blocks [1, 2, 3, 7]
[ pvt  ] usable FA1 558/558 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38285.0] / delay 27s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38286.0] / delay 26s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38287.0] / delay 25s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38288.0] / delay 24s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38289.0] / delay 23s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38290.0] / delay 22s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38291.0] / delay 21s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38292.0] / delay 20s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38293.0] / delay 19s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38294.0] / delay 18s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38295.0] / delay 17s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38296.0] / delay 16s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38297.0] / delay 15s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38298.0] / delay 14s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38299.0] / delay 13s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38300.0] / delay 12s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38301.0] / delay 11s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38302.0] / delay 10s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38303.0] / delay 9s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38304.0] / delay 8s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38305.0] / delay 7s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38306.0] / delay 6s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38307.0] / delay 5s / range measurements unauthenticated
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38308.0] / delay 4s / range measurements unauthenticated
[ fix  ] CORROBORATED / 12.7 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38309.0] / delay 3s / range measurements unauthenticated
[ fix  ] CORROBORATED / 12.6 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38310.0] / delay 2s / range measurements unauthenticated
[ fix  ] CORROBORATED / 15.6 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38311.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 12.4 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38312.0] / delay 0s / range measurements unauthenticated
[ KEY  OK ] E11 / GST [1427, 38280]
[ TAG  OK ] E11 -> E11 / ADKD 12
[ TAG  OK ] E11 -> E10 / ADKD 12
[ TAG  OK ] E11 -> E11 / ADKD 0
[ TAG  OK ] E11 -> E10 / ADKD 0
[ TAG  OK ] E11 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E12 / ADKD 0
[ TAG  OK ] E12 -> E16 / ADKD 0
[ TAG  OK ] E12 -> E10 / ADKD 0
[ TAG  OK ] E25 -> E25 / ADKD 0
[ TAG  OK ] E25 -> E16 / ADKD 0
[ TAG  OK ] E25 -> E10 / ADKD 0
[ NAV AUTHENTICATED ] E11 / ADKD 12 / IOD 62 / 120 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 12 / IOD 59 / 120 tag bits
[ NAV AUTHENTICATED ] E11 / ADKD 0 / IOD 62 / 520 tag bits
[ NAV AUTHENTICATED ] E10 / ADKD 0 / IOD 59 / 1280 tag bits
[ NAV AUTHENTICATED ] E16 / ADKD 0 / IOD 57 / 1200 tag bits
[ NAV AUTHENTICATED ] E12 / ADKD 0 / IOD 62 / 360 tag bits
[ NAV AUTHENTICATED ] E25 / ADKD 0 / IOD 62 / 320 tag bits
[ KEY  OK ] E12 / GST [1427, 38280]
[ rx   ] pages 1795 / forwarded 1243 / bad CRC 552
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [1, 2, 3, 4, 7]
[ pvt  ] usable FA1 564/564 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
[ fix  ] CORROBORATED / 12.1 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38313.0] / delay 1s / range measurements unauthenticated
[ fix  ] CORROBORATED / 11.5 m separation / 100 m threshold
[ HOST PVT / AUTH NAV ] [coordinates and height redacted] / 5 Galileo / PDOP 10.5 / GST [1427, 38314.0] / delay 0s / range measurements unauthenticated
[ fix  ] CORROBORATED / 13.2 m separation / 100 m threshold
[ rx   ] pages 1807 / forwarded 1251 / bad CRC 556
[ nma  ] STARTED / authenticated CED satellites [10, 11, 12, 16, 25] / DSM 3: 5/? blocks [1, 2, 3, 4, 7]
[ pvt  ] usable FA1 569/569 / authenticated CED [10, 11, 12, 16, 25] / solution computed using authenticated navigation; ranges remain unauthenticated
```

## References

- Conflict Armament Research documented the use of widely available electronics in recovered missiles and UAVs. [Evidencing commercial components in missiles and UAVs](https://storymaps.arcgis.com/stories/288b05993eb041c289fb3749b4e1d4cf), July 2025.
- UN human rights monitors documented civilian harm and damage to infrastructure in Ukraine from June to November 2026. [UN Human Rights Monitoring Mission in Ukraine report summary](https://ukraine.ohchr.org/en/In-Ukraine-Civilian-Harm-Highest-since-2022-New-UN-Human-Rights-Report-Finds), December 2026.
- A treasurable resource for following GNSS research, with session listings and abstracts on receiver design, interference, spoofing, and resilient navigation. [Institute of Navigation International Technical Meeting program](https://www.ion.org/itm/program.cfm)
- Observer Research Foundation: Soumya Awasthi, [Securing India's Skies: Countering the Threat of GPS Spoofing and Hybrid Warfare](https://www.orfonline.org/expert-speak/securing-india-s-skies-countering-the-threat-of-gps-spoofing-and-hybrid-warfare)
- IATA: [IATA Releases 2025 Safety Report](https://www.iata.org/en/pressroom/2026-releases/2026-03-09-01/), 9 March 2026
- IATA: [Media Briefing Safety & Operations, AGM 2026](https://www.iata.org/en/iata-repository/pressroom/presentations/media-briefing-safety-operations-agm-2026/)
- EASA and EUROCONTROL: [Joint Action Plan to ensure safe operations during GNSS interference events](https://www.easa.europa.eu/en/newsroom-and-events/press-releases/easa-and-eurocontrol-publish-joint-action-plan-ensure-safe-operations-during-gnss-interference), March 2026
- EASA: [Safety Information Bulletin 2022-02R4, Global Navigation Satellite System Outage and Alterations](https://ad.easa.europa.eu/blob/EASA_SIB_2022_02R4.pdf/SIB_2022-02R4_1), 3 July 2026
- Airports Authority of India / ICAO APAC: [India's Preparedness for Mitigation of GNSS RFI](https://www.icao.int/sites/default/files/APAC/Meetings/2026/SAIOSEACG5/Papers/A4%20Flimsy03_India-s-Preparedness-for-Mitigation-of-GNSS-RFI-India.pdf), SAIOSEACG/5, January 2026
- Ministry of Civil Aviation, Government of India: [Lok Sabha Unstarred Question No. 3233, Interference with GPS Signals Affecting Civil Aviation Operations](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/187/AU3233_OJcXSG.pdf?source=lsapps), 12 March 2026
- FAA: [GPS and GNSS Interference Resource Guide](https://www.faa.gov/about/office_org/headquarters_offices/avs/offices/afx/afs/afs400/afs410/GNSS/GPS_GNSS_Interference_Resource_Guide.pdf), 2026
- CSIS Aerospace Security Project: [Challenges to Security in Space 2026](https://aerospace.csis.org/wp-content/uploads/2026/10/Challenges_Security_Space_2026.pdf)
- Atlantic Council: [Countering Russian Escalation in Space](https://www.atlanticcouncil.org/wp-content/uploads/2026/01/countering-russian-escalation-in-space.pdf), January 2026
- RUSI: [GPS jamming: The invisible battle in the Middle East](https://www.rusi.org/news-and-comment/in-the-news/gps-jamming-invisible-battle-middle-east), 10 March 2026
- ICAO: [Aviation Safety and Security Concerns Regarding Interference to GNSS](https://www.icao.int/sites/default/files/Meetings/2024/AN-CONF-14/WP/wp_063_en.pdf), AN-Conf/14-WP/63, 2024
- Airports Authority of India / ICAO APAC: [GNSS RFI in India: Challenges, Regulations, and Analysis thereof](https://www.icao.int/sites/default/files/APAC/Meetings/2025/2025%20ICAO%20APAC%20Radio%20Navigation%20Symposium%20%20Radio%20N/6-Addressing%20GNSS%20RFI-Challenges/SP04-GNSS-RFI-in-India-Challenges-Regulations-and-Analysis-thereof.pdf)
- *The Hindu*: [Several airlines operating aircraft in and around Amritsar report GPS interference: Government](https://www.thehindu.com/news/national/several-airlines-operating-aircraft-in-and-around-amritsar-report-gps-interference-government/article69354141.ece)
- OPSGROUP: [GPS Spoofing Workgroup Final Report](https://ops.group/dashboard/wp-content/uploads/2024/09/GPS-Spoofing-Final-Report-OPSGROUP-WG-OG24.pdf), September 2024
- *The Times of India*: [Explained: What is GPS spoofing and how it disrupted Delhi flights](https://timesofindia.indiatimes.com/city/delhi/explained-what-is-gps-spoofing-and-how-it-disrupted-delhi-flights/articleshow/125121593.cms)
- Shieldworkz: [Deciphering the coordinated GPS spoofing attacks on Indian airports](https://shieldworkz.com/blogs/deciphering-the-coordinated-gps-spoofing-attacks-on-indian-airports)
- [@itsarnavb on X](https://x.com/itsarnavb/status/1856382430715724019) - DIY Faraday Cage
- Stiftung Wissenschaft und Politik: [India's Space Policy](https://www.swp-berlin.org/en/publication/indias-space-policy)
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
- OSNMAlib: [Open-source Galileo OSNMA library](https://osnmalib.eu/)
- EU Agency for the Space Programme (GSC): [Receivers implementing Galileo OSNMA](https://www.gsc-europa.eu/support-to-developers/galileo-compatible-devices/receivers-implementing-galileo-osnma)
- Department of Telecommunications (DoT), Government of India / PIB: [Advisory on Proper Use of Wireless Jammer and Booster/Repeater](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1839030), 4 July 2022
- Mark L. Psiaki and Todd E. Humphreys: [GNSS Spoofing and Detection](https://doi.org/10.1109/JPROC.2016.2526658), *Proceedings of the IEEE*, Vol. 104, No. 6, pp. 1258–1270, June 2016
- Daniel P. Shepard, Todd E. Humphreys, and Aaron A. Fansler: [Evaluation of the Vulnerability of Phasor Measurement Units to GPS Spoofing Attacks](https://doi.org/10.1016/j.ijcip.2012.09.003), *International Journal of Critical Infrastructure Protection*, Vol. 5, Issues 3–4, pp. 146–153, December 2012
- Ravi Kant Sharma, John Owens, and Kevin Kiernan (Ericsson): [GNSS Spoofing Detection in TDD Networks: A 3GPP Standards-Based Security Framework](https://arxiv.org/abs/2607.11398), arXiv:2607.11398, July 2026
- Tibor Wührl, Márk Tamás Baross, Sándor Gyányi, and Péter János Varga: [5G Synchronization Problems with GNSS Interference](https://doi.org/10.1109/CANDO-EPE60507.2023.10417998), *2023 IEEE 6th International Conference and Workshop Óbuda on Electrical and Power Engineering (CANDO-EPE)*, 2023
- Katarina Radoš, Marta Brkić, and Dinko Begušić: [Recent Advances on Jamming and Spoofing Detection in GNSS](https://doi.org/10.3390/s24134210), *Sensors*, Vol. 24, No. 13, 4210, June 2024
- Lu Bai, Chao Sun, Andrew G. Dempster, Hongbo Zhao, and Wenquan Feng: [GNSS Spoofing Detection and Mitigation With a Single 5G Base Station Aiding](https://doi.org/10.1109/TAES.2024.3382074), *IEEE Transactions on Aerospace and Electronic Systems*, 2024
- Ali Khalajmehrabadi, Nikolaos Gatsis, David Akopian, and Ahmad F. Taha: [Real-Time Rejection and Mitigation of Time Synchronization Attacks on the Global Positioning System](https://doi.org/10.1109/TIE.2017.2787581), *IEEE Transactions on Industrial Electronics*, 2018
- U.S. Government Accountability Office: [GAO-14-15, GPS Disruptions: Efforts to Assess Risks to Critical Infrastructure and Coordinate Agency Actions Should Be Enhanced](https://www.gao.gov/products/gao-14-15), 6 November 2013
- Jian Yao, Michael A. Lombardi, Andrew N. Novick, Bijunath Patla, Jeff A. Sherman, and Victor S. Zhang (NIST): [The Effects of the January 2016 UTC Offset Anomaly on GPS-Controlled Clocks Monitored at NIST](https://doi.org/10.33012/2017.14989), *Proceedings of the 48th Annual ION PTTI Meeting*, January 2017
- NIST: [NIST IR 8323 Rev. 1, Foundational PNT Profile: Applying the Cybersecurity Framework for the Responsible Use of Positioning, Navigation, and Timing (PNT) Services](https://csrc.nist.gov/pubs/ir/8323/r1/final), January 2023
- CISA: [Time Guidance for Network Operators, Chief Information Officers, and Chief Information Security Officers](https://www.cisa.gov/resources-tools/resources/time-guidance-network-operators-cios-cisos)
