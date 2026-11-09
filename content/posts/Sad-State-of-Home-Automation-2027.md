---
title: "Sad State of Home Automation (2027)"
date: 2026-12-25
description: "A Tapo S200B button, a Zebronics switch, and how a tiny C daemon on an always-on MikroTik hEX S finally made them talk."
draft: false
tags:
- Smart Home
- Tapo
- MikroTik
- Hacking
- Rant
---

It is 2027, and I own a small wireless button from TP-Link and a smart switch
from Zebronics. I want pressing one to toggle the other.

That is the entire requirement.

Somehow this still requires a tour through broken APIs, vendor clouds, a
MikroTik container, and an ARMv5 soft-float build toolchain. Home automation
is not in a sad state because the hardware is bad. It is in a sad state
because the integrations are held together with vendor clouds and forgotten
event endpoints.

## Step one: ask the hub

{{< figure src="/images/Tapo-S200B.png" alt="TP-Link Tapo S200B wireless smart button" caption="Tapo S200B smart button. Photo: TP-Link." link="https://www.tapo.com/en/product/tapo-s200b-smart-switch/" width="420" >}}

The Tapo S200B is paired to an H200 hub. The obvious local path is to ask the
hub for button events. The H200's `get_trigger_logs` returns this:

```json
{"start_id":0,"logs":[],"sum":0}
```

Every time. This is a known H200 problem
([python-kasa#1699](https://github.com/python-kasa/python-kasa/issues/1699)),
and TP-Link's own forums confirm it. The button presses exist. The local API
just refuses to admit it.

Google Home was no help either. It would not accept a Tapo S200B button press
as a useful automation trigger, and in fact it does not even show this button
at all. The button is a button. The ecosystem treats it as a private feature
of its own app.

The "Works with Google Home" badge on the box is false advertising - essentially
a scam. It does not even mean "somebody can see this device in Google Home,"
because Google Home does not see this button at all. It means "some other
product in this ecosystem might show up," while the feature you bought this
button for does not work outside the vendor's own app. A button that cannot
trigger anything is just a very small, very expensive remote control.

So the local path was dead, the Google Home path was dead, and the remaining
path was Tapo's cloud event API:

```text
GET /v1/things/{thingName}/events
```

Polling that endpoint works, with the usual cloud excitement. Event `logId`
counters reset, so the bridge tracks timestamp first and `logId` second.
Long-lived connections occasionally stall, so stalled transfers retry on a
fresh connection. It is not elegant, but it works.

## Step two: talk to the other cloud

{{< figure src="/images/Zebronics-ZEB-SP110.jpg" alt="Zebronics ZEB-SP110 smart Wi-Fi plug" caption="Zebronics ZEB-SP110 smart Wi-Fi plug. Photo: Zebronics." link="https://zebronics.com/products/zeb-sp110" width="420" >}}

The target is a Zebronics ZEB-SP110 smart Wi-Fi plug living in Zeb Home. Its API is another
signed cloud API: exact regional endpoint, device IDs, gateway IDs, DP
channels, and a session envelope that must be built just right.

This part works too. After enough poking, the bridge can read the switch's
current state and publish a toggle command.

The result is a Rube Goldberg machine:

```text
S200B press
  -> H200 hub
  -> Tapo cloud events
  -> our bridge
  -> Zeb Home cloud
  -> Zebronics switch
```

All so a button can turn off a light.

## Step three: where to run the bridge?

A laptop is not a home automation component. A Raspberry Pi is another
always-on computer to buy, power, back up, update, and eventually debug. I
already have an always-on MikroTik hEX S router doing router things. That is
the obvious place to hide another daemon.

Except the hEX S 2025 is an ARMv5 soft-float device, and RouterOS containers
are their own adventure. One option was a Debian Trixie image. I tested it.
It was large, and it reproduced the exact same network problem we were
debugging, which at least proved that musl versus glibc was not the issue.

So the bridge became a small static C program linked against OpenSSL,
libcurl, and cJSON. It builds into a `FROM scratch` image of about 3.5 MB and
runs inside RouterOS with no shell, no package manager, and no userspace to
maintain.

RouterOS added the usual plot twists:

- The container was first put on a DHCP-pool address that was already leased
  to another device, causing an ARP fight and random timeouts.
- Moving it outside the DHCP pool was not enough: RouterOS kept the old
  veth address inside the container until the veth was recreated.
- DNS inside the container needed working resolvers and retry logic so a
  temporary lookup failure did not turn into a crash loop.
- The daemon needed timestamp-based event deduplication, connection retry,
  and important limits on curl timeouts.

None of this is hard individually. All of it is exhausting because every
layer thinks the problem belongs to another layer. It is the same kind of
protocol archaeology that went into
[Supporting HOPERF CMT2300A on Linux]({{< relref "Supporting-CMT2300A-On-Linux.md" >}}),
except this time the reward is a light switch.

## It works now

The bridge currently runs on the hEX S, polls the Tapo cloud every few
seconds, and toggles the Zebronics switch through Zeb Home. No extra box,
no Home Assistant install, no SD card waiting to die. Just a tiny binary
doing one job, constantly using two vendor clouds to do it.

That is the sad part. We did not make home automation local. We made it work
by leasing two clouds and hiding the glue on the router. It is the same
philosophy behind [Omnesta]({{< relref "Omnesta-A-Smart-Home-App-Under-256-KiB.md" >}}):
keep the devices you own, use the accounts you already have, and avoid
standing up another server just to toggle a switch.

## The pipe dream: local automation without the TLC

What I actually want is local home automation without running and
**maintaining** anything extra locally. No additional operating system to
administer, no extra security-patching chores, no new box that needs tender
loving care. Buying a [Home Assistant Green](https://www.home-assistant.io/green/)
and any additional radio adapters is a hardware tax I am not particularly
keen to pay. Green makes getting started easier, but it is still another
piece of equipment I own and have to look after.

Can we run Home Assistant on something that boots from a read-only image,
has no fans or moving parts, survives power cuts, and lives "forever"?
Something that draws at most 0.1-0.2 W and can be forgotten behind a switch
plate for years? That is the appliance I want: configure the button once,
then spend the next decade pressing it.

There are pieces of that idea already. Home Assistant OS has a
[read-only root filesystem](https://contributors.home-assistant.io/os/operating-system/configuration/),
and Green is fanless. But a read-only root does not make the whole system
stateless or remove the need for security updates. Green's published power
consumption is about 1.7 W idle and 3 W under load, well above that wishful
0.2 W ceiling. It does not meet the whole brief.

Perhaps the answer is a much smaller embedded controller that only runs a
few local automation rules. Even then, read-only firmware cannot magically
eliminate security maintenance. And it cannot make these particular devices
expose local interfaces their vendors have not provided. The little C bridge
on the router avoids another box, but it still has software dependencies to
patch and two clouds to depend on. The pipe dream remains local automation
with the longevity and lack of ceremony of an ordinary light switch.

Home automation in 2027 works. It just works the way a Rube Goldberg machine
works: impressively, expensively, and only if nobody stops to ask why a
button press needed a cloud round trip in the first place.
