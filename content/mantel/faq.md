---
title: "FAQ"
description: "What it costs to run, what hardware works, what happens when things go wrong, and what it doesn't do."
weight: 4
type: mantel
draft: false
date: 2026-12-12
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

Mantel is something you build, not something you buy. Plan on about a day for the core, some work in a terminal, a Cloudflare account, and Skylight or Google Calendar. [Build your own](/mantel/setup/)

Tap a question to open it.

{{< head id="getting-one" eyebrow="Start here" title="Getting one" >}}

{{< q "Is this a product I can buy?" >}}No. It's open source (MIT) as a reference build for one family's kitchen, with no installer or support.{{< /q >}}

{{< q "Do I need to know how to code?" >}}You don't need to be a developer, but you do need to be comfortable using a terminal, editing configuration files, setting up cloud accounts (and a domain, if you want texts to Mantel) and deploying software to a Raspberry Pi or a Linux PC. The setup guide walks through it; expect to troubleshoot when something doesn't work. Claude wrote most of the code; [the blog post](/posts/mantel-digital-calendar/) says how. Start at [Build your own](/mantel/setup/).{{< /q >}}

{{< q "How long does it take to build one?" >}}About a day for the core (calendar, meals and the phone site), if you're comfortable with a Raspberry Pi and follow the setup guide. Turning on everything else takes about two days. Those are estimates, not a timed build. Creating Mantel in the first place took about five weeks.{{< /q >}}

{{< q "Does it need a Skylight account?" >}}No, but it's the only way we've run it. Setup asks whether you have Skylight. Without it, events live in Google Calendar and meals are kept in Mantel only. You add repeating events in Google, and there are no chores or subscribed calendars. That path is tested against a stand-in for Google; [no real home has run it yet](/mantel/setup/#without-skylight).

With Skylight, events and calendar sync are on its free plan, and meals are a Skylight Plus feature. Mantel is built and tested with Plus, which we pay for. Meals can be switched off on the screen, in Settings > Display; a free Skylight account has not been tried.{{< /q >}}

{{< q "Is it allowed? Will Skylight break it?" >}}Skylight has no official API. The library is reverse-engineered and can stop working when Skylight changes things; using it may break Skylight's terms. The risk is yours. The same client also powers Duet, Claude's AI assistant: see [one Skylight integration, used two ways](/mantel/under-the-hood/#one-skylight-integration-used-two-ways).{{< /q >}}

{{< q "What accounts and APIs do I need?" >}}Always: Cloudflare (Access for sign-in, Workers and Durable Objects, small locked cloud stores for sign-ins), and either Skylight or a Google Cloud service account for Google Calendar. Only for the features you want: an Anthropic API key for Ask Mantel and Speak; a domain on Cloudflare with Email Routing, plus Google Voice and Gmail, for texts to Mantel; Google Cloud with the Places API for address search; Cloudflare R2 to add photos from the phone app and keep an off-site copy; Google Device Access and the Smart Device Management API for Nest, a Tuya Cloud project for Smart Life lights, and a Synology NAS for photos. Weather needs no account. The full list, with the gotchas, is in [Accounts and setup it took](/mantel/setup/#accounts).{{< /q >}}

{{< q "What does it cost to run?" >}}Mantel itself has no subscription, and running it costs close to $0 a month on free tiers. What you may pay for:

- **To build it:** the parts, once.
- **For meals with Skylight:** Skylight Plus. We pay for it, and a free account hasn't been tried.
- **For Ask Mantel and Speak:** the Claude API, by use. Our test questions cost under a cent each, and Mantel stops at $40 a month. Without a key, both stay off.
- **For texts:** your own domain, about $10 a year.
- **For Nest:** a one-time $5 Google fee.
- **For photos from the phone app and their off-site copy:** free up to 10 GB; Mantel stops adding at 8.5 GB.
{{< /q >}}

{{< q "How much upkeep is there?" >}}Not much. Beyond Nest's one-time fee, we haven't had to pay for a plan yet. Address search is capped so it stays inside Google's free allowance. Tuya's IoT Core plan is free, but it's a trial: you extend it by hand every six months on Tuya's site, and Tuya reviews each request before it applies (ours took up to 4 days), so apply weeks before the end date. Mantel shows a yellow warning a week ahead, and can notify your phone two weeks ahead. The lights keep working until the end date. The rest is yours: keeping the Skylight sign-in working, updating the Pi's operating system, and deploying Mantel updates when you want them.{{< /q >}}

{{< q "What if you stop working on it?" >}}The code is MIT-licensed, so anyone can fork it and carry on. [skylight-mcp](https://github.com/dwooods/skylight-mcp) is open source too, and it's kept up by whoever contributes to it. Neither comes with a promise of updates.{{< /q >}}

{{< q "Will Google Cloud bill me?" >}}Places (address search) is the one part that can bill, so fence it in. Ours sits in its own Google Cloud project with a $1 budget alert (Google offers no hard cap), Autocomplete capped at 300 requests a day and every other Places method at 0, plus Mantel's own cap of 250 a day. The key only works for Places API (New).{{< /q >}}

{{< q "Will it work outside the US?" >}}Not without changes. Fahrenheit and mph, US English with a 12-hour clock, US holidays, the Tuya Americas server and Google Voice (US numbers) are built in. The setup guide lists what to change.{{< /q >}}

{{< head id="hardware" eyebrow="The build" title="Hardware" >}}

{{< q "What hardware does it need?" >}}Either a Raspberry Pi 5 with a touchscreen, cables and power, or [a touchscreen PC](/mantel/setup/#touchscreen-pc) running Linux. Our Pi's screen is a 15.6 inch USB touchscreen sharing one 12 V supply with the Pi through a converter; with two wall plugs instead, you can skip the converter. Everything plugs in; nothing to solder. The printed stand and case are optional. Ours boots from an NVMe drive because I already had one; running from a microSD card is untested, and it's something I plan to try. See [Build your own](/mantel/setup/).{{< /q >}}

{{< q "Can I run it on a PC?" >}}Yes, on Linux. Ours is a 2015 Lenovo all-in-one touchscreen with Debian 13 on a new SSD. It's our second Mantel, for testing; the Raspberry Pi is still the one in the kitchen. Debian can also sit beside Windows on the same disk. A few things are unchecked, such as a power cut and a full night of sleep hours. Mantel doesn't run in Windows itself. [What works and what isn't checked](/mantel/setup/#touchscreen-pc).{{< /q >}}

{{< q "Will it work on a different screen?" >}}Any 16:9 screen should get the same layout, scaled, because text size follows the screen height. In a desktop browser, 1366x768, 4K and 1920x1200 all fit with nothing cut off; on real hardware, only our 15.6 inch 1080p screen and the Lenovo's built-in one have been used. Four catches: the window for apps and recipe links is a fixed 1920x960 and needs editing for other sizes; photos are stored at 1920 pixels, so they look soft on 4K; 4K on a Pi 5 is untested; and other shapes, like 4:3 or ultrawide, are untested. On a small screen, the buttons get small too.{{< /q >}}

{{< q "Can I use a Pi 5 with less memory?" >}}Maybe, but only the 8 GB model has run it. For everything the screen does now I'd suggest 4 GB, untested. The calendar, meals and slideshow alone peaked at about 1 GB on ours in November, so 2 GB may do for just those. On a smaller board, turn off Apps in Settings > Display and leave the doorbell off, since each opens its own browser window.{{< /q >}}

{{< q "How do updates get onto Mantel?" >}}Nothing updates itself. One command from your computer (`npm run deploy:pi`) builds, copies, restarts and checks the screen, and the page reloads itself within about a minute. The cloud side gets a manual `wrangler deploy` after the tests pass.{{< /q >}}

{{< q "Is the screen on all night?" >}}No. Set sleep hours in Settings > Display, under Sleep. The screen sleeps at night, and a touch wakes it for a while.{{< /q >}}

{{< q "Can it run without a NAS, smart home or streaming?" >}}Yes. The calendar works on its own; we checked it with nothing optional set up. Settings > Display turns Meals, Weather, Photos, House or Apps off (with all four of the last off, the screen is just Calendar, Meals, Settings and Sleep), and the NAS, Ring doorbell, Nest, Smart Life and music are all optional. Without a NAS, photos live on the Pi as 1920-pixel copies, with an optional off-site copy in your own Cloudflare storage.{{< /q >}}

{{< head id="family-and-privacy" eyebrow="Your household" title="Family and privacy" >}}

{{< q "How does the rest of the family get in?" >}}Add their email to the Cloudflare Zero Trust list "Family" with one command (`npm run family -- add`); Mantel keeps no list of its own. They sign in on their phone with a PIN sent by email, then can save a passkey, so there are no passwords to manage. Who can text Mantel is a separate list you choose from the phone.{{< /q >}}

{{< q "Is there an iPhone app?" >}}Not in the App Store. Open the family's Mantel address in Safari, sign in, then Share and Add to Home Screen. It gets an icon and opens full screen. On Android, use Chrome's menu and Add to Home screen.{{< /q >}}

{{< q "Who can change the calendar?" >}}Anyone at the screen (no PIN, by design) and anyone on the family's sign-in list on their phone. Every change shows a preview first.{{< /q >}}

{{< q "What can a teenager do from their phone?" >}}The same as an adult. Mantel has no separate accounts for teenagers, so anyone signed in can vote, write notes, play trivia, add photos, change events and meals, and use the lights and the heat. Ask Mantel is the exception: you pick who has it, and we started with the adults.{{< /q >}}

{{< q "Where do my photos go?" >}}They stay on things you own: the Pi, your NAS if you have one, and a private bucket in your own Cloudflare account if you set one up. A photo added in the phone app goes through that bucket. The small copy stays there with its location removed. The full-size photo keeps its date and location, because it's your original, and it's deleted from the bucket once your NAS has it. Photos you add through Synology Photos never go to Cloudflare.{{< /q >}}

{{< q "What does the AI see?" >}}Only what a question needs. Ask Mantel sends Claude your question, first names, and the events, meals, countdowns or birthdays it looks up. It never sends photos, the house guide, saved notes, polls or sign-ins. Speak sends up to 15 seconds of sound and first names to Cloudflare, and the words, names and date to Claude. Mantel keeps none of it. Both are off until you add a key. [The full list](/mantel/how-the-features-work/#ask-mantel-and-speak).{{< /q >}}

{{< q "Can the AI change our calendar?" >}}Not by itself. It fills in a form, or shows the one to delete, and a person's tap does the rest. It can also be wrong, so read the form before you tap.{{< /q >}}

{{< q "Do I lose quality?" >}}Not from a phone, if you have a Synology NAS set up for it. The screen shows a 1920-pixel copy, and the original goes to the NAS. Three cases keep only the small copy: photos from a USB stick (the originals stay on the stick), PNG images such as screenshots, and photos over 30 MB.{{< /q >}}

{{< q "Can I bring my Skylight photos?" >}}Yes. The `skylight-mcp photos export` command (version 1.34.0 and later) downloads every photo and video in your Skylight feed into a folder; point it at your NAS album and Mantel shows them like any other photos. A few things we learned building it:

- **Copies, not originals.** Skylight keeps display copies (about 1200x1600). They look fine on a 1080p screen, but keep your phone's originals as the archive.
- **It reads the web app's feed.** The frame's own feed refuses a normal user sign-in, so the export reads the one Skylight's web app uses.
- **The links aren't kept.** Each photo link is a signed link to one file that expires in about a week, so the export saves the files and never stores or shares the links. Mantel never shows Skylight's photos live.
- **A command, not an AI tool, on purpose.** Bulk downloads should be deliberate, and the sign-in only ever goes to Skylight's API.
- **Re-runs work as a sync.** Run it again and it fetches only what's new.

Videos come along, but Mantel doesn't show them. Steps in the [setup guide](https://github.com/dwooods/mantel/blob/main/docs/setup.md#bring-your-existing-skylight-photos-optional).{{< /q >}}

{{< q "Where are passwords and keys kept?" >}}Skylight, Google, Nest and Smart Life sign-ins stay in the cloud, each in its own locked box (a Cloudflare Durable Object), not on the Pi. The Pi reaches them with a Cloudflare service token you can revoke. Skylight is signed in once through Mantel's own setup page, so no token is ever pasted anywhere.{{< /q >}}

{{< head id="when-things-go-wrong" eyebrow="Reliability" title="When things go wrong" >}}

{{< q "Does it work offline?" >}}Photos and the last good calendar (up to six hours, marked with its time) keep showing. Changes need the internet.{{< /q >}}

{{< q "What if Skylight goes down?" >}}After a minute the screen shows a banner: "Can't reach the calendar right now. Showing the calendar as it was at 3:42 PM." It keeps the last good week for up to six hours. The banner is the same if your internet is down, so check the phone's Manage page: if Skylight is the problem, its tile there turns red. Two cases look different:

- **Only meals can't be read:** the calendar stays current, and Meals says "Meals could not be read just now."
- **Mantel is signed out of Skylight:** the banner says so right away. Sign in again from the Manage page.

Photos, weather, timers, the house and the apps keep working through a Skylight outage. Adding or changing events and meals waits until Skylight is back, because every change is written to Skylight and read back.

For a long outage, Manage has a **Run without Skylight** switch, if you connected Google Calendar. Events then go to Google, and meals come from Mantel's hourly copy. We've never needed it for real, and nothing is copied back to Skylight afterwards. If Skylight changes its API for good and you leave that switch off, the calendar and meals stop until skylight-mcp is updated.{{< /q >}}

{{< q "What happens when the Wi-Fi drops?" >}}If the Pi has a second saved Wi-Fi network, the system switches to it by priority; Mantel has no setting for this. The first real switch, on 9 Dec, took about 20 seconds, and it doesn't switch back to the main network by itself. A watchdog also tests the connection every 15 minutes, reloads the Wi-Fi driver if it's slow, and reboots only if that didn't help.{{< /q >}}

{{< head id="what-it-wont-do" eyebrow="Limits" title="What it won't do" >}}

{{< q "What doesn't it do?" >}}On purpose: no chores or rewards, no shopping lists (we use another app), no camera, no always-on microphone, no PIN on the screen, and no undo, because a confirm before delete is enough.{{< /q >}}

{{< q "Is there voice control?" >}}One thing only: on a screen with a microphone, tap [Speak](/mantel/features/#speak) on Add event and say the event. It listens after a tap, for 15 seconds at most, and there is no wake word. Our Raspberry Pi has no microphone, so the button doesn't show there. We use it on [a touchscreen PC](/mantel/setup/#touchscreen-pc), which has one.{{< /q >}}
