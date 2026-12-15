---
title: "Features"
hero: true
wide: true
toc: false
heroTitle: "More of the family's day, on one screen"
tagline: "The week, dinner, photos, notes, timers, weather, the house and your shows and music, on a touchscreen made for the kitchen, and on every phone in the family. Every clip here is from Mantel's demo mode, with a made-up family."
description: "What Mantel shows on the screen and the phone, how each feature works, and how a family uses it day to day."
weight: 2
type: mantel
draft: false
date: 2026-12-12
images: ["/images/mantel/6-week-to-month-person-poster.jpg"]
---

{{< chips >}}
Plan the week|#plan-the-week
Stay in touch|#stay-in-touch
Enjoy it|#enjoy-it
Play together|#play-together
Run the house|#run-the-house
Day to day|#day-to-day
{{< /chips >}}

{{< head id="why-mantel" eyebrow="Why Mantel" title="Built for families like ours. Better for it." >}}

{{< tiles values >}}
{{< tile title="No new subscription" icon="fa-solid fa-wallet" >}}Mantel adds no monthly fee: close to $0 a month on free tiers, plus about $10 a year for a domain if you want texts. Meals use your Skylight Plus plan.{{< /tile >}}
{{< tile title="Your photos, your storage" icon="fa-solid fa-house-lock" >}}On the Pi and your NAS, backed up to your own Cloudflare storage. Never through Skylight or Google.{{< /tile >}}
{{< tile title="One screen for everything" icon="fa-solid fa-tv" >}}The week, dinner, the thermostats and your shows share one screen.{{< /tile >}}
{{< tile title="No app to install" icon="fa-solid fa-mobile-screen" >}}Every phone gets the family website. Sign in with a PIN sent by email, then save a passkey.{{< /tile >}}
{{< tile title="Open source" icon="fa-solid fa-code" >}}MIT licensed. Turn off what you don't use, change what you want.{{< /tile >}}
{{< /tiles >}}

{{< head id="plan-the-week" eyebrow="Plan the week" title="Herding the family's week" >}}

{{< feature id="calendar" label="Calendar" title="Seeing who's where this week" clip="6-week-to-month-person" status="works" how="Events live in Skylight. Mantel shows a preview, writes the event to Skylight, reads it back, and Skylight syncs it on to Google Calendar." >}}
- Week and Month views, each event in its person's colour
- Tap a person to see only their events
- Tap a day for its day sheet
- Add an event with repeats, and see exactly what will save before it does
{{< /feature >}}

{{< feature id="meals" label="Meals" title="Ending \"what's for dinner?\"" clip="1-week-with-dinner" status="works" flip="true" how="Meals come from Skylight, the same way as events, and every meal change gets the same preview." >}}
- Two weeks of meals, by kind
- Dinner always shows on the calendar, every day
- A recipe link opens the real recipe page right on the screen
- Follow a cooking video from the meal while you prep
- Start a kitchen timer straight from a meal
{{< /feature >}}

{{< feature id="kitchen-timers" label="Kitchen timers" title="Juggling three pots at once" clip="4-timer-from-meal" status="works" how="Timers run on the screen itself, so they keep counting over a recipe, the slideshow or an app." >}}
- Up to three at once
- Start one from a Timer tile or from a meal
- The card floats over everything; drag it anywhere
- When time is up it wakes the screen and beeps through the monitor
{{< /feature >}}

{{< head id="stay-in-touch" eyebrow="Stay in touch" title="Checking in from wherever you are" >}}

{{< feature id="notes-from-texts" label="Notes from texts" title="Texting the kitchen from anywhere" clip="5-text-note-drops" status="works" flip="true" how="Google Voice forwards the text to email, Cloudflare Email Routing hands it to Mantel, and Mantel checks the sender is on the family list. It shows on the screen within a minute or two." >}}
- Anyone on the family list texts Mantel's number
- The words drop onto today as a sticky note, in a handwriting font
- Tap the x to dismiss it
{{< /feature >}}

{{< feature id="the-phone-app" label="Mantel on your phone" title="Taking Mantel with you" clip="3a-phone-add-event" shape="phone" status="works" status2="the amber \"Having trouble\" warning" how="A family website behind Cloudflare Access, so there's nothing to install and only the family can sign in." >}}
- Calendar, Meals and House on any phone, no app store
- Add an event or a meal, with the same preview as the screen
- Choose who can text Mantel
- A Manage page shows whether the screen itself is healthy
{{< /feature >}}

<div class="mantel-phones"><figure><img src="/images/mantel/phone-calendar.jpg" alt="The phone Calendar page: today's events with each person's initial, and dinner" loading="lazy"></figure><figure><img src="/images/mantel/phone-meals.jpg" alt="The phone Meals page: a dinner for each day" loading="lazy"></figure></div>

{{< head id="enjoy-it" eyebrow="Enjoy it" title="Making the kitchen the fun room" >}}

{{< feature id="photos-and-the-slideshow" label="Photos" title="Reliving your favorite moments" clip="2-slideshow" status="works" flip="true" how="Photos arrive from a phone or USB stick, or from a Synology NAS folder every hour. The Pi resizes them and strips location data, and they keep showing even offline." >}}
- A slideshow when nobody is looking at the calendar
- The clock, weather, next events and dinner stay in the corner
- Add photos from a phone by QR code, or from a USB stick
- The screen sleeps at night and wakes on touch
{{< /feature >}}

{{< feature id="apps-and-music" label="Apps and music" title="Turning up the kitchen" clip="8-music-behind-calendar" status="works" how="Each app opens in its own window, limited to that app. Music keeps playing when you go back to the screen; video closes when you leave it." >}}
- Plex, Prime Video, YouTube, YouTube TV, Spotify and Pandora as big tiles
- Music keeps playing behind the calendar and the slideshow
- Plex plays at 480p
{{< /feature >}}

{{< feature id="holiday-themes" label="Holiday themes" title="Decorating for every holiday" clip="9a-holiday-christmas" status="works" flip="true" how="Themes follow the date, so Mantel changes on its own." >}}
- Scenes, a tint and a drawn border for eight holidays: New Year's Day, Valentine's Day, St. Patrick's Day, Easter, July 4th, Halloween, Thanksgiving and Christmas
- Emoji in the side rail, and seasonal art in between
- In December, a tree always sits in the calendar's corner
{{< /feature >}}

{{< feature id="today-in-history" label="Today in history" title="Learning something while the kettle boils" img="/images/mantel/still-history-card.jpg" alt="The screensaver with an \"On this day in 1925\" card at the top right, a poll note and a text note at the top left" caption="From demo mode, with a made-up family." status="works" status2="reading Wikipedia live, not yet on the screen" how="Mantel's cloud worker reads Wikipedia's On This Day feed and keeps each date for 7 days. If Wikipedia can't be reached, the screen shows a list that was checked line by line before it shipped." >}}
- An "On this day in ..." card at the top right of the screensaver, changing every 10 minutes
- Each card credits its source
- Lines pass a family filter first. It works on keywords and no person reads them, so an odd one can slip through
- Turn it off in Settings
{{< /feature >}}

{{< head id="play-together" eyebrow="Play together" title="Family games night, any night" >}}

{{< feature id="family-polls" label="Family polls" title="Settling Friday's dinner" clip="10-poll-vote" status="works" how="Polls are asked from the phone and voted on the screen. One vote per name, on the honour system: it's a family screen." >}}
- Ask a question from your phone; it shows on the screen as a note
- Tap Vote, then your name. Change your mind by voting again
- It closes at its set time, or as soon as everyone has voted
- Phones see the totals and who picked what
{{< /feature >}}

{{< feature id="daily-word" label="Daily word" title="Keeping the streak alive" clip="11-daily-word" status="works" flip="true" how="The day's word is picked on the Pi from a public-domain word list, with no internet needed. The answer reaches the page only once your game is over." >}}
- A five-letter word, six tries, one game a day for each person
- Your own streak, plus a family streak
- Right and near letters are marked by shape as well as colour, so they're easy to tell apart
{{< /feature >}}

{{< feature id="family-trivia" label="Family trivia" title="Racing to answer first" clip="12-trivia" status="works" status2="a game with real phones" how="Start it on the screen and scan the QR code. Everyone answers on their own phone, and a shared game room in Mantel's cloud worker keeps score." >}}
- 10 or 20 questions, from one category or all of them
- Faster answers score more, from 100 points down to 50
- Questions come from the [Open Trivia Database](https://opentdb.com/) (CC BY-SA 4.0): 2,669 easy and medium questions, with politics, celebrities, dated questions and adult topics taken out. Our screen also tops them up from a private list that isn't in the public repo
{{< /feature >}}

{{< feature id="lightkeeper" label="Lightkeeper" title="Saving the town after dinner" clip="13-lightkeeper" status="built" flip="true" how="A touch game of our own design. It runs at about 30 frames a second, only while someone is playing, and pauses for the doorbell, a timer or sleep." >}}
- Comets fall on six houses and a lighthouse; tap the sky to open a shield of light
- A comet you catch bursts into a shield of its own, so chains score double
- Ten lights shared across every shield, refilling as you go; every third wave cleared rebuilds a house
- A best score for each person
- Hop home, a lane-crossing game of our own, is built too
{{< /feature >}}

{{< head id="run-the-house" eyebrow="Run the house" title="Running the house in your socks" >}}

{{< feature id="weather" label="Weather" title="Grabbing the right jacket" img="/images/mantel/still-weather.jpg" alt="The weather screen: today, the next hours, seven days and what to wear" status="works" how="The Pi reads Open-Meteo and the National Weather Service directly, with no sign-in." >}}
- Today, the next hours and seven days
- Weather alerts
- What to wear and take, from fixed rules rather than AI
{{< /feature >}}

{{< feature id="house" label="House" title="Dimming the lights without getting up" clip="7-thermostat-tap" status="works" flip="true" how="One tap goes straight to Nest or Smart Life through Mantel's cloud worker. No preview, because these aren't calendar changes." >}}
- Nest thermostats: heat, cool and the set point
- Smart Life lights and plugs, on or off
- The same controls on the screen and the phone
{{< /feature >}}

{{< feature id="settings" label="Settings" title="Making it yours" img="/images/mantel/still-settings-display.jpg" alt="Settings, Display tab: switches for each section and the sleep hours" status="works" how="Four tabs: Display, Calendar, Meals and General. The screensaver starts after 5 minutes by default." >}}
- Turn off what your household doesn't use: Meals, Weather, Photos, House or Apps
- Set sleep hours, and when the calendar shows instead of the slideshow
- Change Wi-Fi from the screen
{{< /feature >}}

{{< head id="day-to-day" eyebrow="Day to day" title="A day in your kitchen" sub="What it's used for most." >}}

{{< tiles steps >}}
{{< tile title="Putting the week on Mantel" >}}Tap + Add on the calendar or the meals, fill it in, then Preview and Add it. For photos, tap Photos, + Add, and pick a USB stick or a phone.{{< /tile >}}
{{< tile title="Planning from the couch" >}}Sign in to the family Mantel address to add an event or a meal, with the same preview as the screen. For photos, scan the screen's QR code, choose photos and Upload; they appear within about a minute on home Wi-Fi. {{< status parts "adding an event from a phone, not yet one full run" >}}{{< /tile >}}
{{< tile title="Leaving each other notes" >}}Send a text to Mantel's number. Within a minute or two it drops onto today.{{< /tile >}}
{{< tile title="Rescuing the garlic bread" >}}Tap Timer on a meal, or open Apps and tap Timer. Pick a time. Drag the card wherever you like; tap Stop when it rings.{{< /tile >}}
{{< /tiles >}}

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the story" secondaryHref="/posts/mantel-digital-calendar/" >}}
