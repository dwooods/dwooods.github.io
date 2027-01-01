---
title: "How the features work"
description: "What happens inside Mantel when you add an event, ask a question, share a photo or ring the doorbell."
weight: 7
type: mantel
draft: false
date: 2026-12-28
toc: false
navParent: under-the-hood
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

What happens behind each feature, why it was built that way, and where it stops. This is the detail behind [Under the hood](/mantel/under-the-hood/), which has the big picture. What each failure looks like is in [When something breaks](/mantel/when-something-breaks/).

Three names come up often. The **Worker** is Mantel's small program on Cloudflare's servers. **Access** is Cloudflare's sign-in gate in front of it. A **Durable Object** is a part of the Worker with its own private storage. Every host name, address and id in the diagrams is a placeholder or a public vendor host.

{{< directory id="feature-list" label="Features on this page" >}}
Calendar|#calendar|fa-regular fa-calendar
- Reading the week|#reading-the-week
- Signing in to Skylight|#signing-mantel-in-to-skylight
- Changing the calendar|#changing-the-calendar-preview-then-commit
- Subscriptions by link|#calendar-subscriptions-by-link
AI|#ai|fa-regular fa-comment-dots
- Ask Mantel and Speak|#ask-mantel-and-speak
Family|#family|fa-solid fa-people-roof
- The house guide|#house-guide
- Countdowns|#countdowns
- Games, trivia and polls|#games-trivia-and-polls
- Phone notifications|#phone-notifications
- Texts to Mantel|#texts-to-mantel
Smart home|#smart-home|fa-regular fa-lightbulb
- Nest thermostats|#nest-thermostats
- Smart Life lights and plugs|#smart-life-lights-and-plugs
- The doorbell|#the-doorbell
Photos|#photos|fa-regular fa-image
- Five ways in|#five-ways-in
- Getting the original home|#getting-the-original-home
- The NAS side|#the-nas-side
Screen|#screen|fa-solid fa-display
- Turning to portrait|#turning-the-screen-to-portrait
- Volume and full screen|#volume
- Sleep and wake|#sleep-and-wake
{{< /directory >}}

## Calendar

### Reading the week

**What happens:** the Pi asks the Worker for the week every five minutes, and not at all during the screen's sleep hours (about a third of all calls saved). The calendar page on the screen only ever talks to the Pi.

![Sequence: the Pi asks the Worker for the week through Access every five minutes; the Worker reads Skylight and Google and returns one week](/images/mantel/mantel-reading-the-week.svg)

**Why the Skylight sign-in lives in one Durable Object:** a refresh token, the key Mantel trades for a fresh sign-in, works once. If two requests at the same moment both sent the old one, one of them would sign Mantel out. One object per household means one refresh at a time.

**Why the Worker checks the Access token itself:** a mistake in the Access policy should lock everyone out, not let everyone in. With the Access settings missing, the Worker refuses every request.

**If it breaks:** [Skylight and the calendar](/mantel/when-something-breaks/#skylight-and-the-calendar).

### Signing Mantel in to Skylight

**What happens:** someone signs in once, from a desktop browser, on the Manage page.

**How it works:** Skylight's sign-in uses a one-way challenge called PKCE (read from the code). The secret half stays in the Durable Object, and only the challenge goes to Skylight.

![Sequence: signing Mantel in to Skylight once from the Manage page, with the tokens kept in the SkylightSession object](/images/mantel/mantel-skylight-sign-in.svg)

The Skylight password never touches Mantel. The pasted address goes in a POST body from a password field, never in a URL, so it does not land in browser history or Cloudflare's logs.

### Changing the calendar: preview, then commit

**What happens:** every change to Skylight, from the screen or a phone, is two steps. The preview changes nothing and shows exactly what will happen. The commit checks everything again, writes, and reads the result back.

![Sequence: a change is previewed, then committed, written to Skylight and read back, with done, not confirmed and outcome unknown results](/images/mantel/mantel-preview-then-commit.svg)

**Why this way:** these writes reach the family's phones through Skylight's Google sync, and some calendars belong to other people. A double tap must not make two events, and a write that may have landed must never be sent again blind.

**Repeating events:** the person always picks which ones (this one, this and later, all); Mantel never guesses. Skylight's event ids change when an event is edited, so Mantel never stores them: it holds an id only while a sheet is open, and groups repeats by series.

**The one exception:** a tap on a thermostat or light applies at once with no preview, because the tile shows the device's own state read back a moment later.

### Calendar subscriptions by link

{{< status works >}} **What happens:** from the phone, a family member can paste a calendar feed's link, preview it, subscribe, pick whose calendar it belongs to, and unsubscribe later.

**How it works:** Mantel does this through the skylight-mcp library, so the feed lives in Skylight like any other synced calendar. Each subscribe or unsubscribe uses a one-time ticket, so a double tap can't do it twice. The feed's address is treated as a secret: the library hands back only its scheme and host, so Mantel never shows or stores the full link.

{{< back to="feature-list" text="Back to the feature list" >}}

## AI

### Ask Mantel and Speak {#ask-mantel-and-speak}

{{< status works "questions since 23 Dec, Speak since 28 Dec" >}} **What happens:** you type a question or a request on the phone, or say a new event in the kitchen. Both use Claude, which only fills in a form or, in Ask Mantel, points at the one to delete. There is no way for it to save or delete: it has no tool that writes, and a person's own tap goes through the same preview as any other change.

![Ask Mantel sends a question and the matching events to Claude and gets back an answer or a filled-in form. Speak sends up to 15 seconds of sound and first names to Whisper at Cloudflare, then the text to Claude. Nothing is saved until a person taps](/images/mantel/mantel-ask-and-speak.svg)

{{< flow steps="person:Type \"Change tonight's dinner to tacos\"|cloud:The Worker asks Claude, and looks up only the meals it needs|outside:Claude picks the meal and fills in the form|person:Check it, then Preview and Save|cloud:Written and read back, like any change" >}}

| | Ask Mantel | Speak |
|---|---|---|
| Where | The phone app, for the people you pick | A kitchen screen with a microphone, for anyone there |
| What it does | Answers questions; fills in a new event, event change, meal, meal change, birthday, countdown, note, poll or house guide task | Fills in a new event |
| What is sent | The question, first names, the date, and the events, meals (with the recipe if asked), countdowns and birthdays it looks up | The sound and first names to Cloudflare; the words, names and date to Claude |
| Never sent | The house guide, saved notes, polls and votes, photos, thermostats and lights, ids, keys and sign-ins. Email addresses are taken out, and links are cut to the site's name | Anything from the calendar |
| What Mantel keeps | No question and no answer; only counts and cost | No sound and no words; only seconds and cost |
| Limits | 20 a person and 40 a household a day, $40 a month | 20 a day, out of the same 40 and the same $40 |
{.wide}

**How good is it:** on 23 Dec we asked 32 questions with known answers about the made-up family. All 32 were right, for under a cent each, in about 2.3 seconds. The filled-in forms came later and are not in that test. It can still be wrong, so every answer lists the events and meals it came from.

**Why Speak listens only after a tap:** no wake word means no microphone open all day. It closes 1.8 seconds after the last word, or after 15 seconds. The speech-to-text is Whisper at Cloudflare, because Chromium's built-in one doesn't work without Google's keys. We don't yet know how well Speak copes with a noisy kitchen or unusual names.

**Why removing still takes a tap:** Claude can pick the wrong one, and there is no undo. So it shows the meal or event it found with a Delete button, and nothing goes until a person taps it.

{{< back to="feature-list" text="Back to the feature list" >}}

## Family

### The house guide {#house-guide}

{{< status works >}} **What happens:** the guide is written on a phone and kept in the `FamilyRoom` Durable Object. The Pi or PC keeps its own copy, so a sitter can still read it with the internet down.

{{< flow steps="person:Write contacts, instructions and to-dos on a phone|cloud:Kept in the family room|home:The kitchen keeps a copy for offline|person:A sitter opens it and ticks things off" >}}

**With a Google Doc:** Mantel and one document keep each other up to date. Mantel looks at the document every two minutes. Anyone who can edit it can change what the kitchen shows, so a sitter gets Viewer. {{< status unproven "a change in the Doc reaching the phone" >}}

**The guest Wi-Fi code** is drawn by Mantel, not by a website that would see the password. Anyone who can touch the screen can scan it, which is why it should be a guest network. {{< status unproven "a sitter's phone joining with it" >}}

### Countdowns

{{< status works "since 17 Dec" >}} **What happens:** a countdown is added from a phone and shows on the calendar and the screensaver until the day itself.

**How it works:** countdowns are kept in the `FamilyRoom` Durable Object, beside polls and trivia. The screen reads them every 5 minutes and keeps counting on its own clock if the internet drops.

- **Adding one:** a name, a day up to two years ahead, one of 32 icons, and Days or Sleeps, with an optional time of day. Up to three milestones ("Book the cabin") show as "Next stop" on the way.
- **On the calendar:** the nearest one is a chip beside today's date. A tap opens it big, with a path of stepping stones from the day it was added. In December, Christmas gets an advent row of 24 doors instead. On the last day it counts hours and minutes.
- **On the screensaver:** countdowns take a turn on the corner card ("Counting down").
- **The day itself:** from 6 AM, a silent full-screen celebration for 10 seconds: snow for Christmas, confetti or fireworks for others. Then the countdown screen opens and stays until someone taps Close, and the slideshow waits for it. Countdowns with the Plain look skip both. Today's tile takes the countdown's colour.
- **Birthdays:** each one becomes a countdown by itself on the 1st of its month. No birth year is kept. {{< status unproven "not yet seen on a real birthday" >}}

**Limits:** up to 12 at a time, and each one disappears the day after.

### Games, trivia and polls

**The touch games:** Mantel runs on a Raspberry Pi 5 with no hardware video decode, so they are drawn lightly: about 30 frames a second, only while someone is playing and the game is on screen. They pause whenever the screen sleeps or a doorbell or timer pops up. Every game and app closes the same way, with Close at the top right.

**Chess** is the exception: a 3D board drawn with Three.js, which draws only while something moves, with a Faster graphics setting for a slow GPU. The computer player runs in the background on the Pi, so the board stays smooth while it thinks. The game handles castling, en passant, promotion, and draws by repetition or the fifty-move rule. Games can be exported as PGN or FEN.

**Trivia and polls:** in trivia, the screen shows the question and everyone answers on their own phone; the game runs in the `FamilyRoom` Durable Object. A poll is asked on a phone and voted on a phone or the screen, by name, with one set of rules for both. Nothing checks who taps a name. That was a choice.

**Where the words and questions come from:** the day's word is picked on the Pi from a public-domain word list, with no internet needed. The answer reaches the page only once your game is over. Trivia questions come from the [Open Trivia Database](https://opentdb.com/) (CC BY-SA 4.0): 2,669 easy and medium questions, with politics, celebrities, dated questions and adult topics taken out.

### Phone notifications

**What happens:** each phone turns them on for itself, and picks what it wants: an event in 30 minutes, a new note, a poll vote, or the Smart Life plan ending.

**How it works:** the Worker sends them itself with standard Web Push, with no push company in between. One more Durable Object, `PushBox`, holds the key and the phones' push addresses.

**Limits:** an iPhone needs the Home Screen app and iOS 16.4 or later. Taking someone off the family list ends their sign-in, not their notifications, so remove their device on the Notifications page too.

### Texts to Mantel

**What happens:** a family member texts a Google Voice number and the words show on the screen as a sticky note.

**How it works:** three services, none of which is built for this, chained together, all free.

![Sequence: a text goes from Google Voice to Gmail to Email Routing to the Worker, is checked, and the Pi shows it as a sticky note](/images/mantel/mantel-texts-to-mantel.svg)

**Why this way:** a real SMS number costs money and registration, carrier email gateways are closing, and a forwarding app needs an always-on phone. Google Voice is free and forwards texts to email. Rejected: letting Mantel read the Gmail inbox (far too much access).

**Limits:** group texts and pictures are not supported. If Google changes the email format, texts [stop without any error](/mantel/when-something-breaks/#ai-photos-and-other-services) on the screen.

{{< back to="feature-list" text="Back to the feature list" >}}

## Smart home

### Nest thermostats

**What happens:** a tap goes from the Pi through the Worker to Google's official Smart Device Management API. The two Google projects and the one-time fee are on [Build your own](/mantel/setup/#accounts).

![Nest: one-time Google Cloud and Device Access setup, then each tap goes from the Pi through the Worker to Google's Smart Device Management API](/images/mantel/mantel-nest.svg)

**The 7-day trap, and the fix:** a Google OAuth app left in "Testing" gets refresh tokens that expire after 7 days. The fix was a Google Cloud project with the **Personal** user type, whose tokens don't carry that limit and which needs no Google review. {{< status works "a thermostat change more than 7 days after the switch went through" >}}

**Limits:** Mantel reads Nest at most once every 50 seconds whoever asks, and the screen reads only while House is open. Changes are capped at 30 in ten minutes. Google's own refusals (Eco on, thermostat off, no fan) come back as one plain sentence.

**If it breaks:** [smart home and doorbell](/mantel/when-something-breaks/#smart-home-and-doorbell).

### Smart Life lights and plugs

**What happens:** a tap goes through the Worker to the official cloud API of Tuya, the company behind the Smart Life app. There is no local hub.

![Smart Life: one-time Tuya cloud setup, then each tap goes through the Worker to Tuya, capped at 800 calls a day](/images/mantel/mantel-smart-life.svg)

**Why not Home Assistant:** we don't run one, and it would be one more always-on box to keep alive. The Worker already holds sign-ins safely, so it talks to Google and Tuya directly. Only the doorbell needs something running in the house.

**Limits:** Mantel stops at 800 Tuya calls a day. The data centre's host is fixed in code, so a Tuya project in another region needs a code change.

**The free plan runs out:** Tuya's free IoT Core plan is a trial that you extend by hand every six months, and Tuya reviews each request (ours took up to 4 days), so apply weeks before it ends. Mantel shows a yellow warning a week ahead, and can notify your phone two weeks ahead. The lights keep working until the end date.

**If it breaks:** [smart home and doorbell](/mantel/when-something-breaks/#smart-home-and-doorbell).

### The doorbell

**What happens:** someone presses the Ring doorbell, and a popup with a picture appears on the screen.

**How it works:** Ring has no public API for this, so the Pi keeps a hidden Chromium window signed in to ring.com, with web push turned on for rings only ([the settings](/mantel/setup/#accounts)). Chromium hands each alert to the desktop's notification service over D-Bus, the message system Linux programs use to talk to each other. Mantel's doorbell service listens there and counts only ring.com's "Ding Alert", never motion.

![Doorbell: Ring's web push reaches a hidden ring.com browser window, whose notification the doorbell service turns into a popup on the screen](/images/mantel/mantel-doorbell.svg)

**Why the odd route:** Mantel uses the open-source [ring-client-api](https://github.com/dgreif/ring) library (pinned to 14.3.0) for the Ring sign-in and live view. For alerts, though, the library registers as if it were an Android phone, and Ring stopped sending to that. We tested it on 6 and 7 Dec, even with its push receiver fixed. A real browser signed in to ring.com still gets them, and it's the only route we found that delivers in real time. Polling Ring for rings was rejected.

**The picture:** a battery doorbell without a Ring plan has no snapshot of the ring itself. So on each ring, the doorbell service opens live view through the library, and ffmpeg turns the first whole frame into a JPEG. A picture is shown only if it was taken at or after the ring, so an old frame never passes for the person at the door. It's kept in memory for 10 minutes and never saved to disk.

**What the popup does:** it says "Someone's at the door", with the doorbell's name, the time and the one picture, and a chime plays. Close puts it away, or it goes by itself after 2 minutes. There is no live video and no talking to the visitor. We see the popup in daily use; the cases below are how it's built, and we haven't checked each one.

- **During the slideshow:** the photos stop, and the calendar comes up with the popup on top.
- **During a game:** the popup covers it. Lightkeeper and Duck Dash pause. Trivia doesn't, so its clock keeps running on the phones.
- **With the screen asleep:** the screen wakes, and the chime follows about two seconds later. At night it goes dark again afterwards.

**If it breaks:** [smart home and doorbell](/mantel/when-something-breaks/#smart-home-and-doorbell).

{{< back to="feature-list" text="Back to the feature list" >}}

## Photos

### Five ways in

**What happens:** the route depends on how you add a photo, not on where you are.

- **The phone app** sends it through a private bucket in your own Cloudflare account.
- **The screen's QR code** sends it straight to the Pi over the home Wi-Fi.
- **A USB stick** is read by the Pi.
- **The Synology Photos app** and **the weekly Skylight export** put photos on the NAS (a storage box on the home network), and those never touch Cloudflare.

The NAS and the bucket are both optional: without a NAS, phone uploads and USB sticks fill the gap.

![Five ways a photo reaches the Pi: the phone app through Cloudflare R2, a QR code on home Wi-Fi, a USB stick, and Synology Photos or a Skylight export through the NAS](/images/mantel/mantel-photos.svg)

**Why a copy on the Pi:** the slideshow plays from it, so it keeps working when the NAS is asleep or the internet is down.

**Why not Skylight's photos:** Skylight's photo screensaver is a Plus feature, and skylight-mcp can't show Skylight's photos live (each link is signed and expires within about a week). Its `photos export` command copies them into a folder instead, once or on a schedule. We point it at our [Synology Photos](https://www.synology.com/en-us/dsm/feature/photos) album, which Mantel already mirrors, so they join the slideshow like any other photos.

### Getting the original home {#getting-the-original-home}

{{< status parts "one iPhone photo went the whole way on 23 Dec, with the jobs started by hand" >}} **What happens:** the screen needs only a 1920-pixel copy, so that goes first and shows within a minute or two. The full-size photo follows and waits in the bucket. It takes one to two hours to get home, or until morning if the NAS is off for the night.

**How it works:** once an hour the Pi moves the photo to a drop folder on the NAS, and a script there files it in the family's photo folder. The Pi still can't write to the photo library.

![Sequence: the phone sends a small copy and the full size to Cloudflare; the Pi hands the full size to the NAS, reads it back, and only then deletes it from Cloudflare](/images/mantel/mantel-photo-full-size.svg)

**Why it's read back first:** the waiting copy is deleted only after the Pi has read the same bytes back from the NAS. A file missing from the drop folder isn't proof: it could have been refused, lost or half copied. That full-size copy is the one thing Mantel ever deletes in the bucket; the small copies are add-only.

**Limits:** it stays inside Cloudflare's free 10 GB. Full-size photos stop at 6 GB and everything stops at 8.5 GB, with a message on the phone. Mantel refuses new photos rather than delete old ones to make room.

### The NAS side

**How it works:** the NAS copies the family's photo folder hourly to a read-only mirror the Pi mounts. Photos deleted on the screen go back as requests, and only a root-only script on the NAS acts on them. The Pi's photo job never deletes anything when the share looks empty or unmounted. The Synology steps are on [Build your own](/mantel/setup/#accounts).

![Synology NAS: a Synology Photos folder copied hourly to a read-only mirror the Pi mounts, plus delete-request and backup shares](/images/mantel/mantel-nas-photos.svg)

**If it breaks:** [AI, photos and other services](/mantel/when-something-breaks/#ai-photos-and-other-services).

{{< back to="feature-list" text="Back to the feature list" >}}

## Screen

### Turning the screen to portrait

{{< status works "since 18 Dec" >}} **What happens:** you pick a side in Settings and the picture turns. It's a switch, not a sensor.

{{< flow steps="person:Pick Top left or Top right in Settings|home:The calendar page asks the screen service|home:The display output turns|home:The touch calibration is rewritten to match|home:The layout follows the screen's new shape" >}}

**How it works:** the calendar page asks a small service on the Pi to turn the display output (`wlr-randr`). The Pi's window manager doesn't turn the touch with the screen, so the same service rewrites the touchscreen's calibration matrix on every turn, or taps would still land where landscape had them. It also resizes the recipe and app viewer's window. The layout follows the screen's real shape through CSS, not the setting.

**Limits:** a recipe site laid out wider than a portrait screen shows a sideways scrollbar in the viewer.

**Is there a tilt sensor?** Not yet, and adding one isn't only hardware. The picture, the touch and the layout would already follow a turn, but a sensor needs a small code change: a reader on the Pi that waits for the screen to stop moving before turning it, the calendar page following that turn (today the Settings switch would show the old value), and an "Automatic" choice so the switch and the sensor don't fight.

### Volume and full screen {#volume}

{{< status works "since 20 Dec" >}} **What happens:** the volume can be set from the screen or a phone, and it holds.

{{< flow steps="person:Tap − or + on the phone's Lights and heat page|cloud:The Worker keeps the request|home:The Pi picks it up, checking every 10 seconds|home:The sound output changes" >}}

**How it works:** the level is a screen setting saved on the Pi, so it survives a reboot. A small service on the Pi sets the main sound output (`wpctl`), checks the level every 10 seconds and puts it back if it moved: a monitor that reconnects comes back at full. Pause and Play reach only the music app's own browser window, never the doorbell's.

**Full screen without an Esc key:** a full-screen video covers Mantel's own bar, and a touch screen has no Esc key to get back. So a small browser extension draws the same bar over the video for 4 seconds after each touch. If a finger can't reach it, full screen ends at once.

### Sleep and wake

{{< status works >}} **What happens:** off means off. The monitor really goes to standby.

{{< flow steps="home:Sleep hours start|home:Screen service powers HDMI off|home:Monitor goes to standby|person:A touch powers it back on|home:A watchdog restarts the browser after 2 minutes of silence, then waits 10 minutes, doubling to an hour" >}}

**Staying dark all night:** {{< status works "dark all night, awake in the morning, since 14 Dec" >}} A few seconds after the screen went off, the monitor briefly dropped off HDMI and came back. The Pi took it for a new screen and lit it, Mantel turned it off again, and it flashed blue all night. The Pi now keeps the HDMI port marked as connected, so the monitor stays asleep.

**If it breaks:** [screen and hardware](/mantel/when-something-breaks/#screen-and-hardware).

{{< back to="feature-list" text="Back to the feature list" >}}
