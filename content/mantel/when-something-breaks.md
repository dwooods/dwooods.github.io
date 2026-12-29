---
title: "When something breaks"
description: "What still works on Mantel with no internet, what the screen shows for each failure, and what fixes it."
weight: 8
type: mantel
draft: false
date: 2026-12-28
toc: false
navParent: under-the-hood
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

What still works, what the screen shows, and what fixes it. The design behind it is on [Under the hood](/mantel/under-the-hood/), and each feature's own workings are in [How the features work](/mantel/how-the-features-work/).

The rule everywhere is fail closed: show a clear stale or signed-out state, never quietly switch to another sign-in, and never say "Nothing planned" when the truth is "couldn't read".

{{< directory id="failure-list" label="On this page" >}}
Start here|#no-internet|fa-solid fa-house-signal
- With no internet at all|#no-internet
- A long Skylight outage|#a-long-skylight-outage
- How Mantel checks itself|#how-mantel-checks-itself
Find a failure|#internet-and-cloudflare|fa-solid fa-magnifying-glass
- Internet and Cloudflare|#internet-and-cloudflare
- Skylight and the calendar|#skylight-and-the-calendar
- Smart home and doorbell|#smart-home-and-doorbell
- AI, photos and other services|#ai-photos-and-other-services
- Screen and hardware|#screen-and-hardware
{{< /directory >}}

## With no internet at all {#no-internet}

| Part | What it does offline |
|---|---|
| Calendar | Shows the last good week for up to 6 hours. Changes are refused, never queued to send later |
| Slideshow | Keeps playing from the Pi's own copy |
| House guide | Still readable, from the kitchen's own copy |
| Daily word, Lightkeeper, Duck Dash and Chess | Carry on as normal, scores and saved games included. They run entirely on the Pi |
| Countdowns | Keep the last list and keep counting on the screen's own clock |
| Corner card | Dad jokes keep their turn, from a hand-picked list of 890 on the Pi. Quotes stay on the last set that arrived. Today in history falls back to a hand-read snapshot that ships with Mantel |
| Weather | Hides after 3 hours |
| Polls | Stay on screen, but a vote is refused |
| Trivia | Stops, because the game lives in Cloudflare |
| Texts, House, the doorbell and the apps | Stop. The viewer says "No internet" |
{.wide .mantel-brief}

{{< back to="failure-list" >}}

## A long Skylight outage

![What the screen shows when reading the week works, loses only the meals, is signed out, is refused or can't connect](/images/mantel/mantel-failure-states.svg)

**When only part of a read fails:** if meals can't be read, the calendar stays current and Meals says so. If Skylight's events can't be read and no Google calendar is connected, the screen treats it like an outage: "Can't reach the calendar right now", with the last good week.

**Google beside Skylight:** a connected Google calendar is read on every refresh, so its events show when Skylight is signed out, with a line on the screen saying so.

**The switch for a long one:** {{< status unproven "using it in a real outage" >}} if you connect Google Calendar, the phone's Manage page has a **Run without Skylight** switch. A person turns it on; Mantel never does it by itself. While it's on, events are read from and added to Google Calendar, and meals come from Mantel's own copy, which it makes every hour (a week back and eight weeks ahead).

**Two costs:** repeating events have to be added in Google, and nothing you add is copied back to Skylight when you turn the switch off.

{{< back to="failure-list" >}}

## How Mantel checks itself

### The screen reports its own health

{{< status works >}} A check from the cloud can't see the house's own link, so the screen measures itself. Amber "Having trouble" means a call took over 5 seconds or some failed; red means half are failing or no report for 3 minutes.

{{< flow steps="home:The Pi times every call to the last byte|home:Reports every minute|cloud:Worker|person:Manage tiles on the phone: green, amber “Having trouble”, or red" >}}

![The phone's "Mantel" tile in its three states: green, amber "Having trouble" and red](/images/mantel/phone-manage-three-states.jpg "From demo mode. Amber and red were faked with made-up health reports.")

### Automatic Wi-Fi recovery

{{< status works >}} The Pi asks the router as well as the internet. A silent router means the Pi's own link is stuck, so it acts. A router that answers while the internet is dead means an outage, so it waits. The story is in [the blog post](/posts/mantel-digital-calendar/).

{{< flow steps="home:Test download every 15 minutes, and ping the router every minute in between|home:Router silent for about 3 minutes|home:Reload the Wi-Fi driver|home:Reboot only if that didn't help (at most once a day)" >}}

If you build one, don't leave a remote screen share open on the screen. Twice it left the Wi-Fi joined but carrying nothing. Even at Low quality it uploads about 43 Mbps while video plays. Use it to check the screen, then close it.

{{< back to="failure-list" >}}

## Internet and Cloudflare

| What breaks | You see | What fixes it |
|---|---|---|
| Home Wi-Fi drops | Last good week with its time; retries within seconds | A watchdog rejoins after 2 minutes offline |
| Wi-Fi joined but carrying nothing | Apps and the viewer say "No internet" | [Automatic recovery](#automatic-wi-fi-recovery) after about 3 minutes |
| Cloudflare or the Worker is down | "Can't reach the calendar", last good week kept | Retries on its own |
| Service token expired or policy wrong | "Access refused" at once | Make a new token in Zero Trust, put it on the Pi |
{.wide .mantel-brief}

{{< back to="failure-list" >}}

## Skylight and the calendar

| What breaks | You see | What fixes it |
|---|---|---|
| Only Skylight's events can't be read | Google's events stay current, and Skylight's last good ones stay beside them with their time (inferred, not yet seen) | Retries within a minute; kept up to six hours |
| Skylight sign-in lost (a refresh token spent) | "Signed out" at once | Sign in again on the Manage page |
| Skylight changes its private API | Meals say they could not be read, or the calendar says it can't be reached, depending on what changed | A skylight-mcp fix and release, then a Mantel version bump |
| A change may or may not have landed | "Check the calendar before trying again" | Look, then retry by hand |
| Skylight is down for days | The last good week for up to 6 hours, then no events | [Run without Skylight](#a-long-skylight-outage), if Google Calendar is connected (never used in a real outage) |
{.wide .mantel-brief}

{{< back to="failure-list" >}}

## Smart home and doorbell

| What breaks | You see | What fixes it |
|---|---|---|
| Nest refuses a token refresh | House shows signed out | Connect Nest again on the Manage page |
| 800 Tuya calls used today | Lights shown as busy | The cap resets at midnight UTC |
| Tuya free plan lapses | Lights signed out or unavailable (inferred from code; not yet seen) | Extend the trial on Tuya's site, [weeks before it ends](/mantel/how-the-features-work/#smart-life-lights-and-plugs) |
| ring.com changes its alert wording | Rings stop; Status may still say Working | Code change to the listener |
| Ring refuses the doorbell's token | The popup still shows, without a picture (inferred, not yet seen) | Sign the doorbell service in to Ring again |
{.wide .mantel-brief}

{{< back to="failure-list" >}}

## AI, photos and other services

| What breaks | You see | What fixes it |
|---|---|---|
| Claude is busy, slow, or out of credit | Ask Mantel or Speak says so; everything else works as usual | Try again, or fill in the form by hand |
| NAS off or unreachable | Slideshow keeps the Pi's copies; nothing is deleted. New full-size photos wait and go over when it's back | Next hourly run |
| Google changes the Voice email format | Texts stop, silently | Fix by hand: the Worker log gives a reason code for each dropped text, then the email reader needs a code change |
| Weather service down | Last reading, hidden after 3 hours | Reads again every 15 minutes |
| Wikipedia's On This Day feed is down | The last good lines for that date (kept 7 days), or a list checked before it shipped | Retries on its own |
| Address search over its daily cap | Find address is refused | Resets the next day |
{.wide .mantel-brief}

{{< back to="failure-list" >}}

## Screen and hardware

| What breaks | You see | What fixes it |
|---|---|---|
| The screen's browser page dies | White screen for about 2 minutes | A watchdog restarts the browser, then waits 10 minutes before trying again, doubling to an hour |
| Screen won't wake | Stays dark after a touch (seen once, with an overclock and a graphics driver update) | Stock clock speeds; update the OS deliberately |
| A micro-HDMI port loses the screen's details (EDID) | A stretched picture: the Pi falls back to 1024x768 | Use the other HDMI port, then check the screen size the Pi reports |
| Power cut or reboot | Every service starts on boot; in sleep hours the page starts dark | The photo job catches up on its missed run |
| Plex's web player flips itself between play and pause on the first play | Video stutters | Mantel ignores a burst of pauses nobody tapped; a real tap on Pause still works |
{.wide .mantel-brief}

{{< back to="failure-list" >}}
