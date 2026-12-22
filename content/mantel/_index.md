---
title: "Mantel"
navTitle: "Overview"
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

{{< head id="explore-mantel" eyebrow="Go deeper" title="Explore Mantel" >}}

{{< tiles cards >}}
{{< tile title="Build your own" href="/mantel/setup/" icon="fa-solid fa-screwdriver-wrench" cta="See the parts" >}}A Raspberry Pi 5, a 15.6 inch touchscreen, the printed cradle and Pi case, and the accounts it takes.{{< /tile >}}
{{< tile title="Under the hood" href="/mantel/under-the-hood/" icon="fa-solid fa-diagram-project" cta="See how it works" >}}The architecture and how each feature flows, for builders.{{< /tile >}}
{{< tile title="The story" href="/posts/mantel-digital-calendar/" icon="fa-solid fa-book-open" cta="Read the story" >}}Why we wanted it, the calls I made, and how Claude built it.{{< /tile >}}
{{< tile title="Get the code" href="https://github.com/dwooods/mantel" icon="fa-brands fa-github" cta="Open on GitHub" >}}Open source under MIT. Read Build your own first: some things are hard-coded for our house.{{< /tile >}}
{{< tile title="Play together" href="/mantel/play/" icon="fa-solid fa-gamepad" cta="See the games" >}}New: 3D chess against each other or the computer, plus family polls, a daily word puzzle, trivia on everyone's phone and two touch games of our own.{{< /tile >}}
{{< /tiles >}}

[See what's coming and what just shipped](/mantel/under-the-hood/#coming-next-under-the-hood).

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the story" secondaryHref="/posts/mantel-digital-calendar/" >}}
