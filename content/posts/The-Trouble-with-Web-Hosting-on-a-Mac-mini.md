---
title: "The trouble with web hosting on a Mac mini"
date: 2026-12-08
description: "My M4 Mac mini kept writing to its SSD at idle, so I moved my web hosting to an Intel N150 mini PC."
tags:
- macOS
- Self-hosting
---

My base-model M4 Mac mini kept writing to its SSD even when it was idle and
had nothing to serve. Seeing around 150 GB of writes in a week was "normal"
for my setup.

I tried the macOS tweaks from `osx-optimizer`. The idle writes persisted.
[osx-optimizer on GitHub](https://github.com/sickcodes/osx-optimizer)

I did use the following command to see where the writes were coming from:

```
sudo fs_usage -w -f filesys | grep -E "write|WrData"
```

I moved my web hosting to an Intel N150 mini PC. When it has nothing to do,
I don't see the recurring disk writes I saw on the Mac mini. That was enough
for me to switch.
