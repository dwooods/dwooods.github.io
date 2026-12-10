---
title: "Mantel"
navTitle: "Overview"
kicker: "Built with Claude · Open source"
tagline: "The kitchen screen that runs our family: who's where, what's for dinner, our photos, our music and the thermostat, all on one wall."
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

{{< head id="see-it-working" eyebrow="In action" title="Watch our wall at work" >}}

{{< clips >}}
{{< clip src="1-week-with-dinner" caption="Who's where, and what's for dinner." >}}
{{< clip src="2-slideshow" caption="Photos take over when the calendar's quiet." >}}
{{< clip src="3a-phone-add-event" caption="Anyone can add to it from their phone." >}}
{{< /clips >}}

<div class="mantel-badges"><span>No new subscription</span><span>Photos stay home</span><span>No app to install</span><span>Open source</span></div>

{{< head id="what-it-does" eyebrow="Features" title="One wall, nine jobs" sub="Tap any tile for the details." >}}

{{< tiles >}}
{{< tile label="Calendar and meals" title="Seeing who's where" img="/images/mantel/tile-calendar.jpg" href="/mantel/features/#calendar" >}}Everyone's week and every dinner in one glance. Add something and see it before it saves.{{< /tile >}}
{{< tile label="Photos" title="Reliving our favorite moments" img="/images/mantel/tile-photos.jpg" href="/mantel/features/#photos-and-the-slideshow" >}}When the calendar goes quiet, the family photos take over the wall.{{< /tile >}}
{{< tile label="Notes by text" title="Texting the kitchen" img="/images/mantel/tile-notes.jpg" href="/mantel/features/#notes-from-texts" >}}Send a text and it lands on today as a sticky note.{{< /tile >}}
{{< tile label="Kitchen timers" title="Juggling three pots" img="/images/mantel/tile-timers.jpg" href="/mantel/features/#kitchen-timers" >}}Up to three at once, floating over everything. Start one right from dinner.{{< /tile >}}
{{< tile label="Weather" title="Grabbing the right jacket" img="/images/mantel/tile-weather.jpg" href="/mantel/features/#weather" >}}The forecast, any alerts, and whether you'll need a jacket.{{< /tile >}}
{{< tile label="House" title="Dimming the lights from the couch" img="/images/mantel/tile-house.jpg" href="/mantel/features/#house" >}}Turn up the heat or switch off the lights with one tap.{{< /tile >}}
{{< tile label="Apps and music" title="Dancing while we cook" img="/images/mantel/tile-apps.jpg" href="/mantel/features/#apps-and-music" >}}Spotify, Pandora, Plex or Prime Video while dinner cooks. The music keeps going behind the calendar.{{< /tile >}}
{{< tile label="Holiday themes" title="Decorating for every holiday" img="/images/mantel/tile-holiday.jpg" href="/mantel/features/#holiday-themes" >}}The wall dresses up for the holidays all on its own.{{< /tile >}}
{{< tile label="Phone app" title="Taking the wall with us" img="/images/mantel/tile-phone.jpg" href="/mantel/features/#the-phone-app" >}}Add events and meals from anywhere. No app store, just sign in.{{< /tile >}}
{{< /tiles >}}

{{< admonition type="note" title="Good to know" open=true >}}
Events and meals live in Skylight, a family calendar app. The calendar is free; meals are part of Skylight Plus, which we pay for. Mantel adds the extras on top. Skylight has no official API, so Mantel uses [skylight-mcp](https://github.com/dwooods/skylight-mcp), a reverse-engineered client I also wrote, and it can break whenever Skylight changes. It's one Skylight integration, used two ways: the same package runs as an MCP server for Duet, Claude's AI assistant, which [plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/), and as a library inside Mantel's code. It is not two separate integrations. Built for one family's wall: not for sale, no installer, no support. To build one you'll need a terminal, a few cloud accounts and a domain; see [Hardware and setup](/mantel/setup/).
{{< /admonition >}}

{{< head id="explore-mantel" eyebrow="Go deeper" title="Want the whole story?" >}}

{{< tiles cards >}}
{{< tile title="Hardware and setup" href="/mantel/setup/" icon="fa-solid fa-screwdriver-wrench" cta="See the parts" >}}A Raspberry Pi 5, a 15.6 inch touchscreen, the printed cradle and Pi case, and the accounts it takes.{{< /tile >}}
{{< tile title="Build story" href="/mantel/story/" icon="fa-solid fa-book-open" cta="Read the story" >}}Five weeks with Claude: how it came together, the calls I made, and the lessons worth borrowing.{{< /tile >}}
{{< tile title="Under the hood" href="/mantel/under-the-hood/" icon="fa-solid fa-diagram-project" cta="See how it works" >}}The architecture and how each feature flows, for builders.{{< /tile >}}
{{< tile title="Get the code" href="https://github.com/dwooods/mantel" icon="fa-brands fa-github" cta="Open on GitHub" >}}Open source under MIT. Read Hardware and setup first: some things are hard-coded for our house.{{< /tile >}}
{{< /tiles >}}

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the build story" secondaryHref="/mantel/story/" >}}
