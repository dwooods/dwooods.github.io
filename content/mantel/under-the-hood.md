---
title: "Under the hood"
description: "How Mantel is built: the screen, the phone, the cloud Worker, the services behind them, and why."
weight: 6
subnavTitle: "The design"
type: mantel
draft: false
date: 2026-12-12
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
aliases: ["/mantel/story/"]
movedAnchors:
  how-it-all-fits-together: "#the-big-picture"
  how-each-feature-flows: "/mantel/how-the-features-work/"
  reading-the-week: "/mantel/how-the-features-work/#reading-the-week"
  signing-mantel-in-to-skylight: "/mantel/how-the-features-work/#signing-mantel-in-to-skylight"
  changing-the-calendar-preview-then-commit: "/mantel/how-the-features-work/#changing-the-calendar-preview-then-commit"
  ask-mantel-and-speak: "/mantel/how-the-features-work/#ask-mantel-and-speak"
  house-guide: "/mantel/how-the-features-work/#house-guide"
  calendar-subscriptions-by-link: "/mantel/how-the-features-work/#calendar-subscriptions-by-link"
  countdowns: "/mantel/how-the-features-work/#countdowns"
  games-trivia-and-polls: "/mantel/how-the-features-work/#games-trivia-and-polls"
  phone-notifications: "/mantel/how-the-features-work/#phone-notifications"
  texts-to-mantel: "/mantel/how-the-features-work/#texts-to-mantel"
  nest-thermostats: "/mantel/how-the-features-work/#nest-thermostats"
  smart-life-lights-and-plugs: "/mantel/how-the-features-work/#smart-life-lights-and-plugs"
  photos: "/mantel/how-the-features-work/#photos"
  getting-the-original-home: "/mantel/how-the-features-work/#getting-the-original-home"
  the-doorbell: "/mantel/how-the-features-work/#the-doorbell"
  turning-the-screen-to-portrait: "/mantel/how-the-features-work/#turning-the-screen-to-portrait"
  volume: "/mantel/how-the-features-work/#volume"
  sleep-and-wake: "/mantel/how-the-features-work/#sleep-and-wake"
  the-screen-reports-its-own-health: "/mantel/when-something-breaks/#the-screen-reports-its-own-health"
  automatic-wi-fi-recovery: "/mantel/when-something-breaks/#automatic-wi-fi-recovery"
  when-things-fail-and-what-the-screen-shows: "/mantel/when-something-breaks/"
---

How Mantel is put together: what lives at home, what runs in the cloud, where each secret is kept, and why each path was picked over the obvious alternative. The accounts behind all this are on [Build your own](/mantel/setup/#accounts).

Everything here comes from the public code at [github.com/dwooods/mantel](https://github.com/dwooods/mantel) and its docs, plus the project's own build notes. Where a step is inferred rather than read from code, it says so. Every host name, address and id is a placeholder or a public vendor host.

## The big picture

The main path is short: the kitchen screen and the phones talk to one Cloudflare Worker (a small program that runs on Cloudflare's servers), and the Worker talks to Skylight, or to Google Calendar in a home without Skylight. The Worker sits behind Cloudflare Access, which is Cloudflare's sign-in gate. It holds the Skylight, Google, Nest, Tuya and Claude keys, and is the only part that calls those services for Mantel.

The exceptions are the few things the Pi calls directly: weather, the doorbell, and the web apps on the Apps screen.

![The screen and phones reach one Cloudflare Worker through Access; the Worker alone calls Skylight, Google, Nest, Tuya and Places, while the Pi calls weather, the doorbell and apps directly](/images/mantel/mantel-big-picture.svg)

Two services joined after this drawing: Claude, for [Ask Mantel and Speak](/mantel/how-the-features-work/#ask-mantel-and-speak), and Cloudflare's own speech-to-text for Speak. The Worker calls both.

{{< tiles cards >}}
{{< tile title="How the features work" href="/mantel/how-the-features-work/" icon="fa-solid fa-diagram-project" cta="Pick a feature" >}}What happens when you tap, ask, text or ring the bell, one feature at a time.{{< /tile >}}
{{< tile title="When something breaks" href="/mantel/when-something-breaks/" icon="fa-solid fa-triangle-exclamation" cta="See what fails and how" >}}What still works with no internet, and what the screen shows for each failure.{{< /tile >}}
{{< /tiles >}}

### Inside the Pi

Each job is its own small service, so one crashing does not take the screen with it. Everything listens on 127.0.0.1, which only the Pi itself can reach, except the photo upload page, which is the only port open to the home network.

![Services on the Pi: calendar page, Mantel server, screen service, viewer, upload listener, photo job, doorbell service and watchdogs](/images/mantel/mantel-inside-the-pi.svg)

### The same thing on a PC {#on-a-pc}

{{< status parts "one PC, on 28 Dec" >}} We also tried Mantel on a 2015 Lenovo all-in-one touchscreen, on Debian 13 Linux installed
beside Windows. The Pi's system is Debian 13 with the labwc desktop too, so the code, the services and the deploy
command are the same. Where these pages say "the Pi", the PC does the same job, apart from these:

| | Raspberry Pi | PC |
|---|---|---|
| Video apps | The system's own Chromium plays protected video | Debian's Chromium, with the Widevine part borrowed from Google Chrome |
| Turning the screen off | The monitor goes to standby over HDMI | The built-in backlight goes off |
| Microphone | None, so no Speak | Built in |
| Wi-Fi watchdog and CPU log | Yes | Not needed; both are for the Pi's own parts |
{.wide}

**Why not Google Chrome itself:** since version 137, Chrome ignores the switch that loads an extension from a folder. Mantel's
page guard and full-screen bar are extensions like that. Debian's Chromium still loads them.

**Why not Windows:** the Pi's services would have needed Windows versions. With Linux, almost nothing had to be written. The PC is
paused until a new drive arrives, and the Pi runs the kitchen. The doorbell and USB sticks aren't checked on the PC yet. [How to set one up](/mantel/setup/#touchscreen-pc).

{{< back >}}

## One Skylight integration, used two ways

Mantel does not have its own Skylight code. There is one integration, [skylight-mcp](https://github.com/dwooods/skylight-mcp), and it is published two ways from the same package:

- **As an MCP server**, a standard way to hand an AI assistant a set of tools. This is how Duet, Claude's AI assistant, plans our dinners ([How an AI assistant plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/)).
- **As a library**, for code. Mantel's Worker imports it, pinned to one exact version, and calls typed functions such as `calendar.events` and `meals.sittings`.

Both sit on the same Skylight client inside the package, so a fix or a newly found Skylight quirk lands once and every user of the package gets it.

![One skylight-mcp package: Duet, Claude on the Mac and the Mantel Worker each sign in on their own and share one Skylight client, which reaches Skylight's free and Plus features](/images/mantel/mantel-skylight-one-integration.svg)

**Why one integration and not two.** Skylight has no official API, so the client is reverse-engineered (worked out with no documentation to go on), and it breaks when Skylight changes something. Two clients would mean finding and fixing every break twice. So on 2026-10-31 the decision was that Mantel imports skylight-mcp as a library instead of talking to Skylight itself, and never works around it. A missing field or a new kind of write goes into a skylight-mcp release first, and Mantel moves its pinned version.

**Why the two faces differ.** With an MCP server, the AI model decides when to call each tool. That fits planning a week of dinners in a chat. A screen that redraws every five minutes and a phone form that must show an exact preview need plain function calls with fixed inputs and outputs. The library also returns plain objects with no emails, account ids or feed addresses in them, so Mantel never holds those.

**Each user signs in on its own.** Duet, the Mac and Mantel each hold their own Skylight sign-in. A refresh token is the long-lived key an app trades for a fresh sign-in, and Skylight's work once: if two programs shared one, the first to refresh would sign the other out.

**Free and paid.** We pay for Skylight Plus, so meals are on. This is what Skylight charges for, from its support articles as read on 2026-10-31. Skylight's own list of Plus features says it is incomplete, so the last row stays unknown until checked.

| Skylight feature | Free or Plus | Used by Mantel? |
|---|---|---|
| Events: add, edit, delete | Free | Yes, read and write |
| Calendar sync (Google, iCloud, calendar feeds from a link) | Free | Yes: reads them, and adds and removes feeds from the phone |
| Chores, lists | Free | Chores read for today only; lists no |
| Meals and recipes | Plus | Yes, read and write |
| Sidekick | Plus | No, we use it in the Skylight app |
| Photo screensaver | Plus | No, Mantel has its own slideshow |
| Messages, people and labels, rewards | Unknown | People and labels yes; messages and rewards no |

{{< back >}}

## Where each secret lives

Most secrets sit in a Durable Object: a small part of the Worker with its own private storage, one for each job.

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

{{< back >}}

## Why this path, in one table

These are the choices that shape the whole system. The ones behind a single feature are in [its write-up](/mantel/how-the-features-work/).

| Choice | Instead of | Why |
|---|---|---|
| One skylight-mcp package, used as an MCP server and as a library | Mantel's own Skylight client | One reverse-engineered client to keep working, not two |
| Calendar, thermostat and light sign-ins in a Cloudflare Worker's Durable Objects | Keys on the Pi | A stolen Pi holds no calendar, thermostat or light keys; one place refreshes each token |
| Cloudflare Access in front of everything | Mantel's own logins | Family email sign-in and a revocable service token, with no passwords to store |
| `workers.dev` first, then our own address for the phones | Only the `workers.dev` address | Easier to type and remember on a phone; same Access application, so nothing else moved |
| Preview, then commit, with a read-back | Write and hope | Writes reach other people's phones; never a duplicate, never a blind retry |
| Nest and Tuya direct from the Worker | Home Assistant | No extra box to run; the keys sit beside the others |
| Claude fills in the form, a person saves it | Letting the AI write to the calendar | A wrong answer costs a tap, not a wrong event on everyone's phone |
| A website on the Home Screen | An App Store app, TestFlight | No store account, no review, and every phone has the new version at once |
{.wide}

{{< back >}}

## Shipping a change

![Shipping a change: local tests, a pre-push guard, a pull request with CI, then a Worker deploy and a Pi deploy with a smoke check](/images/mantel/mantel-shipping-a-change.svg)

The repo is public, so every push is published the moment it lands. A pre-push hook refuses a push that trips
gitleaks or contains any term from a private list of household details, checked commit by commit. Tests never touch
the real Skylight: they run the Worker in Cloudflare's own runtime against a fake. The screen reloads itself when the
Pi's files change, but waits while someone is using it.

{{< back >}}

## Coming next, under the hood

Plans, not promises.

{{< tiles cards >}}
{{< tile title="Paddle and bricks" label="Planned" icon="fa-solid fa-gamepad" >}}The third touch game of our own design. Not started yet. No emulators, for any of them.{{< /tile >}}
{{< tile title="A tilt sensor" label="Planned" icon="fa-solid fa-rotate" >}}Turn the screen and Mantel turns with it, with no trip to Settings. [What it needs](/mantel/how-the-features-work/#turning-the-screen-to-portrait).{{< /tile >}}
{{< tile title="A smaller Pi" label="Planned" icon="fa-solid fa-microchip" >}}Once Pi prices come down, a [4 GB Pi 5](/mantel/faq/#can-i-use-a-pi-5-with-less-memory) running from a [microSD card](/mantel/faq/#what-hardware-does-it-need).{{< /tile >}}
{{< /tiles >}}

## Recently shipped

The newest eight.

- {{< status live >}} [Speak](/mantel/features/#speak): say a new event in the kitchen and check the form it fills in. Needs a screen with a microphone. Since 28 Dec.
- {{< status parts >}} [Mantel on a touchscreen PC](/mantel/setup/#touchscreen-pc), on Linux beside Windows. Tried on one PC on 28 Dec; paused until a new drive arrives.
- {{< status live >}} [Ask Mantel](/mantel/features/#ask-mantel): questions about the calendar and meals since 23 Dec; filling in forms since 27 Dec.
- {{< status live >}} A [side menu](/mantel/features/#the-phone-app) grouped into Family and House when the phone app is open on a wide screen. Since 28 Dec.
- {{< status live >}} [House guide](/mantel/features/#house-guide): contacts, instructions, a to-do list and the guest Wi-Fi code, for a sitter.
- {{< status live >}} [Likes and dish photos](/mantel/features/#meals) on meals, and editing a meal's instructions in the kitchen.
- {{< status built >}} [Birthday countdowns](/mantel/features/#countdowns) that start by themselves. The first is on 1 January.
- {{< status built >}} [Setup without Skylight](/mantel/setup/#without-skylight), on Google Calendar, and a [switch for a Skylight outage](/mantel/when-something-breaks/#a-long-skylight-outage).

{{< back >}}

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
| 28 Dec | First run on a touchscreen PC, and Speak goes live. |

{{< back >}}

## Systems used

| System | What Mantel uses it for |
| --- | --- |
| Raspberry Pi 5, Raspberry Pi OS (Debian 13) booting from NVMe, labwc (Wayland), Chromium, Node.js | The screen: kiosk browser and the small local server. |
| A 2015 Lenovo all-in-one, Debian 13, labwc, Chromium | The same screen on a touchscreen PC. Tried, and paused for now. |
| Claude API | Ask Mantel's answers, and filling in forms for Ask Mantel and Speak (optional). |
| Cloudflare Workers AI (Whisper) | Turns speech into text for Speak (optional). |
| Google Docs | One document kept in step with the house guide (optional). |
| Cloudflare Workers | Calendar, meal, thermostat and light reads and writes, plus texts, polls, trivia, countdowns and the phone website. |
| Cloudflare Durable Objects | One home per secret, so a sign-in never leaves its box. |
| Cloudflare Access | Family sign-in and the Pi's service token. |
| Cloudflare Email Routing | Receives forwarded texts on the domain. |
| Cloudflare R2 | Photos added in the phone app, and an off-site copy of the small versions. |
| Skylight + skylight-mcp | Events and meals, in a home with Skylight; the library is the only way in. |
| Google Calendar | Gets events through Skylight's own sync. Optionally read beside Skylight, used in its place [during an outage](/mantel/when-something-breaks/#a-long-skylight-outage), or used from the start in a home [without Skylight](/mantel/setup/#without-skylight). |
| Google Voice + Gmail | The number family text, and the forward to email. |
| Google Places | Address search when adding an event. |
| Google Nest Device Access | Thermostats. |
| Tuya / Smart Life | Lights and plugs. |
| Ring + ring-client-api | The doorbell popup: ring.com web push for rings, the library for sign-in and live view. |
| Synology NAS | Photo source and backup (optional). |
| Open-Meteo, National Weather Service | Weather and alerts. |
{.wide}

{{< back >}}

## Repos

- [github.com/dwooods/mantel](https://github.com/dwooods/mantel): the calendar page, the Pi server, the Worker and the deploy scripts (MIT).
- [github.com/dwooods/skylight-mcp](https://github.com/dwooods/skylight-mcp): the reverse-engineered Skylight client Mantel uses, published on npm as @davidwoods/skylight-mcp.

## Read from code, or inferred

- **Read from the code or its docs:** every route, port, host, limit and Durable Object named on these three pages; the shared Skylight
  client inside skylight-mcp; the PKCE-style sign-in; the Tuya HMAC signing; the Nest consent and refresh flow; the
  retry timings and the six-hour last-good-week rule.
- **From the project's build notes, not the code:** why each path was chosen, the 2026-10-31 library decision and the
  Personal-type project fix.
- **Inferred:** that the Access policy names match what is shown here (they are set in the Cloudflare dashboard, not in
  code), and the free or paid status of features in the "Unknown" row.
