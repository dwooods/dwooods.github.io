---
title: "FAQ"
description: "What it costs to run, what hardware works, what happens when things go wrong, and what it doesn't do."
weight: 3
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

The questions people ask first. Tap one to open it.

{{< head id="getting-one" eyebrow="Start here" title="Getting one" >}}

{{< q "Is this a product I can buy?" >}}No. It's open source (MIT) as a reference build for one family's wall, with no installer or support.{{< /q >}}

{{< q "Do I need to know how to code?" >}}No, but you need to be comfortable in a terminal. You clone the repo, set up a few cloud accounts and a domain, and follow the setup guide. Claude wrote most of the code; the [Build story](/mantel/story/) says how. Start at [Hardware and setup](/mantel/setup/).{{< /q >}}

{{< q "Does it need a Skylight account?" >}}Yes. Events and calendar sync are on Skylight's free plan. Meals are a Skylight Plus feature, which we pay for; without Plus, turn Meals off in Settings > Display.{{< /q >}}

{{< q "Is it allowed? Will Skylight break it?" >}}Skylight has no official API. The library is reverse-engineered and can stop working when Skylight changes things; using it may break Skylight's terms. The risk is yours. One Skylight integration, used two ways: [skylight-mcp](https://github.com/dwooods/skylight-mcp) runs as an MCP server for Duet, Claude's AI assistant, which [plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/), and as a library inside Mantel's code. It is not two separate integrations.{{< /q >}}

{{< q "What accounts and APIs do I need?" >}}Always: Skylight, and Cloudflare (a domain, Access for sign-in, Workers and Durable Objects, Email Routing and R2 for photo backups). Google Cloud with the Places API for address search. Only for the features you want: Google Voice and Gmail for texts to the wall, Google Device Access and the Smart Device Management API for Nest, a Tuya Cloud project for Smart Life lights, and a Synology NAS for photos. Weather needs no account. The full list, with the gotchas, is in [Accounts and setup it took](/mantel/setup/#accounts-and-setup-it-took).{{< /q >}}

{{< q "What does it cost to run?" >}}Mantel adds no subscription of its own (meals need Skylight Plus, which we already pay for). Running it costs close to $0 a month, because everything fits in free tiers. The one fixed cost is a domain name, about $10 a year, which texts to the wall need. The parts are a one-time cost.{{< /q >}}

{{< q "Will Google Cloud bill me?" >}}Places (address search) is the one part that can bill, so fence it in. Ours sits in its own Google Cloud project with a $1 budget alert (Google offers no hard cap), Autocomplete capped at 300 requests a day and every other Places method at 0, plus Mantel's own cap of 250 a day. The key only works for Places API (New).{{< /q >}}

{{< q "Will it work outside the US?" >}}Not without changes. Fahrenheit and mph, US English with a 12-hour clock, US holidays, the Tuya Americas server and Google Voice (US numbers) are built in. The setup guide lists what to change.{{< /q >}}

{{< head id="hardware" eyebrow="The build" title="Hardware" >}}

{{< q "What hardware does it need?" >}}A Raspberry Pi 5 and a 15.6 inch USB touchscreen on one 12 V supply. Everything plugs in; nothing to solder. Ours boots from an NVMe drive because I already had one; running from a microSD card is untested, and it's next on my list to try. See [Hardware and setup](/mantel/setup/).{{< /q >}}

{{< q "Can I use a Pi 5 with less memory?" >}}Maybe, but only the 8 GB model has run it. Measured on ours in November, the browser peaked at about 1 GB with the calendar, meals and slideshow, before apps, music and the doorbell existed. That points to 2 GB for those alone. For everything the wall does now I'd suggest 4 GB, untested. On a smaller board, turn off Apps in Settings > Display and leave the doorbell off, since each opens its own browser window.{{< /q >}}

{{< q "How do updates get onto the wall?" >}}Nothing updates itself. One command from your computer (`npm run deploy:pi`) builds, copies, restarts and checks the wall, and the page reloads itself within about a minute. The cloud side gets a manual `wrangler deploy` after the tests pass.{{< /q >}}

{{< q "Is the screen on all night?" >}}No. Set sleep hours in Settings > Display, under Sleep. The screen sleeps at night, and a touch wakes it for a while.{{< /q >}}

{{< q "Can it run without a NAS, smart home or streaming?" >}}Yes. Settings > Display turns Meals, Weather, Photos, House or Apps off, and the NAS is optional.{{< /q >}}

{{< head id="family-and-privacy" eyebrow="Your household" title="Family and privacy" >}}

{{< q "How does the rest of the family get in?" >}}Add their email to the Cloudflare Zero Trust list "Family" with one command (`npm run family -- add`); Mantel keeps no list of its own. They sign in on their phone with a PIN sent by email, then can save a passkey, so there are no passwords to manage. Who can text the wall is a separate list you choose from the phone.{{< /q >}}

{{< q "Who can change the calendar?" >}}Anyone at the wall (no PIN, by design) and anyone on the family's sign-in list on their phone. Every change shows a preview first.{{< /q >}}

{{< q "Where do my photos go?" >}}They stay home, on the Pi (and the NAS if you have one), with a backup copy in your own Cloudflare storage. Never through Skylight or Google.{{< /q >}}

{{< q "Where are passwords and keys kept?" >}}Not on the Pi. The wall holds one revocable Cloudflare service token. Skylight, Google, Nest and Smart Life sign-ins stay in the cloud, each in its own locked box (a Cloudflare Durable Object). Skylight is signed in once through Mantel's own setup page, so no token is ever pasted anywhere.{{< /q >}}

{{< head id="when-things-go-wrong" eyebrow="Reliability" title="When things go wrong" >}}

{{< q "Does it work offline?" >}}Photos and the last good calendar (up to six hours, marked with its time) keep showing. Changes need the internet.{{< /q >}}

{{< q "What if Skylight goes down?" >}}After a minute the wall shows a banner: "Can't reach the calendar right now. Showing the calendar as it was at 3:42 PM." It keeps the last good week for up to six hours. If only Skylight fails, the banner reads "Some events could not be read just now." On the phone's Manage page the Skylight tile turns red. Photos, weather, timers, the house and the apps keep working. Adding or changing events and meals waits until Skylight is back, because every change is written to Skylight and read back. If Skylight changes its API for good, the calendar and meals stop until skylight-mcp is updated.{{< /q >}}

{{< q "What happens when the Wi-Fi drops?" >}}If the Pi has a second saved Wi-Fi network, the system switches to it by priority; Mantel has no setting for this. The first real switch, on 9 Dec, took about 20 seconds, and it doesn't switch back to the main network by itself. A watchdog also tests the connection every 15 minutes, reloads the Wi-Fi driver if it's slow, and reboots only if that didn't help. {{< status unproven "the watchdog hasn't had to fire yet" >}}{{< /q >}}

{{< head id="what-it-wont-do" eyebrow="Limits" title="What it won't do" >}}

{{< q "What doesn't it do?" >}}On purpose: no chores or rewards, no shopping lists (we use another app), no camera, microphone or voice, no PIN on the wall, and no undo, because a confirm before delete is enough.{{< /q >}}

{{< q "Is there voice control?" >}}No. The Pi has no microphone.{{< /q >}}
