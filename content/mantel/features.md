---
title: "Features"
hero: true
wide: true
toc: false
heroTitle: "More of the family's day, on one screen"
tagline: "The week, dinner, family polls and notes on a touchscreen made for the kitchen. Add to it from any phone. Every clip and picture here is from Mantel's demo mode, with a made-up family."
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
What you need|#what-you-need
How-tos|#day-to-day
Build your own →|/mantel/setup/
{{< /chips >}}

{{< head id="why-mantel" eyebrow="Why Mantel" title="Built for families like ours. Better for it." >}}

{{< tiles values >}}
{{< tile title="No new subscription" icon="fa-solid fa-wallet" >}}Mantel itself adds no monthly fee. With Skylight, meals need Skylight Plus. Without it, Mantel uses Google Calendar; that path is built, but no real home has run it yet. Texting needs your own domain, about $10 a year. Ask Mantel is optional and paid by use, under a cent a question in our test.{{< /tile >}}
{{< tile title="Your photos, your storage" icon="fa-solid fa-house-lock" >}}On the Pi, your NAS and your own Cloudflare storage. Never through Google, and never uploaded to Skylight.{{< /tile >}}
{{< tile title="One screen for everything" icon="fa-solid fa-tv" >}}The week, dinner, the thermostats and your shows share one screen.{{< /tile >}}
{{< tile title="No app to install" icon="fa-solid fa-mobile-screen" >}}Every phone gets the family website. Add it to the Home Screen and it opens like an app. Sign in with a PIN sent by email, then save a passkey.{{< /tile >}}
{{< tile title="Open source" icon="fa-solid fa-code" >}}MIT licensed. Turn off what you don't use, change what you want.{{< /tile >}}
{{< /tiles >}}

{{< head id="plan-the-week" eyebrow="Plan the week" title="Herding the family's week" >}}

{{< feature id="calendar" label="Calendar" title="Seeing who's where this week" clip="6-week-to-month-person" status="works" how="Events live in Skylight. Mantel shows a preview, writes the event to Skylight, reads it back, and Skylight syncs it on to Google Calendar." >}}
- Week and Month views, each event in its person's colour
- Tap a person to see only their events
- Tap a day for its day sheet
- Change or delete an event right there in the kitchen
- Follow a school or team calendar by its link
- Add an event with repeats, and see exactly what will save before it does
{{< /feature >}}

{{< feature id="speak" label="Speak" title="Adding it with your hands full" clip="22-speak-add-event" status="works" flip="true" how="The sound goes to Whisper, a speech-to-text model at Cloudflare, and the words go to Claude, which fills in the form. Nothing from the calendar is sent, and Mantel keeps neither the sound nor the words. [What goes where](/mantel/how-the-features-work/#ask-mantel-and-speak)." >}}
- Tap + Add, then Speak, and say "Dentist for Casey on Tuesday at 3"
- It stops by itself when you do, and the form is filled in with what it heard at the top
- Fix anything, then Preview and Add it, the same as always
- New events only: it doesn't answer questions or change what's there
- It needs a screen with a microphone. We use it on our second Mantel, a touchscreen PC. The Raspberry Pi in our kitchen has none, so the button doesn't show there
- Anyone in the kitchen can use it. The people who have Ask Mantel can turn it off from their phones
{{< /feature >}}

{{< feature id="meals" label="Meals" title="Ending \"what's for dinner?\"" clip="1-week-with-dinner" status="works" status2="a photo of the dish showing on the kitchen screen" how="Meals come from Skylight, the same way as events, and every meal change gets the same preview." >}}
- Two weeks of meals, by kind
- Dinner always shows on the calendar, every day
- A recipe link opens the real recipe page right on the screen
- Add a recipe link from your phone, or move a dinner to another day
- Follow a cooking video from the meal while you prep
- Start a kitchen timer straight from a meal
- Each person gives a dish a like or a dislike on their phone, and both screens show who liked it
- Add a photo of the dish from your phone
- Edit a meal's instructions in the kitchen, not only on the phone
- A recipe from a new site asks once, then opens with one tap from then on
{{< /feature >}}

<div class="mantel-phones"><figure><img src="/images/mantel/phone-meal-likes.jpg" alt="A meal on the phone: Like 3, Dislike 1, who liked it, and Add Photo" loading="lazy"></figure><figure><img src="/images/mantel/phone-birthdays.jpg" alt="The Birthdays list on the phone: each person's birthday and the day its countdown starts" loading="lazy"></figure></div>

{{< feature id="countdowns" label="Countdowns" title="Counting down to the big day" clip="15a-countdown-chip-and-sheet" status="works" status2="birthdays counting down by themselves; not yet seen on a real birthday" flip="true" how="Mantel keeps counting even if the internet drops. The details are on [How the features work](/mantel/how-the-features-work/#countdowns)." >}}
- Anyone can add one from their phone, in days or in sleeps
- The nearest one sits beside today's date; tap it to see how far there is to go
- Birthdays count down by themselves during their month. Enter the day once, for people on the calendar or anyone else; no year is asked for
- In December, Christmas gets an advent row with 24 doors
- On the big day, the screen celebrates with snow, confetti or fireworks, then shows the countdown until someone taps Close
{{< /feature >}}

{{< clips layout="pair" >}}
{{< clip src="15c-countdown-the-day" caption="The day itself: a celebration, then the countdown stays up until someone taps Close." >}}
{{< clip src="16-phone-add-countdown" shape="phone" caption="Adding a countdown from a phone, then a milestone." >}}
{{< /clips >}}

{{< feature id="kitchen-timers" label="Kitchen timers" title="Juggling three pots at once" clip="4-timer-from-meal" status="works" how="Timers run on the screen itself, so they keep counting over a recipe, the slideshow or an app." >}}
- Up to three at once
- Start one from a Timer tile or from a meal
- The card floats over everything; drag it anywhere
- When time is up it wakes the screen and beeps through the monitor
{{< /feature >}}

{{< head id="stay-in-touch" eyebrow="Stay in touch" title="Checking in from wherever you are" >}}

{{< feature id="polls" label="Polls" title="Settling Friday's dinner" clip="10-poll-vote" status="works" how="A poll is a sticky note on today until it closes. The phone and the screen share one set of votes. [More on Play](/mantel/play/#family-polls)." >}}
- Ask the whole family a question from your phone
- Everyone votes from their own phone, or taps a choice and their name in the kitchen
- See who picked what, and change your vote until it closes
- Get a notification when someone votes
- When everyone has voted, the poll closes and shows the winner
{{< /feature >}}

{{< feature id="notes-from-texts" label="Notes" title="Texting the kitchen from anywhere" clip="5-text-note-drops" status="works" flip="true" how="A note written in the app needs no texting setup. For a text, Google Voice forwards it to email, Cloudflare Email Routing hands it to Mantel, and Mantel checks the sender is on the family list. It shows on the screen within a minute or two." >}}
- Anyone on the family list texts Mantel's number, or writes a note in the phone app
- The words drop onto today as a sticky note, in a handwriting font
- Tap the x to dismiss it
{{< /feature >}}

{{< feature id="the-phone-app" label="Mantel on your phone" title="Taking Mantel with you" clip="3a-phone-add-event" shape="phone" status="works" how="A family website behind Cloudflare Access. Add it to the Home Screen and it opens full screen, like an app." >}}
- Home shows today, tonight's dinner and what's coming up
- Five tabs: Home, Calendar, Meals, Photos and Family
- Ask Mantel sits at the top of Home, for the people you pick
- On a computer or tablet the tabs become a side menu, grouped into Family and House
- Calendar as a list, a week or a month, for everyone or one person
- Add an event or a meal, with the same preview as the screen
- Lights and heat, the house guide, notes, polls and countdowns are under Family
- Settings are switches that save when you tap them, with no Save button
- Get a notification 30 minutes before an event, when someone leaves a note, or when someone votes
- Light and dark, and it follows the phone's text size
- A Manage page shows whether the screen itself is healthy
{{< /feature >}}

<div class="mantel-phones"><figure><img src="/images/mantel/phone-home.jpg" alt="The phone Home page: the Ask Mantel field, the next event, tonight's dinner and what's coming up" loading="lazy"></figure><figure><img src="/images/mantel/phone-home-dark.jpg" alt="The phone Home page in dark mode" loading="lazy"></figure><figure><img src="/images/mantel/phone-calendar.jpg" alt="The phone Calendar page: today's events with each person's initial, and dinner" loading="lazy"></figure><figure><img src="/images/mantel/phone-meals.jpg" alt="The phone Meals page: a dinner for each day" loading="lazy"></figure><figure><img src="/images/mantel/phone-photos.jpg" alt="The phone Photos page: Add Photos, and the photos added today" loading="lazy"></figure><figure><img src="/images/mantel/phone-family.jpg" alt="The phone Family page: Lights and heat, House guide, Notes, Polls and Countdowns" loading="lazy"></figure></div>

{{< clip src="20-phone-tour" shape="phone" caption="A quick tour: Home, Calendar, Meals, Photos and Family." >}}

![The app on a wide screen, with a side menu: Home, Calendar and Meals; then Family with Photos, Notes, Polls and Countdowns; then House with Lights and heat and House guide; then Settings](/images/mantel/app-wide-menu.jpg "The same app on a computer, with the side menu.")

### Your phone and the kitchen, together {#phone-and-kitchen}

The phone is where you add things from anywhere. The kitchen screen is where everyone sees them.

![The kitchen screen with the Dinner on Friday poll on today, beside a phone showing the same poll and votes](/images/mantel/together-poll.jpg "The same poll in the kitchen and on a phone.")

| On a phone | In the kitchen | How soon |
| --- | --- | --- |
| Ask a poll, or vote in one | The poll note on today, with the bars moving | Under 5 minutes, sometimes within a minute |
| Write a note in the app | A sticky note on today | Under 5 minutes, sometimes within a minute |
| Like or dislike a dinner | The count and who liked it, when you open the meal | Under 5 minutes, sometimes within a minute |
| Text Mantel's number | The same sticky note | A minute or two |
| Answer a trivia question | The scores | About a second |
| Add a photo | It joins the slideshow | A minute or two |
| Add or change an event or a meal | The week changes | Within about 6 minutes, often sooner |
| Add a countdown | It sits beside today's date | Within about 6 minutes |
| Change the house guide | The new version of the guide | Under 5 minutes, sometimes within a minute |
| Turn the volume up or down | The sound changes | Within about 10 seconds |
{.wide}

Polls, notes, likes and the house guide are what we see at home. The rest come from how often Mantel checks. It works the other way too: a vote, an event or a light changed in the kitchen shows on a phone the next time that page opens.

- **Only on the phone:** Ask Mantel, asking a poll, liking a meal, adding a countdown, and writing the house guide.
- **Only in the kitchen:** timers, music and apps, starting trivia, and the other games.

{{< feature id="ask-mantel" label="Ask Mantel" title="Asking instead of scrolling" clip="21-phone-ask-mantel" shape="phone" status="works" status2="changing a planned meal to another dish, and filling in a house guide task; they are live, and we haven't confirmed them in real use yet" flip="true" how="Claude reads only the events, meals, countdowns and birthdays a question needs. It can fill in a form or find the one to delete, but only a person's tap saves or deletes. An AI writes the answers and they can be wrong, so the matching events and meals are listed underneath. [What is sent](/mantel/how-the-features-work/#ask-mantel-and-speak)." >}}
- Type a question on Home: "Which evenings is everyone free next week?" or "What do I need to buy for this week's meals?"
- Or tell it something to add: "Dentist for me Tuesday at 3:30", "Grandma's birthday is June 9", "Count down to the beach on March 14"
- Or something to change: "Change tonight's dinner to tacos", or a new day for a countdown
- It fills in the form under the answer. You check it, and your own tap saves it
- Or something to move or remove: "Move the dentist to 4", "Remove tonight's dinner". Removing shows the one it found with a Delete button, and nothing goes until you tap it
- One thing at a time, and there is no undo. The day or place of a repeating event is still changed in the Skylight app
- Off until you add a Claude key and pick who can use it. We started with the adults
{{< /feature >}}

<div class="mantel-phones"><figure><img src="/images/mantel/phone-ask-answer.jpg" alt="Ask Mantel on the phone: a question about this week's dinners, the answer, and the meals it came from" loading="lazy"></figure><figure><img src="/images/mantel/phone-ask-event.jpg" alt="Ask Mantel on the phone: a new event filled in, waiting for a person to check it" loading="lazy"></figure></div>

In these pictures and the clip, demo mode stands in for Claude, so the wording of the answers is ours.

{{< head id="enjoy-it" eyebrow="Enjoy it" title="Making the kitchen the fun room" >}}

{{< feature id="photos-and-the-slideshow" label="Photos" title="Reliving your favorite moments" clip="2-slideshow" status="works" flip="true" how="Photos arrive from the phone app, a QR code, a USB stick, or a Synology NAS folder every hour. The Pi shows a resized copy with the location removed, and they keep showing even offline." >}}
- A slideshow when nobody is looking at the calendar
- The clock, weather, next events and dinner stay in the corner
- Add photos from your phone, wherever you are
- Or scan the screen's QR code on the home Wi-Fi, or plug in a USB stick
- With a Synology NAS, the full-size photo is filed there too
- The screen sleeps at night and wakes on touch
{{< /feature >}}

{{< clip src="25-photo-to-slideshow" shape="solo" caption="A photo added on a phone reaches the kitchen and plays full screen. The wait is cut." >}}

{{< feature id="today-in-history" label="Today in history" title="Learning something while the kettle boils" img="/images/mantel/still-history-card.jpg" alt="The screensaver with an \"On this day in 1925\" card at the top right, a poll note and a text note at the top left" status="works" how="Mantel's cloud worker reads Wikipedia's On This Day feed and keeps each date for 7 days. If Wikipedia can't be reached, the screen shows a list that was checked line by line before it shipped." >}}
- An "On this day in ..." card at the top right of the screensaver, changing every 10 minutes
- Each card credits its source
- The same corner takes turns with dad jokes, quotes and your countdowns
- Lines pass a family keyword filter first, with no person reading them, so an odd one can slip through
- Turn it off in Settings
{{< /feature >}}

{{< feature id="apps-and-music" flip="true" label="Apps and music" title="Turning up the kitchen" clip="8-music-behind-calendar" status="works" how="Each app opens in its own window, limited to that app. Music keeps playing when you go back to the screen; video closes when you leave it." >}}
- Plex, Prime Video, YouTube, YouTube TV, Spotify and Pandora as big tiles
- Music keeps playing behind the calendar and the slideshow
- Turn any app up or down with − and + in the bar at the top, from 10% to 100%
- Plex, Prime Video, YouTube and YouTube TV can fill the screen. Touch the picture to bring back the volume, Exit full screen and Close
- Back on the calendar, the side rail reads Playing: tap it for the volume, Pause or Play, and the way back to the app
- The volume sets all of the screen's sound, timers and the doorbell included, and never goes to zero, so the doorbell can't be muted by accident
- Plex plays at 480p
{{< /feature >}}

{{< clip src="18-volume" shape="solo" caption="Turning the music down from the player's bar, then from the Playing sheet." >}}

{{< feature id="holiday-themes" label="Holiday themes" title="Decorating for every holiday" clip="9a-holiday-christmas" status="works" how="Themes follow the date, so Mantel changes on its own." >}}
- Scenes, a tint and a drawn border for eight holidays: New Year's Day, Valentine's Day, St. Patrick's Day, Easter, July 4th, Halloween, Thanksgiving and Christmas
- Emoji in the side rail, and seasonal art in between
- In December, a tree always sits in the calendar's corner
{{< /feature >}}

{{< feature id="play-together" flip="true" label="Play together" title="Family games night, any night" img="/images/mantel/together-trivia.jpg" alt="A trivia question with four answers on the kitchen screen, beside a phone showing the same question" how="See every game in action on [Play](/mantel/play/)." >}}
- Family polls, voted on a phone or the screen, by name
- Daily word, one five-letter puzzle a day for each person
- Family trivia, answered on everyone's phone
- Lightkeeper and Duck Dash, touch games of our own
- Chess in 3D, against each other or the computer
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
- The same controls on the screen and the phone, where the page is called Lights and heat
- The guest Wi-Fi code is on the House screen: point a phone's camera at it to join
{{< /feature >}}

{{< feature id="doorbell" label="Doorbell" title="Seeing who's at the door" img="/images/mantel/still-doorbell.jpg" alt="A popup on the kitchen screen: Someone's at the door, with the time and a drawing of a delivery person on a porch" status="works" how="It needs a Ring doorbell, and no Ring subscription. It's optional. The picture here is a drawing that stands in for the camera. [How the doorbell works](/mantel/how-the-features-work/#the-doorbell)." >}}
- A chime, and a popup with the time and a picture of who's there
- It opens over whatever is on the screen, and Lightkeeper and Duck Dash pause for it
- It closes with a tap, or by itself after 2 minutes
- One still picture: no live video, and no talking to the visitor
{{< /feature >}}

{{< feature id="house-guide" label="House guide" title="Leaving the house to a sitter" img="/images/mantel/still-house-guide.jpg" alt="House instructions and contacts on the screen: contacts and instructions on the left, the guest Wi-Fi code and today's to-do list on the right" status="works" status2="a sitter's phone joining with the code, and a change in the Google Doc reaching Mantel" how="The family writes it once on a phone. The Pi or PC keeps a copy, so it opens with the internet down. It can also stay in step with one Google Doc, to edit on a computer or share with a sitter." >}}
- One page with contacts, instructions, a weekly to-do list and the guest Wi-Fi code
- Tick things off in the kitchen as they're done
- Turn on Here now when a sitter arrives: a line on the calendar opens the guide, and it turns itself off at 6 AM. For a longer stay, pick the days
- The rest of the time it's a tile on Apps
- Anyone who can touch the screen can scan the Wi-Fi code, so use a guest network
{{< /feature >}}

{{< clips layout="pair" >}}
<figure><img src="/images/mantel/still-calendar-sitter.jpg" alt="The calendar with a line across the top, House instructions and contacts, and today's to-do list" loading="lazy"><figcaption>While a sitter is here, a line on the calendar opens the guide.</figcaption></figure>
<figure><img src="/images/mantel/phone-house-guide.jpg" alt="The House guide page on the phone: Here now, Staying longer, contacts and instructions" loading="lazy"><figcaption>The same guide on a phone, where the family writes it.</figcaption></figure>
{{< /clips >}}

{{< feature id="settings" label="Settings" title="Making it yours" img="/images/mantel/still-settings-display.jpg" alt="Settings, Display tab: switches for each section and the sleep hours" status="works" how="Four tabs: Display, Calendar, Meals and General. The screensaver starts after 5 minutes by default." >}}
- Turn off what your household doesn't use: Meals, Weather, Photos, House or Apps
- Set sleep hours, and when the calendar shows instead of the slideshow
- Change Wi-Fi from the screen
{{< /feature >}}

{{< feature id="portrait" label="Portrait" title="Standing it up tall for a narrow spot" img="/images/mantel/still-portrait-week.jpg" shape="phone" alt="Mantel in portrait: the week as one tall list of seven days, with a tab bar along the bottom" caption="The week in portrait." status="works" flip="true" how="A switch in Settings, not a sensor. Mantel turns the picture and the touch to match, and the layout follows the screen's real shape." >}}
- Settings > Display > "Which way the screen stands": Landscape, Top left or Top right, so the mount can turn either way
- The side rail becomes a tab bar along the bottom, and the header takes two rows
- Week becomes one tall list of the seven days, Meals stacks this week over next, Weather stacks now over the hours, and House puts one thermostat per row
- Every screen has a portrait layout, and text and buttons stay the same size as in landscape
{{< /feature >}}

{{< head id="what-you-need" eyebrow="Good to know" title="What works without the extras" sub="Most of what a family does together needs none of them." >}}

With no Nest, Smart Life, Ring, NAS, microphone or Claude key, you still get the calendar, meals, photos, weather, timers, notes, polls, countdowns, games, apps, holiday themes and the house guide.

| If you don't have | You go without | You still get |
| --- | --- | --- |
| Skylight | Calendars followed by a link | Events from Google Calendar, and meals kept in Mantel. Built, but no real home has run it yet |
| Nest | The thermostats | Smart Life lights and plugs |
| Smart Life | The lights and plugs | Nest thermostats |
| Ring | The doorbell on the screen | Everything else |
| A NAS | The shared photo folder and the full-size copies at home | Photos from phones, a QR code or a USB stick |
| A microphone | Speak | Typing the same thing into Ask Mantel |
| A Claude key | Ask Mantel and Speak | Every form, filled in by hand |
{.wide}

**Who can join in:** a grandparent, guest or sitter can use the kitchen screen without signing in, for the house guide, the photos, chess, Daily word, Lightkeeper and Duck Dash. Trivia needs a phone signed in to the family app, and poll votes go to the people on the calendar.

{{< head id="day-to-day" eyebrow="How-tos" title="Four quick how-tos" >}}

{{< tiles steps >}}
{{< tile title="Putting the week on Mantel" >}}Tap + Add on the calendar or the meals, fill it in, or tap Speak and say it if your screen has a microphone, then Preview and Add it. For photos, tap Photos, + Add, and pick a USB stick or a phone.{{< /tile >}}
{{< tile title="Planning from the couch" >}}Open the phone app to add an event or a meal, or type it into Ask Mantel and check the form it fills in. For photos, tap Photos, then Add Photos; they appear on the screen within a minute or two.{{< /tile >}}
{{< tile title="Leaving each other notes" >}}Send a text to Mantel's number. Within a minute or two it drops onto today.{{< /tile >}}
{{< tile title="Rescuing the garlic bread" >}}Tap Timer on a meal, or open Apps and tap Timer. Pick a time. Drag the card wherever you like; tap Stop when it rings.{{< /tile >}}
{{< /tiles >}}

{{< cta title="Want one in your kitchen?" sub="Everything is open source. Start with the parts and the accounts it takes." primary="Build your own" primaryHref="/mantel/setup/" secondary="Read the story" secondaryHref="/posts/mantel-digital-calendar/" >}}
