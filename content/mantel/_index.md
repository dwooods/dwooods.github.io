---
title: "Mantel"
navTitle: "Overview"
kicker: "Personal project · open source reference build"
tagline: "A shared screen on our kitchen wall that shows the family's week at a glance: the calendar, what's for dinner, photos and the weather, plus the thermostats and lights. I built it with Claude in about five weeks, on a Raspberry Pi and a 15.6 inch touchscreen."
description: "A family wall calendar and photo display on a Raspberry Pi touchscreen, built with Claude."
weight: 1
type: mantel
draft: true
date: 2026-12-10
toc: false
outputs: ["HTML"]
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

{{< placeholder "Hero photo: the wall on its 3D-printed cradle. Waiting on the new cradle." >}}

<p class="mantel-caption">A Raspberry Pi 5 and a 15.6 inch touchscreen, on a cradle I printed.</p>

Events and meals live in Skylight, a family calendar app whose calendar is free. Mantel adds the extras on top.

{{< admonition type="warning" title="Unofficial, and not for sale" open=true >}}
Skylight has no official API. Mantel uses [skylight-mcp](https://github.com/dwooods/skylight-mcp), a reverse-engineered client I also wrote, so it can break whenever Skylight changes. Built for one family's wall: no installer, no support. To build one you'll need a terminal, a few cloud accounts and a domain; see [Hardware and setup](/mantel/setup/).
{{< /admonition >}}

{{< head id="see-it-working" eyebrow="In action" title="See it working" >}}

{{< clips >}}
{{< clip src="1-week-with-dinner" caption="The week at a glance, dinner included." >}}
{{< clip src="2-slideshow" caption="Photos when nobody is looking at the calendar." >}}
{{< clip src="3a-phone-add-event" caption="The family changes it from their phones." >}}
{{< /clips >}}

{{< head id="what-it-does" eyebrow="Features" title="What it does" sub="Tap any tile for the details." >}}

{{< tiles >}}
{{< tile title="Calendar and meals" img="/images/mantel/tile-calendar.jpg" href="/mantel/features/#calendar" >}}Week and month, add with a preview, dinner always shows.{{< /tile >}}
{{< tile title="Photos" img="/images/mantel/tile-photos.jpg" href="/mantel/features/#photos-and-the-slideshow" >}}A slideshow when nobody is looking at the calendar.{{< /tile >}}
{{< tile title="Notes by text" img="/images/mantel/tile-notes.jpg" href="/mantel/features/#notes-from-texts" >}}Text a number; it drops onto today as a sticky note.{{< /tile >}}
{{< tile title="Kitchen timers" img="/images/mantel/tile-timers.jpg" href="/mantel/features/#kitchen-timers" >}}Up to three, on top of everything, started from a meal.{{< /tile >}}
{{< tile title="Weather" img="/images/mantel/tile-weather.jpg" href="/mantel/features/#weather" >}}Today, the week, alerts, what to wear.{{< /tile >}}
{{< tile title="House" img="/images/mantel/tile-house.jpg" href="/mantel/features/#house" >}}Thermostats and lights, one tap.{{< /tile >}}
{{< tile title="Apps and music" img="/images/mantel/tile-apps.jpg" href="/mantel/features/#apps-and-music" >}}Plex, Prime Video, YouTube; music plays on behind the calendar.{{< /tile >}}
{{< tile title="Holiday themes" img="/images/mantel/tile-holiday.jpg" href="/mantel/features/#holiday-themes" >}}Scenes and borders on every screen, by date.{{< /tile >}}
{{< tile title="Phone app" img="/images/mantel/tile-phone.jpg" href="/mantel/features/#the-phone-app" >}}Calendar, meals and the house from any phone. No app store: sign in and add.{{< /tile >}}
{{< /tiles >}}

{{< head id="explore-mantel" eyebrow="Go deeper" title="Explore Mantel" >}}

{{< tiles cards >}}
{{< tile title="Hardware and setup" href="/mantel/setup/" icon="fa-solid fa-screwdriver-wrench" cta="See the parts" >}}What you need before you start, the parts, the printed cradle and Pi case, and the accounts.{{< /tile >}}
{{< tile title="Build story" href="/mantel/story/" icon="fa-solid fa-book-open" cta="Read the story" >}}Five weeks with Claude: how it came together, the calls I made, and the lessons worth borrowing.{{< /tile >}}
{{< tile title="Under the hood" href="/mantel/under-the-hood/" icon="fa-solid fa-diagram-project" cta="See how it works" >}}The architecture and how each feature flows, for builders.{{< /tile >}}
{{< tile title="Get the code" href="https://github.com/dwooods/mantel" icon="fa-brands fa-github" cta="Open on GitHub" >}}Open source under MIT. Read Hardware and setup first: some things are hard-coded for our house.{{< /tile >}}
{{< /tiles >}}
