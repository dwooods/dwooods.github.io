---
title: "Mantel"
navTitle: "Overview"
kicker: "Personal project · open source reference build"
description: "A family wall calendar and photo display on a Raspberry Pi touchscreen, built with Claude."
weight: 1
type: mantel
draft: true
date: 2026-12-10
toc: false
outputs: ["HTML"]
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

A shared screen on our kitchen wall that shows the family's week at a glance: the calendar, what's for dinner, photos and the weather, plus the thermostats and lights. I built it with Claude in about five weeks, on a Raspberry Pi and a 15.6 inch touchscreen.

Events and meals live in Skylight, a family calendar app whose calendar is free. Mantel adds the extras on top.

{{< admonition type="warning" title="Unofficial, and not for sale" open=true >}}
Skylight has no official API. Mantel uses [skylight-mcp](https://github.com/dwooods/skylight-mcp), a reverse-engineered client I also wrote, so it can break whenever Skylight changes. Built for one family's wall: no installer, no support. To build one you'll need a terminal, a few cloud accounts and a domain; see [Hardware and setup](/mantel/setup/).
{{< /admonition >}}

{{< placeholder "Hero photo: the wall on its 3D-printed cradle. Waiting on the new cradle." >}}

<p class="mantel-caption">A Raspberry Pi 5 and a 15.6 inch touchscreen, on a cradle I printed.</p>

## See it working

{{< clips >}}
{{< clip src="1-week-with-dinner" caption="The week at a glance, dinner included." >}}
{{< clip src="2-slideshow" caption="Photos when nobody is looking at the calendar." >}}
{{< clip src="3a-phone-add-event" caption="The family changes it from their phones." >}}
{{< /clips >}}

## What it does

{{< tiles >}}
{{< tile title="Calendar and meals" href="/mantel/features/#calendar" >}}Week and month, add with a preview, dinner always shows.{{< /tile >}}
{{< tile title="Photos" href="/mantel/features/#photos-and-the-slideshow" >}}A slideshow when nobody is looking at the calendar.{{< /tile >}}
{{< tile title="Notes by text" href="/mantel/features/#notes-from-texts" >}}Text a number; it drops onto today as a sticky note.{{< /tile >}}
{{< tile title="Kitchen timers" href="/mantel/features/#kitchen-timers" >}}Up to three, on top of everything, started from a meal.{{< /tile >}}
{{< tile title="Weather" href="/mantel/features/#weather" >}}Today, the week, alerts, what to wear.{{< /tile >}}
{{< tile title="House" href="/mantel/features/#house" >}}Thermostats and lights, one tap.{{< /tile >}}
{{< tile title="Apps and music" href="/mantel/features/#apps-and-music" >}}Plex, Prime Video, YouTube; music plays on behind the calendar.{{< /tile >}}
{{< tile title="Holiday themes" href="/mantel/features/#holiday-themes" >}}Scenes and borders on every screen, by date.{{< /tile >}}
{{< tile title="Wall health" href="/mantel/features/#the-phone-app" >}}The phone shows the wall's own health; the early warning is still unproven.{{< /tile >}}
{{< /tiles >}}

{{< admonition type="note" title="Where Claude got it wrong" open=true >}}
The photo swipe passed every simulated test and failed on the real touchscreen. Claude wrote nearly all the code; it also needed checking. [Read the build story →](/mantel/story/)
{{< /admonition >}}

## Explore Mantel

{{< tiles cards >}}
{{< tile title="Hardware and setup" href="/mantel/setup/" >}}What you need before you start, the parts, the printed cradle and Pi case, and the accounts.{{< /tile >}}
{{< tile title="Build story" href="/mantel/story/" >}}Five weeks with Claude: what it did, where it was wrong, and the lessons.{{< /tile >}}
{{< tile title="Under the hood" href="/mantel/under-the-hood/" >}}Architecture and how each feature flows, for builders.{{< /tile >}}
{{< /tiles >}}

## What it doesn't do, on purpose

No chores or rewards. No shopping lists (we use another app). No camera, no microphone, no voice. No PIN on the wall. No undo: a confirm before delete is enough.

## Get the code

Read [Hardware and setup](/mantel/setup/) first: some things are hard-coded for our house. The code is on [GitHub](https://github.com/dwooods/mantel) (MIT).

```bash
git clone https://github.com/dwooods/mantel.git
```
