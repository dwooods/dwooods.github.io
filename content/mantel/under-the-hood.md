---
title: "Under the hood"
description: "How the pieces fit: the screen, the phone, the cloud worker and the services behind them."
weight: 6
type: mantel
draft: false
date: 2026-12-12
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
aliases: ["/mantel/story/"]
---

How the pieces fit: what lives at home, what runs in the cloud, which outside services it talks to, how each feature flows through them, and what the screen shows when something breaks. The accounts behind all this are on [Build your own](/mantel/setup/#accounts).

## How it all fits together

These diagrams show how Mantel's pieces connect, what each request goes through, where it can break and what the
screen shows when it does, and why each path was picked over the obvious alternative. Everything here comes from the
public code at [github.com/dwooods/mantel](https://github.com/dwooods/mantel) and its docs, plus the project's own
build notes. Where a step is inferred rather than read from code, it says so.

Every host name, address and id on this page is a placeholder or a public vendor host.

## The big picture

The main path is short: the kitchen screen and the phones talk to one Cloudflare Worker, and the Worker talks to
Skylight, or to Google Calendar in a home without Skylight. The Worker sits behind Cloudflare Access, holds the Skylight,
Google, Nest, Tuya and Claude keys, and is the only part that calls those services for Mantel.

The exceptions are the few things the Pi calls directly: weather, the doorbell, and the web apps on the Apps screen.

![The screen and phones reach one Cloudflare Worker through Access; the Worker alone calls Skylight, Google, Nest, Tuya and Places, while the Pi calls weather, the doorbell and apps directly](/images/mantel/mantel-big-picture.svg)

Two services joined after this drawing: Claude, for [Ask Mantel and Speak](#ask-mantel-and-speak), and Cloudflare's own
speech-to-text for Speak. The Worker calls both.

Inside the Pi, each job is its own small service, so one crashing does not take the screen with it. Everything listens
on 127.0.0.1 except the photo upload page, which is the only port open to the home network.

![Services on the Pi: calendar page, Mantel server, screen service, viewer, upload listener, photo job, doorbell service and watchdogs](/images/mantel/mantel-inside-the-pi.svg)

### The same thing on a PC {#on-a-pc}

{{< status parts "one PC, since 28 Dec" >}} Mantel also runs on a 2015 Lenovo all-in-one touchscreen, on Debian 13 Linux installed
beside Windows. The Pi's system is Debian 13 with the labwc desktop too, so the code, the services and the deploy
command are the same. Where this page says "the Pi", the PC does the same job, apart from these:

| | Raspberry Pi | PC |
|---|---|---|
| Video apps | The system's own Chromium plays protected video | Debian's Chromium, with the Widevine part borrowed from Google Chrome |
| Turning the screen off | The monitor goes to standby over HDMI | The built-in backlight goes off |
| Microphone | None, so no Speak | Built in |
| Wi-Fi watchdog and CPU log | Yes | Not needed; both are for the Pi's own parts |
| Raspberry Pi Connect | Yes | Not available |
{.wide}

**Why not Google Chrome itself:** since version 137, Chrome ignores the switch that loads an extension from a folder. Mantel's
page guard and full-screen bar are extensions like that. Debian's Chromium still loads them.

**Why not Windows:** the Pi's services would have needed Windows versions. With Linux, almost nothing had to be written. The PC is
still a trial: the doorbell, USB sticks and new photos stay on the Pi for now. [How to set one up](/mantel/setup/#touchscreen-pc).

## One Skylight integration, used two ways

Mantel does not have its own Skylight code. There is one integration,
[skylight-mcp](https://github.com/dwooods/skylight-mcp), and it is published two ways from the same package:

- **As an MCP server**, for AI assistants. This is how Duet, Claude's AI assistant, plans our dinners
  ([How an AI assistant plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/)). A
  hosted copy runs on a Cloudflare Worker for Duet, and a local copy runs on the Mac for Claude there.
- **As a library**, for code. Mantel's Worker imports `createSkylight` from the package root and the sign-in helpers
  from `/setup`, pinned to one exact version, and calls typed functions such as `calendar.events` and
  `meals.sittings`.

All three sit on the same Skylight client inside the package (read from the code: the MCP server, the hosted Worker
and the library entry all import the same `src/api` client and endpoints). A fix or a newly found Skylight quirk
lands once and every user of the package gets it.

![One skylight-mcp package: Duet, Claude on the Mac and the Mantel Worker each sign in on their own and share one Skylight client, which reaches Skylight's free and Plus features](/images/mantel/mantel-skylight-one-integration.svg)

**Why one integration and not two.** Skylight has no official API, so the client is reverse-engineered, and it
breaks when Skylight changes something. Two clients would mean finding and fixing every break twice. The MCP server
already handled sign-in, token refresh and Skylight's odd record shapes, so on 2026-10-31 the decision was that
Mantel imports skylight-mcp as a library instead of talking to Skylight itself. The rule that came with it: Mantel
never works around the library. A missing field or a new kind of write goes into a skylight-mcp release first, and
Mantel moves its pinned version.

**Why the two faces differ.** An MCP server hands an AI model a set of tools, and the model decides when to call
them. That fits planning a week of dinners in a chat. A screen that redraws every five minutes and a phone form that
must show an exact preview need plain function calls with fixed inputs and outputs. The library also returns plain
objects with no emails, account ids or feed addresses in them, so Mantel never holds those.

**Each user signs in on its own.** Duet, the Mac and Mantel each hold their own Skylight sign-in. Skylight's refresh
tokens work once: if two programs shared one, the first to refresh would sign the other out.

**Free and paid.** We pay for Skylight Plus, so meals are on. Mantel shows and edits meals through the library, the
same as Duet does through the MCP server. What Skylight charges for, from Skylight's support pages as read on
2026-10-31:

| Skylight feature | Free or Plus | Used by Mantel? |
|---|---|---|
| Events: add, edit, delete | Free | Yes, read and write |
| Calendar sync (Google, iCloud, calendar feeds from a link) | Free | Yes: reads them, and adds and removes feeds from the phone |
| Chores, lists | Free | Chores read for today only; lists no |
| Meals and recipes | Plus | Yes, read and write |
| Sidekick | Plus | No, we use it in the Skylight app |
| Photo screensaver | Plus | No, Mantel has its own slideshow |
| Messages, people and labels, rewards | Unknown | People and labels yes; messages and rewards no |

Free and Plus come from Skylight's support articles, checked 31 Oct 2026. Skylight's own list of Plus features says it is incomplete, so the last row stays unknown until checked.

## Where each secret lives

| Secret | Where it lives | Who can use it |
|---|---|---|
| Skylight sign-in (access and refresh tokens) | `SkylightSession` Durable Object | Only that object. No route, log line or error ever returns it |
| Nest client secret and refresh token, Tuya access secret | `HomeSession` Durable Object | Only that object. Typed once into password fields on Manage > Home |
| Google Places key, optional Google service account key | Wrangler secrets | The Worker |
| Google access token (an hour long, traded for with the service account key; no refresh token) | `GoogleSession` Durable Object | Only that object |
| Claude API key | Wrangler secret | The Worker |
| Who may text Mantel | `TextsBox` Durable Object | The Worker. Numbers never appear in a URL or a log |
| Account ids, team domain, Access audience tag | A config file that git ignores | Deploys from the Mac |
| The Pi's Access service token | A root-only file on the Pi, loaded into the Mantel server when it starts | The Mantel server |
{.wide}

One more Durable Object, `FamilyRoom`, holds no account credential: it's the shared room for polls, trivia, countdowns,
birthdays, meal likes and the house guide, and it keeps the Today in history lines. The one password in it is the guest Wi-Fi's. Daily word games, chess games and the arcade best scores stay on the Pi.

A stolen Pi holds no Skylight, Nest or Tuya credential and none of Mantel's Google keys. Its service token only lets it
ask the Worker. Revoke that token in Cloudflare and the Worker stops answering it.

Nothing on the internet can open a connection to the screen. Mantel's own services answer only on the Pi, except photo
upload, which the home network can reach on purpose. Security updates are automatic, and the always-on browser restarts itself overnight to pick them up.

## How each feature flows

### Reading the week

The Pi asks the Worker for the week every five minutes, and not at all during the screen's sleep hours (about a third of
all calls saved). The calendar page on the screen only ever talks to the Pi.

![Sequence: the Pi asks the Worker for the week through Access every five minutes; the Worker reads Skylight and Google and returns one week](/images/mantel/mantel-reading-the-week.svg)

**Why the Skylight client lives inside one Durable Object:** refresh tokens work once. If every request built its
own client, two requests at the same moment could both send the old refresh token, and one of them would sign
Mantel out. One object per household means one client and one refresh at a time.

**Why the Worker checks the Access token itself:** a mistake in the Access policy should lock everyone out, not let
everyone in. With the Access settings missing, the Worker refuses every request.

### Signing Mantel in to Skylight

This is done once, from a desktop browser, on the Manage page. Skylight's sign-in uses a one-way challenge (PKCE,
read from the code): the secret half stays in the Durable Object, and only the challenge goes to Skylight.

![Sequence: signing Mantel in to Skylight once from the Manage page, with the tokens kept in the SkylightSession object](/images/mantel/mantel-skylight-sign-in.svg)

The Skylight password never touches Mantel. The pasted address goes in a POST body from a password field, never in
a URL, so it does not land in browser history or Cloudflare's logs.

### Changing the calendar: preview, then commit

Every change to Skylight, from the screen or a phone, is two steps. The preview changes nothing and shows exactly what
will happen. The commit checks everything again, writes, and reads the result back.

![Sequence: a change is previewed, then committed, written to Skylight and read back, with done, not confirmed and outcome unknown results](/images/mantel/mantel-preview-then-commit.svg)

**Why so careful:** these writes reach the family's phones through Skylight's Google sync, and some calendars belong
to other people. A double tap must not make two events, and a write that may have landed must never be sent again
blind. Skylight's event ids change when an event is edited, so Mantel never stores them: it holds an id only while a
sheet is open, and groups repeats by series. For a repeating event the person always picks which ones (this one,
this and later, all); Mantel never guesses.

Thermostats and lights are the one exception: a tap applies at once with no preview, because the tile shows the
device's own state read back a moment later.

### Ask Mantel and Speak {#ask-mantel-and-speak}

{{< status works "questions since 23 Dec, Speak since 28 Dec" >}} Both use Claude Sonnet 5.6, and in both Claude only fills in a form. There is no way
for it to save one: it has no tool that writes, and a person's own tap goes through the same preview as any other change.

![Ask Mantel sends a question and the matching events to Claude and gets back an answer or a filled-in form. Speak sends up to 15 seconds of sound and first names to Whisper at Cloudflare, then the text to Claude. Nothing is saved until a person taps](/images/mantel/mantel-ask-and-speak.svg)

{{< flow steps="person:Type \"Change tonight's dinner to tacos\"|cloud:The Worker asks Claude, and looks up only the meals it needs|outside:Claude picks the meal and fills in the form|person:Check it, then Preview and Save|cloud:Written and read back, like any change" >}}

| | Ask Mantel | Speak |
|---|---|---|
| Where | The phone app, for the people you pick | A kitchen screen with a microphone, for anyone there |
| What it does | Answers questions; fills in a new event, meal, meal change, birthday, countdown, note, poll or house guide task | Fills in a new event |
| What is sent | The question, first names, the date, and the events, meals (with the recipe if asked), countdowns and birthdays it looks up | The sound and first names to Cloudflare; the words, names and date to Claude |
| Never sent | The house guide, saved notes, polls and votes, photos, thermostats and lights, ids, keys and sign-ins. Email addresses are taken out, and links are cut to the site's name | Anything from the calendar |
| What Mantel keeps | No question and no answer; only counts and cost | No sound and no words; only seconds and cost |
| Limits | 20 a person and 40 a household a day, $40 a month | 20 a day, out of the same 40 and the same $40 |
{.wide}

**How good is it:** on 23 Dec we asked 32 questions with known answers about the made-up family. All 32 were right, for under a
cent each, in about 2.3 seconds. The filled-in forms came later and are not in that test. It can still be wrong, so every
answer lists the events and meals it came from.

**Why Speak listens only after a tap:** no wake word means no microphone open all day. It closes 1.8 seconds after the last word,
or after 15 seconds. We don't yet know how well it copes with a noisy kitchen or unusual names.

**Why it can't remove things yet:** adding came first because a wrong form costs nothing. Removing a meal, and changing or
removing an event, are built and tested with stand-ins, but not switched on yet.

### The house guide {#house-guide}

{{< status works >}} The guide is written on a phone and kept in the `FamilyRoom` Durable Object. The Pi or PC keeps its own copy, so a sitter can still
read it with the internet down.

{{< flow steps="person:Write contacts, instructions and to-dos on a phone|cloud:Kept in the family room|home:The kitchen keeps a copy for offline|person:A sitter opens it and ticks things off" >}}

**With a Google Doc:** Mantel and one document keep each other up to date. Mantel looks at the document every two minutes. Anyone who can
edit it can change what the kitchen shows, so a sitter gets Viewer. {{< status unproven "a change in the Doc reaching the phone" >}}

**The guest Wi-Fi code** is drawn by Mantel, not by a website that would see the password. Anyone who can touch the screen can scan it, which
is why it should be a guest network. {{< status unproven "a sitter's phone joining with it" >}}

### Calendar subscriptions by link

{{< status works >}} From the phone, a family member can paste a calendar feed's link, preview it, subscribe, pick
whose calendar it belongs to, and unsubscribe later. Mantel does this through the library (`calendar.addFeed`,
`removeFeed`, `setFeedPeople`), so the feed lives in Skylight like any other synced calendar. Each subscribe or
unsubscribe uses a one-time ticket, so a double tap can't do it twice. The feed's address is treated as a secret: the
library hands back only its scheme and host, so Mantel never shows or stores the full link.

### Countdowns

{{< status works "since 17 Dec" >}} Countdowns are added from a phone and kept in the `FamilyRoom` Durable Object, beside polls and
trivia. The screen reads them every 5 minutes and keeps counting on its own clock if the internet drops.

- **Adding one:** a name, a day up to two years ahead, one of 32 icons, and Days or Sleeps. Up to 12 at a time, and each
  one disappears the day after.
- **Birthdays:** each one becomes a countdown by itself on the 1st of its month. No birth year is kept. {{< status unproven "the first starts on 1 January" >}}
- **Extras:** an optional time of day, and up to three milestones ("Book the cabin"), shown as "Next stop" on the way.
- **On the calendar:** the nearest one is a chip beside today's date. A tap opens it big, with a path of stepping stones
  from the day it was added. In December, Christmas gets an advent row of 24 doors instead.
- **The last day:** it counts hours and minutes ("Tomorrow is Christmas!").
- **On the screensaver:** countdowns take a turn on the corner card ("Counting down").
- **The day itself:** a full-screen celebration on the first wake of the morning, silent and gone in 10 seconds: snow for
  Christmas, confetti or fireworks for others. Today's tile takes the countdown's colour.

### Games, trivia and polls

**Games on a Pi.** Mantel runs on a Raspberry Pi 5 with no hardware video decode, so the touch games are drawn lightly: about 30 frames a second, only while someone is playing and the game is on screen. They pause whenever the screen sleeps or a doorbell or timer pops up. Every game and app closes the same way, with Close at the top right. Chess is the exception to the frame rate: a 3D board drawn with Three.js, which draws only while something moves, with a Faster graphics setting for a slow GPU. The computer player runs in the background on the Pi, so the board stays smooth while it thinks. The game handles castling, en passant, promotion, and draws by repetition or the fifty-move rule. Games can be exported as PGN or FEN.

**Trivia and polls.** In trivia, the screen shows the question and everyone answers on their own phone; the game runs in the `FamilyRoom` Durable Object. A poll is asked on a phone and voted on a phone or the screen, by name, with one set of rules for both. Nothing checks who taps a name. That was a choice.

**Where the words and questions come from.** The day's word is picked on the Pi from a public-domain word list, with no internet needed. The answer reaches the page only once your game is over. Trivia questions come from the [Open Trivia Database](https://opentdb.com/) (CC BY-SA 4.0): 2,669 easy and medium questions, with politics, celebrities, dated questions and adult topics taken out.

### Phone notifications

Each phone turns them on for itself, and picks what it wants: an event in 30 minutes, a new note, a poll vote, or the
Smart Life plan ending. An iPhone needs the Home Screen app and iOS 16.4 or later. The Worker sends them itself with
standard Web Push, with no push company in between. One more Durable Object, `PushBox`, holds the key and the phones'
push addresses.

**One limit:** taking someone off the family list ends their sign-in, not their notifications, so remove their device on
the Notifications page too.

### Texts to Mantel

A family member texts a Google Voice number and the words show on the screen as a sticky note. Three services none of
which is built for this, chained together, all free.

![Sequence: a text goes from Google Voice to Gmail to Email Routing to the Worker, is checked, and the Pi shows it as a sticky note](/images/mantel/mantel-texts-to-mantel.svg)

**Why this chain:** a real SMS number costs money and registration, carrier email gateways are closing, and a
forwarding app needs an always-on phone. Google Voice is free and forwards texts to email. Rejected: letting Mantel
read the Gmail inbox (far too much access). The cost: if Google changes the email format, texts stop without any
error on the screen. Group texts and pictures are not supported.

### Nest thermostats

Nest goes through Google's official Smart Device Management API. The two Google projects and the one-time fee are on
[Build your own](/mantel/setup/#accounts).

![Nest: one-time Google Cloud and Device Access setup, then each tap goes from the Pi through the Worker to Google's Smart Device Management API](/images/mantel/mantel-nest.svg)

**The 7-day trap, and the fix:** a Google OAuth app left in "Testing" gets refresh tokens that expire after 7 days.
The fix was a Google Cloud project with the **Personal** user type, whose tokens don't carry that limit. {{< status works "a thermostat change more than 7 days after the switch went through" >}}

**Limits:** Mantel reads Nest at most once every 50 seconds whoever asks, and the screen reads only while House is open.
Changes are capped at 30 in ten minutes. Google's own refusals (Eco on, thermostat off, no fan) come back as one plain
sentence.

### Smart Life lights and plugs

Smart Life devices go through Tuya's official cloud API, not a local hub. Tuya is the company behind the Smart Life
app.

![Smart Life: one-time Tuya cloud setup, then each tap goes through the Worker to Tuya, capped at 800 calls a day](/images/mantel/mantel-smart-life.svg)

**Limits:** Mantel stops at 800 Tuya calls a day. The free IoT Core plan is a trial that you extend by hand every six months, and Tuya reviews each request (ours took up to 4 days), so apply weeks before it ends. Mantel shows a yellow warning a week ahead, and can notify your phone two weeks ahead. The lights keep working until the end date. The data
centre's host is fixed in code, so a Tuya project in another region needs a code change.

**Why not Home Assistant:** we don't run one, and it would be one more always-on box to keep alive. The Worker already
holds sign-ins safely, so it talks to Google and Tuya directly. Only the doorbell needs something running in the
house.

### Photos

There are five ways in, and the route depends on how you add a photo, not on where you are. The phone app sends it
through a private bucket in your own Cloudflare account. The screen's QR code sends it straight to the Pi over the home
Wi-Fi. A USB stick is read by the Pi. The Synology Photos app and the weekly Skylight export put photos on the NAS, and
those never touch Cloudflare. The NAS and the bucket are both optional.

![Five ways a photo reaches the Pi: the phone app through Cloudflare R2, a QR code on home Wi-Fi, a USB stick, and Synology Photos or a Skylight export through the NAS](/images/mantel/mantel-photos.svg)

The slideshow plays from the Pi's own copy, so it keeps working when the NAS is asleep or the internet is down. The
small copies in the bucket are add-only. A full-size photo is the one thing Mantel ever deletes there.

#### Getting the original home {#getting-the-original-home}

{{< status parts "one iPhone photo went the whole way on 23 Dec, with the jobs started by hand" >}} The screen needs only a 1920-pixel copy, so that goes first and shows within a minute or two. The full-size photo
follows and waits in the bucket. Once an hour the Pi moves it to a drop folder on the NAS, and a script there files it in
the family's photo folder. The waiting copy is deleted only after the Pi has read the same bytes back from the NAS. A file
missing from the drop folder isn't proof: it could have been refused, lost or half copied. It takes one to two hours, or
until morning if the NAS is off for the night.

![Sequence: the phone sends a small copy and the full size to Cloudflare; the Pi hands the full size to the NAS, reads it back, and only then deletes it from Cloudflare](/images/mantel/mantel-photo-full-size.svg)

The Pi still can't write to the photo library. And it stays inside Cloudflare's free 10 GB: full-size photos stop at 6 GB
and everything stops at 8.5 GB, with a message on the phone. Mantel refuses new photos rather than delete old ones to
make room.

**Why not Skylight's photos:** Skylight's photo screensaver is a Plus feature, and skylight-mcp can't show Skylight's
photos live (each link is signed and expires within about a week). Its `photos export` command copies them into a folder
instead, once or on a schedule. We point it at our
[Synology Photos](https://www.synology.com/en-us/dsm/feature/photos) album, which Mantel already mirrors, so they join
the slideshow like any other photos. Phone uploads and USB sticks fill the gap for a home without a NAS.

**The NAS side.** The NAS copies the family's photo folder hourly to a read-only mirror the Pi mounts. Photos
deleted on the screen go back as requests, and only a root-only script on the NAS acts on them. The Pi's photo job
never deletes anything when the share looks empty or unmounted. The Synology steps are on
[Build your own](/mantel/setup/#accounts).

![Synology NAS: a Synology Photos folder copied hourly to a read-only mirror the Pi mounts, plus delete-request and backup shares](/images/mantel/mantel-nas-photos.svg)

### The doorbell

Ring has no public API for this. The working path is the one ring.com's own website uses.

![Doorbell: Ring's web push reaches a hidden ring.com browser window, whose notification the doorbell service turns into a popup on the screen](/images/mantel/mantel-doorbell.svg)

**Why the odd route:** Mantel uses the open-source [ring-client-api](https://github.com/dgreif/ring) library (pinned
to 14.3.0) for the Ring sign-in and live view. For alerts, though, the library registers as if it were an Android
phone, and Ring stopped sending to that. We tested it on 6 and 7 Dec, even with its push receiver fixed. A real browser
signed in to ring.com still gets them. So the Pi keeps a hidden Chromium window signed in to ring.com, with web push turned on for rings only
([the settings](/mantel/setup/#accounts)). Chromium
hands each alert to the desktop's notification service over D-Bus, and the doorbell service counts only ring.com's
"Ding Alert", never motion. Polling Ring for rings was rejected.

**The picture:** a battery doorbell without a Ring plan has no snapshot of the ring itself. So on each ring, the
doorbell service opens live view through the library, and ffmpeg turns the first whole frame into a JPEG. A picture is
shown only if it was taken at or after the ring, so an old frame never passes for the person at the door. It's kept in
memory for 10 minutes and never saved to disk.

### Turning the screen to portrait

{{< status works "since 18 Dec" >}} It's a switch, not a sensor. The calendar page asks a small service on the Pi to turn the display output (`wlr-randr`). The Pi's window manager doesn't turn the touch with the screen, so the same service rewrites the touchscreen's calibration matrix on every turn, or taps would still land where landscape had them. The layout follows the screen's real shape through CSS, not the setting.

{{< flow steps="person:Pick Top left or Top right in Settings|home:The calendar page asks the screen service|home:The display output turns|home:The touch calibration is rewritten to match|home:The layout follows the screen's new shape" >}}

The same service resizes the recipe and app viewer's window on each turn. One limit: a recipe site laid out wider than a portrait screen shows a sideways scrollbar in the viewer.

**Is there a tilt sensor?** Not yet, and adding one isn't only hardware. The picture, the touch and the layout would already follow a turn, but a sensor needs a small code change: a reader on the Pi that waits for the screen to stop moving before turning it, the calendar page following that turn (today the Settings switch would show the old value), and an "Automatic" choice so the switch and the sensor don't fight.

### Volume

{{< status works "since 20 Dec" >}} The level is a screen setting saved on the Pi, so it survives a reboot. The page asks a small service on the Pi to set the Pi's main sound output (`wpctl`), and that service checks the level every 10 seconds and puts it back if it moved: a monitor that reconnects comes back at full.

{{< flow steps="person:Tap − or + on the phone's House page|cloud:The Worker keeps the request|home:The Pi picks it up, checking every 10 seconds|home:The sound output changes" >}}

Pause and Play reach only the music app's own browser window, never the doorbell's.

**Full screen without an Esc key.** A full-screen video covers Mantel's own bar, and a touch screen has no Esc key to get back. So a small browser extension draws the same bar over the video for 4 seconds after each touch. If a finger can't reach it, full screen ends at once.

### Sleep and wake

{{< status works >}} Off means off: the monitor really goes to standby.

{{< flow steps="home:Sleep hours start|home:Screen service powers HDMI off|home:Monitor goes to standby|person:A touch powers it back on|home:A watchdog restarts the browser after 2 minutes of silence, then waits 10 minutes, doubling to an hour" >}}

{{< status works "dark all night, awake in the morning, since 14 Dec" >}} A few seconds after the screen went off, the monitor briefly dropped off HDMI and came back. The Pi took it for a new screen and lit it, Mantel turned it off again, and it flashed blue all night. The Pi now keeps the HDMI port marked as connected, so the monitor stays asleep.

### The screen reports its own health

{{< status works >}} A check from the cloud can't see the house's own link, so the screen measures itself. Amber "Having trouble" means a call took over 5 seconds or some failed; red means half are failing or no report for 3 minutes.

{{< flow steps="home:The Pi times every call to the last byte|home:Reports every minute|cloud:Worker|person:Manage tiles on the phone: green, amber “Having trouble”, or red" >}}

![The phone's "Mantel" tile in its three states: green, amber "Having trouble" and red](/images/mantel/phone-manage-three-states.jpg "From demo mode. Amber and red were faked with made-up health reports.")

### Automatic Wi-Fi recovery

{{< status works >}} The Pi asks the router as well as the internet. A silent router means the Pi's own link is stuck, so it acts. A router that answers while the internet is dead means an outage, so it waits. The story is in [the blog post](/posts/mantel-digital-calendar/).

{{< flow steps="home:Test download every 15 minutes, and ping the router every minute in between|home:Router silent for about 3 minutes|home:Reload the Wi-Fi driver|home:Reboot only if that didn't help (at most once a day)" >}}

If you build one, don't leave a remote screen share open on the screen. Twice it left the Wi-Fi joined but carrying nothing. The screen share's new quality menu helps a little, but even Low still uploads about 43 Mbps while video plays. Use it to check the screen, then close it.

## When things fail, and what the screen shows

![What the screen shows when reading the week works, loses only the meals, is signed out, is refused or can't connect](/images/mantel/mantel-failure-states.svg)

The rule everywhere is fail closed: show a clear stale or signed-out state, never quietly switch to another sign-in, and
never say "Nothing planned" when the truth is "couldn't read".

**A switch for a long Skylight outage.** {{< status unproven "using it in a real outage" >}} If you connect Google Calendar, the phone's Manage page has a **Run without
Skylight** switch. A person turns it on; Mantel never does it by itself. While it's on, events are read from and added to Google Calendar, and meals come from
Mantel's own copy, which it makes every hour (a week back and eight weeks ahead). Two costs: repeating events have to be
added in Google, and nothing you add is copied back to Skylight when you turn the switch off.

**Google beside Skylight.** With the switch off, a connected Google calendar is still read on every refresh, so its events show when Skylight is signed
out, with a line on the screen saying so.

**When only part of a read fails:** if meals can't be read, the calendar stays current and Meals says so. If Skylight's
events can't be read and no Google calendar is connected, the screen treats it like an outage: "Can't reach the calendar
right now", with the last good week.

**With no internet at all:** the calendar shows the last good week for up to 6 hours, and the slideshow keeps playing
from the Pi's own copy. Weather hides after 3 hours. Daily word, Lightkeeper, Duck Dash and Chess run entirely on the Pi,
scores and saved games included, so they carry on as normal. The dad jokes are a hand-picked list stored on the Pi, so they keep their
turn on the corner card. Quotes stay on the last set that arrived. Today in history falls back to a hand-read snapshot
that ships with Mantel. Countdowns keep the last list the screen read and keep counting down on the screen's own clock.
Polls stay on screen, but a vote is refused. Trivia stops, because the game lives in Cloudflare. Texts, House, the
doorbell and the apps stop, and the viewer says "No internet". Changes are refused, never queued to send later.

| What breaks | What you see | Recovery or next step |
|---|---|---|
| Home Wi-Fi drops | Last good week with its time; retries within seconds | A watchdog rejoins after 2 minutes offline |
| Wi-Fi joined but carrying nothing | Apps and the viewer say "No internet" | After about 3 minutes without the router answering, the Wi-Fi driver reloads; a reboot if that fails, capped daily |
| Plex's web player flips itself between play and pause on the first play | Video stutters | Mantel ignores a burst of pauses nobody tapped; a real tap on Pause still works |
| Wikipedia's On This Day feed is down | The last good lines for that date (kept 7 days), or a list checked before it shipped | Retries on its own |
| The screen's browser page dies | White screen for about 2 minutes, until the watchdog restarts the browser | A watchdog restarts the browser, then waits 10 minutes before trying again, doubling to an hour |
| Cloudflare or the Worker is down | "Can't reach the calendar", last good week kept | Retries on its own |
| Only Skylight's events can't be read | Google's events stay current, and Skylight's last good ones stay beside them with their time (inferred, not yet seen) | Retries within a minute; kept up to six hours |
| Service token expired or policy wrong | "Access refused" at once | Make a new token in Zero Trust, put it on the Pi |
| Skylight sign-in lost (a refresh token spent) | "Signed out" at once | Sign in again on the Manage page |
| Skylight changes its private API | Meals say they could not be read, or the calendar says it can't be reached, depending on what changed | A skylight-mcp fix and release, then a Mantel version bump |
| A change may or may not have landed | "Check the calendar before trying again" | Look, then retry by hand |
| Claude is busy, slow, or out of credit | Ask Mantel or Speak says so; everything else works as usual | Try again, or fill in the form by hand |
| Skylight is down for days | The last good week for up to 6 hours, then no events | Turn on Run without Skylight on Manage, if Google Calendar is connected (never used in a real outage) |
| Nest refuses a token refresh | House shows signed out | Connect Nest again on the Manage page |
| 800 Tuya calls used today | Lights shown as busy | The cap resets at midnight UTC |
| Tuya free plan lapses | Lights signed out or unavailable (inferred from code; not yet seen) | Extend the trial on Tuya's site weeks before it ends (Tuya reviews each request; ours took up to 4 days). Mantel shows a yellow warning a week ahead, and can notify your phone two weeks ahead |
| Weather service down | Last reading, hidden after 3 hours | Reads again every 15 minutes |
| Google changes the Voice email format | Texts stop, silently | Fix by hand: the Worker log gives a reason code for each dropped text, then the email reader needs a code change |
| ring.com changes its alert wording | Rings stop; Status may still say Working | Code change to the listener |
| NAS off or unreachable | Slideshow keeps the Pi's copies; nothing is deleted. New full-size photos wait and go over when it's back | Next hourly run |
| Address search over its daily cap | Find address is refused | Resets the next day |
| A micro-HDMI port loses the screen's details (EDID) | A stretched picture: the Pi falls back to 1024x768 | Use the other HDMI port, then check the screen size the Pi reports |
| Screen won't wake | Stays dark after a touch (seen once, with an overclock and a graphics driver update) | Stock clock speeds; update the OS deliberately |
| Power cut or reboot | Every service starts on boot; in sleep hours the page starts dark | The photo job catches up on its missed run |
| Ring refuses the doorbell's token | The popup still shows, without a picture (inferred, not yet seen) | Sign the doorbell service in to Ring again |
{.wide}

## Shipping a change

![Shipping a change: local tests, a pre-push guard, a pull request with CI, then a Worker deploy and a Pi deploy with a smoke check](/images/mantel/mantel-shipping-a-change.svg)

The repo is public, so every push is published the moment it lands. A pre-push hook refuses a push that trips
gitleaks or contains any term from a private list of household details, checked commit by commit. Tests never touch
the real Skylight: they run the Worker in Cloudflare's own runtime against a fake. The screen reloads itself when the
Pi's files change, but waits while someone is using it.

## Why this path, in one table

| Choice | Instead of | Why |
|---|---|---|
| One skylight-mcp package, used as an MCP server and as a library | Mantel's own Skylight client | One reverse-engineered client to keep working, not two |
| Calendar, thermostat and light sign-ins in a Cloudflare Worker's Durable Objects | Keys on the Pi | A stolen Pi holds no calendar, thermostat or light keys; one place refreshes each token |
| Cloudflare Access in front of everything | Mantel's own logins | Family email sign-in and a revocable service token, with no passwords to store |
| `workers.dev` first, then our own address for the phones | Only the `workers.dev` address | Easier to type and remember on a phone; same Access application, so nothing else moved |
| Preview, then commit, with a read-back | Write and hope | Writes reach other people's phones; never a duplicate, never a blind retry |
| Google Voice, Gmail, Email Routing for texts | A rented SMS number | Free, and needs no phone left on |
| Nest and Tuya direct from the Worker | Home Assistant | No extra box to run; the keys sit beside the others |
| A Personal-type Google project | A Testing app or Google's review | No 7-day sign-out and no review |
| ring.com in a hidden browser | Polling Ring, or the Android-style library alerts | The only route we found that still delivers in real time |
| Synology Photos on the NAS, copied to the Pi | Skylight's photos, or streaming from the NAS | Skylight's photo links expire within about a week; a local copy works with the NAS off or the internet down |
| Delete the waiting photo after reading it back from the NAS | Delete it once it's handed over | Handed over isn't the same as arrived |
| Claude fills in the form, a person saves it | Letting the AI write to the calendar | A wrong answer costs a tap, not a wrong event on everyone's phone |
| Tap to speak | A wake word that is always listening | No microphone open all day |
| Whisper at Cloudflare | Speech recognition in the browser | Chromium's built-in one doesn't work without Google's keys |
| Linux beside Windows on the PC | Mantel on Windows | The Pi's code runs as it is |
| A website on the Home Screen | An App Store app, TestFlight | No store account, no review, and every phone has the new version at once |
{.wide}

## Coming next, under the hood

Plans, not promises.

{{< tiles cards >}}
{{< tile title="Paddle and bricks" label="Planned" icon="fa-solid fa-gamepad" >}}The third touch game of our own design. Not started yet. No emulators, for any of them.{{< /tile >}}
{{< tile title="Removing by asking" label="Built, not on yet" icon="fa-solid fa-comment-dots" >}}Ask Mantel to remove a meal, or to change or remove an event. A person's tap still does it.{{< /tile >}}
{{< tile title="A tilt sensor" label="Planned" icon="fa-solid fa-rotate" >}}Turn the screen and Mantel turns with it, with no trip to Settings. [What it needs](#turning-the-screen-to-portrait).{{< /tile >}}
{{< tile title="A smaller Pi" label="Planned" icon="fa-solid fa-microchip" >}}Once Pi prices come down, a [4 GB Pi 5](/mantel/faq/#can-i-use-a-pi-5-with-less-memory) running from a [microSD card](/mantel/faq/#what-hardware-does-it-need).{{< /tile >}}
{{< /tiles >}}

## Recently shipped

- {{< status live >}} [Speak](/mantel/features/#speak): say a new event in the kitchen and check the form it fills in. Needs a screen with a microphone. Since 28 Dec.
- {{< status parts >}} [Mantel on a touchscreen PC](/mantel/setup/#touchscreen-pc), on Linux beside Windows. A trial on one PC since 28 Dec.
- {{< status live >}} [Ask Mantel](/mantel/features/#ask-mantel): questions about the calendar and meals since 23 Dec; filling in forms since 27 Dec.
- {{< status live >}} A [side menu](/mantel/features/#the-phone-app) grouped into Family and House when the phone app is open on a wide screen. Since 28 Dec.
- {{< status live >}} [House guide](/mantel/features/#house-guide): contacts, instructions, a to-do list and the guest Wi-Fi code, for a sitter.
- {{< status live >}} [Likes and dish photos](/mantel/features/#meals) on meals, and editing a meal's instructions in the kitchen.
- {{< status built >}} [Birthday countdowns](/mantel/features/#countdowns) that start by themselves. The first is on 1 January.
- {{< status built >}} [Setup without Skylight](/mantel/setup/#without-skylight), on Google Calendar, and a [switch for a Skylight outage](#when-things-fail-and-what-the-screen-shows).
- {{< status live >}} [Volume in every app, and full screen for video](/mantel/features/#apps-and-music). On our screen since 24 Dec.
- {{< status live >}} [Photos from anywhere](/mantel/features/#photos-and-the-slideshow): add them in the phone app, and the full-size original is filed on the NAS. On our screen since 23 Dec.
- {{< status live >}} A redesigned [phone app](/mantel/features/#the-phone-app) that goes on the Home Screen, with Photos as one of its five tabs. Since 23 Dec.
- {{< status live >}} Pandora keeps playing past the first song.
- {{< status live >}} [Chess](/mantel/play/#chess) in 3D, for two at the screen or against the computer, with saved games.
- {{< status live >}} [Portrait](/mantel/features/#portrait): turn the screen on its mount and pick Top left or Top right in Settings. Every screen has a portrait layout. On our screen since 18 Dec.
- {{< status live >}} [Family countdowns](/mantel/features/#countdowns): anyone adds one from their phone ("8 sleeps to Christmas"), a chip sits beside today's date on the screen, tapping it opens a ticking clock, and the big day gets a morning celebration. On our screen since 17 Dec.
- {{< status live >}} Dad jokes and quotes take turns with Today in history on the screensaver's corner card, from a hand-picked list of 890 jokes.
- {{< status live >}} [Lightkeeper](/mantel/play/#lightkeeper) and [Duck Dash](/mantel/play/#duck-dash), our first two touch games.
- {{< status live >}} [Today in history](/mantel/features/#today-in-history) now reads Wikipedia's On This Day feed, and real days now show on our screen.
- {{< status live >}} [Family polls](/mantel/play/#family-polls), voted on a phone or the screen, by name.
- {{< status live >}} [Daily word](/mantel/play/#daily-word), one five-letter puzzle a day for each person, with streaks.
- {{< status live >}} [Family trivia](/mantel/play/#family-trivia), answered on phones.
- {{< status live >}} The monitor stays asleep at night instead of flashing back on.
- {{< status live >}} Plex no longer stutters on its first play.
- {{< status live >}} The screen now sits on our kitchen counter, on its printed stand with the Pi case on the back.
- {{< status live >}} A CPU and temperature log that records every 30 seconds, so "why was it slow last night?" has an answer.
- {{< status live >}} Volume on the screen and the phone, and the level holds even when the monitor reconnects.
- {{< status live >}} Add a calendar by link from any phone.
- {{< status live >}} Security hardening on the Pi itself, following the checklist in [Build your own](/mantel/setup/).

## How it was built

Mantel was built with Claude in about five weeks. Claude wrote nearly all of the code, and nothing counted as working until it worked on the real screen. The full story, with the misses and the decisions behind them, is in [the blog post](/posts/mantel-digital-calendar/).

| Date | What happened |
| --- | --- |
| 31 Oct | First commit: the photo screensaver. |
| 11 Nov | First deploy. Mantel signs in to Skylight and adds its first event. |
| 14–17 Nov | First run on the Pi. Writes move to Skylight, which syncs them to Google. |
| 20–29 Nov | Meals, weather, holiday themes, photos from phones. |
| 1–8 Dec | Photos from USB, smart home, apps, texts to Mantel, the doorbell, the phone website, timers and music. All work moves to the public repo. |
| 9 Dec | Demo mode, used for every clip on these pages. |
| 23 Dec | The redesigned phone app and Ask Mantel. |
| 28 Dec | Mantel runs on a touchscreen PC, and Speak goes live. |

## Systems used

| System | What Mantel uses it for |
| --- | --- |
| Raspberry Pi 5, Raspberry Pi OS (Debian 13) booting from NVMe, labwc (Wayland), Chromium, Node.js | The screen: kiosk browser and the small local server. |
| A 2015 Lenovo all-in-one, Debian 13, labwc, Chromium | The same screen on a touchscreen PC, as a trial. |
| Claude API (Sonnet 5.6) | Ask Mantel's answers, and filling in forms for Ask Mantel and Speak (optional). |
| Cloudflare Workers AI (Whisper) | Turns speech into text for Speak (optional). |
| Google Docs | One document kept in step with the house guide (optional). |
| Cloudflare Workers | Calendar, meal, thermostat and light reads and writes, plus texts, polls, trivia, countdowns and the phone website. |
| Cloudflare Durable Objects | One home per secret, so a sign-in never leaves its box. |
| Cloudflare Access | Family sign-in and the Pi's service token. |
| Cloudflare Email Routing | Receives forwarded texts on the domain. |
| Cloudflare R2 | Photos added in the phone app, and an off-site copy of the small versions. |
| Skylight + skylight-mcp | Events and meals, in a home with Skylight; the library is the only way in. |
| Google Calendar | Gets events through Skylight's own sync. Optionally read beside Skylight, used in its place [during an outage](#when-things-fail-and-what-the-screen-shows), or used from the start in a home [without Skylight](/mantel/setup/#without-skylight). |
| Google Voice + Gmail | The number family text, and the forward to email. |
| Google Places | Address search when adding an event. |
| Google Nest Device Access | Thermostats. |
| Tuya / Smart Life | Lights and plugs. |
| Ring + ring-client-api | The doorbell popup: ring.com web push for rings, the library for sign-in and live view. |
| Synology NAS | Photo source and backup (optional). |
| Open-Meteo, National Weather Service | Weather and alerts. |
{.wide}

## Repos

- [github.com/dwooods/mantel](https://github.com/dwooods/mantel): the calendar page, the Pi server, the Worker and the deploy scripts (MIT).
- [github.com/dwooods/skylight-mcp](https://github.com/dwooods/skylight-mcp): the reverse-engineered Skylight client Mantel uses, published on npm as @davidwoods/skylight-mcp.

## Read from code, or inferred

- **Read from the code or its docs:** every route, port, host, limit and Durable Object named above; the shared Skylight
  client inside skylight-mcp; the PKCE-style sign-in; the Tuya HMAC signing; the Nest consent and refresh flow; the
  retry timings and the six-hour last-good-week rule.
- **From the project's build notes, not the code:** why each path was chosen, the 2026-10-31 library decision and the
  Personal-type project fix.
- **Inferred:** that the Access policy names match what is shown here (they are set in the Cloudflare dashboard, not in
  code), and the free or paid status of features in the "Unknown" row.
