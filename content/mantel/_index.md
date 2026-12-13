---
title: "Mantel"
navTitle: "Overview"
kicker: "Mantel · Built with Claude · Open source"
heroTitle: "Your family’s week, <span>at a glance.</span>"
heroClip: "1-week-with-dinner"
heroChips:
  - { label: "Skylight calendar", icon: "fa-regular fa-calendar", href: "/mantel/features/#calendar" }
  - { label: "Meals", icon: "fa-solid fa-utensils", href: "/mantel/features/#meals" }
  - { label: "Photos", icon: "fa-regular fa-image", href: "/mantel/features/#photos-and-the-slideshow" }
  - { label: "Thermostat", icon: "fa-solid fa-temperature-half", href: "/mantel/features/#house" }
  - { label: "Doorbell", icon: "fa-regular fa-bell", href: "/mantel/under-the-hood/#the-doorbell" }
heroNote: "Works with your Skylight account. Open source; you build it on a Raspberry Pi 5."
tagline: "The kitchen screen that runs your family: who's where, what's for dinner, your photos, your music and the thermostat, all on one screen."
description: "A family digital calendar and photo display on a Raspberry Pi touchscreen, built with Claude."
weight: 1
type: mantel
draft: false
date: 2026-12-12
toc: false
outputs: ["HTML"]
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

{{< head id="see-it-working" eyebrow="In action" title="Watch Mantel at work" >}}

![Mantel on the kitchen counter, showing the week view with dinner on each day](/images/mantel/mantel-counter-week.jpg "Mantel on our kitchen counter, in demo mode with a made-up family.")

{{< clips >}}
{{< clip src="2-slideshow" caption="Photos take over when the calendar's quiet." >}}
{{< clip src="3a-phone-add-event" caption="Anyone can add to it from their phone." >}}
{{< /clips >}}

<div class="mantel-badges"><span>No new subscription</span><span>Your photos, your storage</span><span>No app to install</span><span>Open source</span></div>

{{< head id="what-it-does" eyebrow="Features" title="One screen, nine jobs" sub="Tap any tile for the details." >}}

{{< tiles >}}
{{< tile label="Calendar and meals" title="Seeing who's where" img="/images/mantel/tile-calendar.jpg" href="/mantel/features/#calendar" >}}Everyone's week and every dinner in one glance. Add something and see it before it saves.{{< /tile >}}
{{< tile label="Photos" title="Reliving your favorite moments" img="/images/mantel/tile-photos.jpg" href="/mantel/features/#photos-and-the-slideshow" >}}When the calendar goes quiet, the family photos take over the screen.{{< /tile >}}
{{< tile label="Notes by text" title="Texting the kitchen" img="/images/mantel/tile-notes.jpg" href="/mantel/features/#notes-from-texts" >}}Send a text and it lands on today as a sticky note.{{< /tile >}}
{{< tile label="Kitchen timers" title="Juggling three pots at once" img="/images/mantel/tile-timers.jpg" href="/mantel/features/#kitchen-timers" >}}Up to three at once, floating over everything. Start one right from dinner.{{< /tile >}}
{{< tile label="Weather" title="Grabbing the right jacket" img="/images/mantel/tile-weather.jpg" href="/mantel/features/#weather" >}}The forecast, any alerts, and whether you'll need a jacket.{{< /tile >}}
{{< tile label="House" title="Dimming the lights without getting up" img="/images/mantel/tile-house.jpg" href="/mantel/features/#house" >}}Turn up the heat or switch off the lights with one tap.{{< /tile >}}
{{< tile label="Apps and music" title="Dancing while you cook" img="/images/mantel/tile-apps.jpg" href="/mantel/features/#apps-and-music" >}}Spotify, Pandora, Plex or Prime Video while dinner cooks. The music keeps going behind the calendar.{{< /tile >}}
{{< tile label="Holiday themes" title="Decorating for every holiday" img="/images/mantel/tile-holiday.jpg" href="/mantel/features/#holiday-themes" >}}Mantel dresses up for the holidays all on its own.{{< /tile >}}
{{< tile label="Mantel on your phone" title="Taking Mantel with you" img="/images/mantel/tile-phone.jpg" href="/mantel/features/#the-phone-app" >}}Add events and meals from anywhere. No app store, just sign in.{{< /tile >}}
{{< /tiles >}}

{{< admonition type="note" title="Good to know" open=true >}}
Runs on Skylight through [skylight-mcp](https://github.com/dwooods/skylight-mcp), a reverse-engineered client. The limits are in the [FAQ](/mantel/faq/).
{{< /admonition >}}

{{< head id="explore-mantel" eyebrow="Go deeper" title="Want the whole story?" >}}

{{< tiles cards >}}
{{< tile title="Build your own" href="/mantel/setup/" icon="fa-solid fa-screwdriver-wrench" cta="See the parts" >}}A Raspberry Pi 5, a 15.6 inch touchscreen, the printed cradle and Pi case, and the accounts it takes.{{< /tile >}}
{{< tile title="Under the hood" href="/mantel/under-the-hood/" icon="fa-solid fa-diagram-project" cta="See how it works" >}}The architecture and how each feature flows, for builders.{{< /tile >}}
{{< tile title="The story" href="/posts/mantel-digital-calendar/" icon="fa-solid fa-book-open" cta="Read the story" >}}Why we built it, and how it came together with Claude.{{< /tile >}}
{{< tile title="Get the code" href="https://github.com/dwooods/mantel" icon="fa-brands fa-github" cta="Open on GitHub" >}}Open source under MIT. Read Build your own first: some things are hard-coded for our house.{{< /tile >}}
{{< /tiles >}}

{{< head id="whats-next" eyebrow="Coming up" title="What's next" sub="A build log, not a promise: nothing here is on the screen yet unless it says Live." >}}

{{< tiles cards >}}
{{< tile title="Today in history" label="Built, not yet on the screen" icon="fa-solid fa-landmark" >}}A one-line daily fact under the date on the screensaver, with an Off switch in Settings.{{< /tile >}}
{{< tile title="Family polls" label="Built, not yet on the screen" icon="fa-solid fa-square-poll-vertical" >}}Anyone asks from their phone ("what's for dinner Friday?"), everyone votes, and the screen shows the results live.{{< /tile >}}
{{< tile title="Daily word" label="Design stage" icon="fa-solid fa-spell-check" >}}A five-letter puzzle on the screen, one a day, typed on Mantel's own big letter pad, with a family streak board. Our own look, with a free word list (SCOWL).{{< /tile >}}
{{< tile title="Family trivia night" label="Design stage" icon="fa-solid fa-circle-question" >}}The screen shows the question, everyone answers on their phone through the family-only site, and live scores show after each round.{{< /tile >}}
{{< tile title="Arcade games, later" label="Design stage" icon="fa-solid fa-gamepad" >}}Three touch games of our own design: a lane-crossing hopper, paddle and bricks, and a city defence where you tap the sky to stop falling missiles. No emulators.{{< /tile >}}
{{< tile title="A smaller Pi" label="Planned" icon="fa-solid fa-microchip" >}}Once Pi prices come down, a [4 GB Pi 5](/mantel/faq/#can-i-use-a-pi-5-with-less-memory) running from a [microSD card](/mantel/faq/#what-hardware-does-it-need).{{< /tile >}}
{{< /tiles >}}

### Recently shipped

- {{< status live >}} The screen now sits on our kitchen counter, on its printed stand with the Pi case on the back.
- {{< status live >}} A CPU and temperature log that records every 30 seconds, so "why was it slow last night?" has an answer.
- {{< status live >}} Volume that stays at full when the monitor reconnects.
- {{< status live >}} Add a calendar by link from any phone.
- {{< status live >}} Security hardening on the Pi itself, following the checklist in [Build your own](/mantel/setup/).

How the games and trivia will work on a Pi is on [Under the hood](/mantel/under-the-hood/#coming-next-under-the-hood).

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the story" secondaryHref="/posts/mantel-digital-calendar/" >}}
