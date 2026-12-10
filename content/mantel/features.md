---
title: "Features"
kicker: "Mantel features"
hero: true
wide: true
toc: false
heroTitle: "Everything the family needs, on one wall"
tagline: "The week, dinner, photos, notes, timers, weather, the house and movie night, on a touchscreen in the kitchen and on every phone in the family. Every clip here is from Mantel's demo mode, with a made-up family."
description: "What Mantel shows on the wall and the phone, how each feature works, and how our family uses it."
weight: 2
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/6-week-to-month-person-poster.jpg"]
---

{{< chips >}}
Plan the week|#plan-the-week
Stay in touch|#stay-in-touch
Enjoy it|#enjoy-it
Run the house|#run-the-house
How we use it|#how-our-family-uses-it
{{< /chips >}}

{{< head id="why-mantel" eyebrow="Why Mantel" title="Built for one family. Better for it." >}}

{{< tiles values >}}
{{< tile title="No subscription" icon="fa-solid fa-wallet" >}}Close to $0 a month on free tiers. The one fixed cost is a domain, about $10 a year.{{< /tile >}}
{{< tile title="Your photos stay home" icon="fa-solid fa-house-lock" >}}On the Pi and your NAS, backed up to your own Cloudflare storage. Never through Skylight or Google.{{< /tile >}}
{{< tile title="One screen for everything" icon="fa-solid fa-tv" >}}The week, dinner, the thermostats and movie night share one wall.{{< /tile >}}
{{< tile title="No app to install" icon="fa-solid fa-mobile-screen" >}}Every phone gets the family website. Sign in with an emailed code, then a passkey.{{< /tile >}}
{{< tile title="Open source" icon="fa-solid fa-code" >}}MIT licensed. Turn off what you don't use, change what you want.{{< /tile >}}
{{< /tiles >}}

{{< head id="plan-the-week" eyebrow="Plan the week" title="The family's week, sorted" >}}

{{< feature id="calendar" label="Calendar" title="The whole week at a glance" clip="6-week-to-month-person" status="works" how="Events live in Skylight. Mantel shows a preview, writes the event to Skylight, reads it back, and Skylight syncs it on to Google Calendar." >}}
- Week and Month views, each event in its person's colour
- Tap a person to see only their events
- Tap a day for its day sheet
- Add an event with repeats, and see exactly what will save before it does
{{< /feature >}}

{{< feature id="meals" label="Meals" title="Dinner is never a question" clip="1-week-with-dinner" status="works" flip="true" how="Meals come from Skylight, the same way as events, and every meal change gets the same preview." >}}
- Two weeks of meals, by kind
- Dinner always shows on the calendar, every day
- A recipe link opens the real recipe page right on the wall
- Follow a cooking video from the meal while you prep
- Start a kitchen timer straight from a meal
{{< /feature >}}

{{< feature id="kitchen-timers" label="Kitchen timers" title="Timers that never get buried" clip="4-timer-from-meal" status="works" how="Timers run on the wall itself, so they keep counting over a recipe, the slideshow or an app." >}}
- Up to three at once
- Start one from a Timer tile or from a meal
- The card floats over everything; drag it anywhere
- When time is up it wakes the wall and beeps through the monitor
{{< /feature >}}

{{< head id="stay-in-touch" eyebrow="Stay in touch" title="Reach the wall from anywhere" >}}

{{< feature id="notes-from-texts" label="Notes from texts" title="Text the wall" clip="5-text-note-drops" status="works" flip="true" how="Google Voice forwards the text to email, Cloudflare Email Routing hands it to Mantel, and Mantel checks the sender is on the family list. About 30 seconds from send to wall." >}}
- Anyone on the family list texts the wall's number
- The words drop onto today as a sticky note, in a handwriting font
- Tap the x to dismiss it
{{< /feature >}}

{{< feature id="the-phone-app" label="The phone app" title="The wall, in your pocket" clip="3a-phone-add-event" shape="phone" status="works" status2="the amber \"Having trouble\" warning" how="A family website behind Cloudflare Access, so there's nothing to install and only the family can sign in." >}}
- Calendar, Meals and House on any phone, no app store
- Add an event or a meal, with the same preview as the wall
- Choose who can text the wall
- A Manage page shows whether the wall itself is healthy
{{< /feature >}}

<div class="mantel-phones"><figure><img src="/images/mantel/phone-calendar.jpg" alt="The phone Calendar page: today's events with each person's initial, and dinner" loading="lazy"></figure><figure><img src="/images/mantel/phone-meals.jpg" alt="The phone Meals page: a dinner for each day" loading="lazy"></figure></div>

{{< head id="enjoy-it" eyebrow="Enjoy it" title="More than a calendar" >}}

{{< feature id="photos-and-the-slideshow" label="Photos" title="Your photos, on the wall, not in someone's cloud" clip="2-slideshow" status="works" flip="true" how="Photos arrive from a phone or USB stick, or from a Synology NAS folder every hour. The Pi resizes them and strips location data, and they keep showing even offline." >}}
- A slideshow when nobody is looking at the calendar
- The clock, weather, next events and dinner stay in the corner
- Add photos from a phone by QR code, or from a USB stick
- The screen sleeps at night and wakes on touch
{{< /feature >}}

{{< feature id="apps-and-music" label="Apps and music" title="Movie night and music, built in" clip="8-music-behind-calendar" status="works" how="Each app opens in its own window, limited to that app. Music keeps playing when you go back to the wall; video closes when you leave it." >}}
- Plex, Prime Video, YouTube, YouTube TV, Spotify and Pandora as big tiles
- Music keeps playing behind the calendar and the slideshow
- Music or a show in the kitchen while you cook
- Plex plays at 480p
{{< /feature >}}

{{< feature id="holiday-themes" label="Holiday themes" title="Every holiday, on every screen" clip="9a-holiday-christmas" status="works" flip="true" how="Themes follow the date, so the wall changes on its own." >}}
- Scenes, a tint and a drawn border for eight holidays
- Emoji in the side rail, and seasonal art in between
- In December, a tree always sits in the calendar's corner
{{< /feature >}}

{{< head id="run-the-house" eyebrow="Run the house" title="The house, one tap away" >}}

{{< feature id="weather" label="Weather" title="Know what to wear before you leave" img="/images/mantel/still-weather.jpg" alt="The weather screen: today, the next hours, seven days and what to wear" status="works" how="The Pi reads Open-Meteo and the National Weather Service directly, with no sign-in." >}}
- Today, the next hours and seven days
- Weather alerts
- What to wear and take, from fixed rules rather than AI
{{< /feature >}}

{{< feature id="house" label="House" title="Thermostats and lights, one tap" clip="7-thermostat-tap" status="works" flip="true" how="One tap goes straight to Nest or Smart Life through Mantel's cloud worker. No preview, because these aren't calendar changes." >}}
- Nest thermostats: heat, cool and the set point
- Smart Life lights and plugs, on or off
- The same controls on the wall and the phone
{{< /feature >}}

{{< feature id="settings" label="Settings" title="Make it yours" img="/images/mantel/still-settings-display.jpg" alt="Settings, Display tab: switches for each section and the sleep hours" status="works" how="Four tabs: Display, Calendar, Meals and General." >}}
- Turn off what your household doesn't use: Meals, Weather, Photos, House or Apps
- Set sleep hours, and when the calendar shows instead of the slideshow
- Change Wi-Fi from the wall
{{< /feature >}}

{{< head id="how-our-family-uses-it" eyebrow="Day to day" title="How our family uses it" sub="What we do with it most." >}}

{{< tiles steps >}}
{{< tile title="Add an event from the wall" >}}Tap + Add, type the title, pick the day, times, people and calendar, optionally set Repeats, then Preview and Add it.{{< /tile >}}
{{< tile title="Add an event from your phone" >}}Open the family Mantel address and sign in, tap Add on a day, fill in the form, then Preview and Add it. {{< status parts >}}{{< /tile >}}
{{< tile title="Add photos from your phone" >}}On the wall: Photos, + Add, From a phone. Scan the QR code, choose photos, Upload. They appear within about a minute. Home Wi-Fi only.{{< /tile >}}
{{< tile title="Text the wall" >}}Send a text to the wall's number. Within a minute or two it drops onto today.{{< /tile >}}
{{< tile title="Start a kitchen timer" >}}Tap Timer on a meal, or open Apps and tap Timer. Pick a time. Drag the card wherever you like; tap Stop when it rings.{{< /tile >}}
{{< tile title="Cook along with a recipe or video" >}}Tap a day's meals, then the meal, then its recipe or cooking video, and follow along while we prep. Tap Close to come back.{{< /tile >}}
{{< tile title="Music while we cook" >}}Open Apps and tap Spotify or Pandora. The music keeps playing when we go back to the calendar.{{< /tile >}}
{{< tile title="A show while we cook" >}}Prime Video, Plex or YouTube TV on the wall while dinner comes together.{{< /tile >}}
{{< /tiles >}}

{{< cta title="Want one on your wall?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the build story" secondaryHref="/mantel/story/" >}}
