---
title: "FAQ"
description: "What it costs to run, what hardware works, and what it doesn't do."
weight: 3
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

The questions people ask first.

### Is this a product I can buy?

No. It's open source (MIT) as a reference build for one family's wall, with no installer or support.

### Does it need a Skylight account?

Yes, for the calendar and meals as built. The Skylight calendar features it uses are free.

### Is it allowed? Will Skylight break it?

Skylight has no official API. The library is reverse-engineered and can stop working when Skylight changes things; using it may break Skylight's terms. The risk is yours.

### What hardware does it need?

A Raspberry Pi 5 and a 15.6 inch USB touchscreen on one 12 V supply. Everything plugs in; nothing to solder. Ours boots from an NVMe drive because I already had one; running from a microSD card is untested, and it's next on my list to try. See [Hardware and setup](/mantel/setup/).

### Can I use a Pi 5 with less memory?

Maybe, but only the 8 GB model has run it. Measured on ours in November, the browser peaked at about 1 GB with the calendar, meals and slideshow, before apps, music and the doorbell existed. That points to 2 GB for those alone. For everything the wall does now I'd suggest 4 GB, untested. On a smaller board, turn off Apps in Settings > Display and leave the doorbell off, since each opens its own browser window.

### What does it cost to run?

No monthly subscription. Running it costs close to $0 a month, because everything fits in free tiers. The one fixed cost is a domain name, about $10 a year, which texts to the wall need. The parts are a one-time cost.

### Where do my photos go?

They stay home, on the Pi (and the NAS if you have one), with a backup copy in your own Cloudflare storage. Never through Skylight or Google.

### Who can change the calendar?

Anyone at the wall (no PIN, by design) and anyone on the family's sign-in list on their phone. Every change shows a preview first.

### Does the Pi hold my passwords?

No. It holds one revocable Cloudflare token. Skylight, Google, Nest and Smart Life sign-ins stay in the cloud, each in its own box.

### Does it work offline?

Photos and the last good calendar (up to six hours, marked with its time) keep showing. Changes need the internet.

### Can it run without a NAS, smart home or streaming?

Yes. Settings > Display turns Meals, Weather, Photos, House or Apps off, and the NAS is optional.

### What doesn't it do?

On purpose: no chores or rewards, no shopping lists (we use another app), no camera, microphone or voice, no PIN on the wall, and no undo, because a confirm before delete is enough.

### Is there voice control?

No. The Pi has no microphone.
