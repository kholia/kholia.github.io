---
title: 'A 12 V Label Is Not a Safety Certificate'
date: 2026-12-04T07:00:00+05:30
draft: false
description: "A glowing mains tester on a 12 V setup raises questions about leakage, isolation, and verifiable BIS registration."
tags: [electronics, safety, power-supplies, BIS, ham-radio]
slug: 12v-adapter-mains-safety
---

While investigating an active antenna installation powered by a FEDUS-branded
12 V adapter, I received a photograph showing a conventional neon mains tester
glowing against the connected receiver's metal antenna connector.

That raises a basic question: what voltage is reaching accessible metalwork,
and how much current can it supply?

**Consumers should not need to understand power-supply leakage to expect safe
equipment.**

Smoke was also reported from the amplifier.

## Twelve volts between which points?

An adapter can deliver 12 V DC between its output terminals while both
terminals carry AC voltage relative to earth. Twelve volts across the output
does not tell us the output's voltage relative to a person touching grounded
surroundings.

Switching supplies can couple current across their isolation barrier through
transformer capacitance and safety-rated interference-suppression capacitors.
[XP Power explains this mechanism](https://www.xppower.com/de/resources/blog/overcoming-patient-leakage-current-issues).

This can produce a tester glow or a surprisingly high AC reading on a
high-impedance multimeter. Neither observation alone establishes dangerous
available current. Neither establishes safety, either. Proper touch-current and
insulation testing answer different questions from "does it output 12 V?"

I also found an Amazon review reporting approximately 50 V AC leakage and a
shock while using this adapter - Another reason to investigate rather than
dismiss the concern.

## Where is the verifiable BIS registration?

India's [BIS Compulsory Registration Scheme product
list](https://www.crsbis.in/BIS/products-bis.do) includes power adapters for IT
equipment and for audio/video equipment. The applicable category and standard
must match the actual product.

For a mains adapter sold to consumers, these are reasonable questions:

- What is its BIS registration number?
- Does the official record cover this exact model, brand, and manufacturer?
- What touch-current, insulation, and electric-strength testing supports its safety claims?
- If buyers report shocks, will the seller investigate the affected units and batches?

[BIS Care](https://www.bis.gov.in/bis-apps/?lang=en) provides R-number
verification and a complaints facility. Check the record, including its status
and model coverage. A logo in a marketplace image is not verification.

I have not verified this particular adapter's registration or compliance. These
are questions requiring evidence, not a declaration that the brand is
uncertified.

## Consumers should not be the test equipment

If an adapter gives shocks, stop using it and have it assessed. Do not use your
fingers, a screwdriver tester, or an improvised earth connection to decide
whether leakage is harmless.

Preserve the adapter label, invoice, listing, and photographs when reporting
the issue to the seller or BIS.

**"12 V DC" describes an output. It does not, by itself, establish safe
isolation from 230 V mains.** Sellers should be able to demonstrate both.

The responsibility for demonstrating product safety belongs with manufacturers
and sellers. Buyers should not have to discover a problem by getting a shock or
having the connected equipment blown.

## Pictures

![FEDUS SUS Safety 1](/images/FEDUS-SUS-Safety-1.png)

Another `FEDUS` customer experienced something eerily similar:

![FEDUS SUS Safety 2](/images/FEDUS-SUS-Safety-2.png)
