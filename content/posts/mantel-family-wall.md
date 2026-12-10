---
title: "We Already Pay for Skylight. I Had Claude Build Our Own Kitchen Screen Anyway"
date: 2026-12-10
draft: true
tags: ["ai", "claude", "raspberry-pi", "skylight", "cloudflare-workers", "family", "home-automation", "mantel"]
description: "How Claude and I built Mantel, a family wall display on a Raspberry Pi, in about five weeks: the calls I made, the ones Claude got wrong, and why being the customer mattered more than the code."
summary: "Claude wrote nearly all the code for our new kitchen screen. The parts that made it work for my family were the calls only someone standing in that kitchen could make."
---

<!-- DRAFT. Lines marked NEED are waiting on David's answers. Nothing here is approved yet. -->

{{< clip src="1-week-with-dinner" caption="Mantel's week view with dinner on each day. Recorded in demo mode with a made-up family, not ours." >}}

**NEED (hook):** one or two sentences, in your words, on what was wrong with the Skylight on our wall, or the moment that made you start on 31 October.

Five weeks later, a Raspberry Pi touchscreen on our kitchen wall shows the family's week with dinner on every day. When nobody touches it, our photos take over, and it also runs kitchen timers, plays music while we cook, controls the thermostat and pops up when someone rings the doorbell. Claude wrote nearly all of the code. I made the calls, and the calls turned out to be the part that mattered.

I call it Mantel. The product pages show [what it does](/mantel/). This post is the story of building it.

## Why I built this

**NEED:** why the Skylight screen wasn't enough. What did you want it to do that it couldn't?

This is my second project around Skylight. The first was [an AI assistant that plans our dinners](/posts/ai-assistant-plans-our-dinners/), and it left me with skylight-mcp, a reverse-engineered client for Skylight's private API, because Skylight doesn't offer an official one. That made Mantel possible without starting over. The same package runs two ways: as an MCP server for Duet, Claude's AI assistant, which plans the dinners, and as a library inside Mantel. When Skylight changes something and the client breaks, I fix it once.

So Mantel isn't a replacement for Skylight. Events and meals still live there. We still pay for Skylight Plus, which is what meals need, and Mantel adds no new subscription. It's a different screen on the same data, built the way our kitchen uses it.

The first plan was the opposite. On 10 November the plan was to write events to Google Calendar. Five days later, after the first run on the Pi, I reversed it: Mantel writes to Skylight, and Skylight's own sync carries events to Google. **NEED:** why you changed it, in a sentence.

## How it fits together

![The wall and phones reach one Cloudflare Worker through Access; the Worker alone calls Skylight, Google, Nest, Tuya and Places, while the Pi calls weather, the doorbell and apps directly](/images/mantel/mantel-big-picture.svg)

There are three parts. The wall is a Raspberry Pi 5 driving a 15.6 inch touchscreen, running the page in a full-screen browser. The phones use a small website, so nobody installs an app. Both talk to one Cloudflare Worker, a small program on Cloudflare's network that holds every sign-in (Skylight, Google, the thermostats, the smart plugs). The Pi never holds any of those, so if someone walked off with it, the worst they could do is what the wall itself can do.

The [Under the hood](/mantel/under-the-hood/) page has a diagram for every flow, if you want the details.

### Tools & AI assist

Claude wrote the wall, the Pi's services, the Worker, the tests and the deploy scripts. By 8 December that came to 458 commits and 257 merged pull requests. It also kept a dated build log and, by the end, 250 numbered lessons, which is where most of the dates in this post come from.

I didn't read every line. What I did was test. Every feature got tests as it went in, and there are now 2,708 of them, plus 29 scripts that load the real page in Chrome, take screenshots and check that nothing runs off the screen. Then the real check: does it work on the wall?

For the first couple of weeks on the Pi I couldn't answer that properly. The touchscreen hadn't arrived, so I tested over Raspberry Pi Connect, which shows the Pi's screen in a browser on my Mac. It got me surprisingly far, and it also lied to me in ways I'll come back to. I knew Mantel worked once the touchscreen was plugged in and I could stand in front of it.

Claude was wrong plenty, and confidently. A few that stuck with me:

- It gave two confident causes for the slideshow's memory growth. Both were wrong when measured.
- It said the Pi "peaks at 5 A". That was the power supply's rating.
- It told me to set a spending cap that Google doesn't offer for that API.
- The swipe passed every simulated test and failed on the real touchscreen.
- It graded its own design 20 out of 20. A later review found the text too small to read across the room.

Mantel started in a private repo. In the first week of December it had burned through 1,803 of its 2,000 free GitHub Actions minutes, and Actions are free on public repos, so on 8 December all work moved to the [public one](https://github.com/dwooods/mantel). Now every push is public the moment it lands, so a guard checks each change for household details first.

## What went wrong

### The doorbell, and the shortcut I turned down

I wanted a popup on the wall when someone rings the doorbell. Ring's alerts never arrived through the library Mantel uses for Ring, even after its push receiver was fixed. Claude's proposal was to poll: ask Ring every few seconds whether anyone had rung.

I said no. **NEED:** why, in your words. (My guess, which you can replace: polling a service with no official API, all day, from our home, is the kind of traffic that gets an account noticed, and a doorbell alert that's ten seconds late is worse than useless.)

So I went looking myself. Searching ring.com, I found its Notification Preferences, and inside them, Web Push Notifications: alerts sent to a web browser, switched on per device. Mantel already runs in Chromium. So the Pi keeps a hidden ring.com window signed in with alerts on, Chromium hands each alert to the desktop's notification service like any other website would, and Mantel listens there:

```ts
/** ring.com's own alerts start their text with its address (Chromium puts the site first). */
const RING_SITE = /^account\.ring\.com\n/;

export function ringFrom(n: Notify): string | null {
  // Only Chromium, only a doorbell press ("Ding Alert"), only from ring.com.
  // Motion alerts, other sites and other apps are ignored.
  if (n.app !== "Chromium" || n.summary !== "Ding Alert" || !RING_SITE.test(n.body)) return null;
  // The text is untrusted: take only the doorbell's name, and cut it short.
  const m = /\bat your ([^\n]+?)\s*$/.exec(n.body);
  return m ? Array.from(m[1]!).slice(0, 60).join("") : "Doorbell";
}
```

From [`src/ring-alerts.ts`](https://github.com/dwooods/mantel/blob/36d413a/src/ring-alerts.ts#L74-L85) (one comment shortened, two added).

No polling, and no traffic Ring didn't already send to every browser that asks for alerts. The catch is that it depends on the wording of Ring's alert. If Ring changes "Ding Alert", the popup stops, and the wall's status line says it's not getting rings.

### The tool I tested with was the problem

Testing over Connect worked until it didn't, and every time it misled us, it looked like something else.

The screen wouldn't go to sleep at night. While Connect was watching, the Pi's screen tool read the lit screen as "off" and refused to switch it. A sticky-note animation I'd asked for looked broken in a recording, because Connect's frame rate is low and uneven and skipped the whole 0.7-second move. A phone video of the real wall showed it was fine.

The worst one was video. Whenever I watched a show on the wall through Connect, the network collapsed for two to six minutes at a time. Claude blamed the Pi's Wi-Fi chip and drafted a bug report. When we actually measured both directions, the Pi was downloading 2 to 6 Mbps and uploading 60 to 100 Mbps: Connect was streaming the moving picture back to my Mac. On 8 December I disconnected Connect mid-stall and the upload dropped to nearly zero within two seconds. The Wi-Fi chip was innocent, at least of that. I posted on the [Raspberry Pi forum](https://forums.raspberrypi.com/viewtopic.php?t=402150) asking for a way to cap Connect's bitrate.

The same day had one more trap. Plex was choppy on the wall, so I set it to 720p, and it played smoothly all afternoon. Claude called it fixed. That evening it was choppy again. The Pi 5 has no hardware decoder for H.264, the format most video uses, so the browser decodes it in software, and at 720p it's right at the limit. It settled at 480p, which is fine for a kitchen screen. One good session wasn't proof.

Not everything got a cause. On 1 December the wall went white: the browser's page had died and the browser kept showing a blank one in its place. Claude ruled out memory, a runaway script and the graphics chip, then proposed a leak in the screen service. I tested that on the Pi: twenty cycles, and the count barely moved. The cause is still unknown. What's on the wall instead is a watchdog that restarts the browser when the page goes quiet for two minutes.

There are four watchdogs now, for the browser and for three kinds of Wi-Fi trouble. None of them has found a root cause. They restart things; they don't explain anything. The one built for slow Wi-Fi has never had to act, and the slowdowns stopped after we rolled back a Wi-Fi firmware update on 9 December. That might be the fix. A week of quiet would make me believe it.

**NEED (optional):** what the family actually saw when the wall froze or went white. If there's a good moment here, this section gets it.

### Nest's seven-day trap

**NEED:** what you saw (the thermostat tile signed out a week later?), how long until it was traced to Google's Testing mode, and how it felt.

What's true now: a Google sign-in app left in Testing mode loses its sign-in after seven days, so the wall said the thermostats were signed out. The fix was a Personal-type client, which only my own account can sign in to, with no seven-day limit and no review. Separately, Google's Device Access, which lets an app talk to Nest thermostats at all, has a one-time $5 fee.

## Lessons

**I was the customer.** That's the lesson I'd keep if I could keep only one. Claude could build anything I described, quickly, with tests. What it couldn't do was stand in my kitchen.

You could see it in the Settings screen. Claude spread settings out instead of grouping them, and over three weeks it got worse: a new group pushed Status 63 pixels off the screen, and one section needed up to 250 pixels of scrolling. On 9 December Claude built a new "Schedule" tab to fix it. I closed that and drew my own: four tabs, with Sleep first and the times the calendar stays up inside it.

You could see it in the timers. Keeping a timer visible took six pull requests over two days. Each version passed its tests, and each failed in the kitchen: a sheet covered it, then a recipe hid it entirely, because recipes open in a second browser window. It ended as a floating card above everything, with the countdown in the recipe window's close bar too. Each change came from me using it while cooking.

And you could see it in the design grade. Claude gave its own layout 20 out of 20. It had checked everything it could measure, but nobody had stood across the room and tried to read it.

Other calls were mine for the same reason. Music keeps playing when you switch back to the calendar. Photos go up from a phone on the home network without installing anything. Dinner is never hidden on the calendar. There's no PIN on the wall, no child-proofing and no undo. Every change to the calendar shows a preview before it saves, and on the very first real write the preview caught a typed 10:01 instead of 10:00.

**Nothing counted as fixed until it worked on the real wall.** Not in the simulator, not over screen sharing, not after one good afternoon.

**The one you can steal for your own project.** The builder can only grade what it can measure, and an AI builder will grade it confidently. If you're the person who has to live with the thing, the calls that need someone standing in the room are yours. Make them, and check the rest on the real thing, not on the tool you used to build it.

## What's next

The wall still runs on a printed cradle with the Pi on the back. Next is printing and testing a case for the Pi, setting up a USB Wi-Fi adapter, and proving the Wi-Fi watchdog the first time a real slowdown happens. **NEED:** confirm this list is still current.

## Try it yourself

Mantel is open source (MIT), but it's a reference, not a product. It was built for one family's wall, some things are hard-coded for our house, and there's no installer and no support. It also reads and writes Skylight through an unofficial, reverse-engineered client, so it can break whenever Skylight changes, and using it may break Skylight's terms. The README says so plainly.

- What it does: [the Mantel pages](/mantel/)
- Parts, accounts and setup: [Hardware and setup](/mantel/setup/) and the [full setup guide](https://github.com/dwooods/mantel/blob/main/docs/setup.md)
- Code: [github.com/dwooods/mantel](https://github.com/dwooods/mantel), and the Skylight client at [github.com/dwooods/skylight-mcp](https://github.com/dwooods/skylight-mcp)

If something doesn't work for your setup, open an issue.

## The part that made it worth it

**NEED:** the moment that told you it was worth it, in your words. Something your wife or the kids did or said with the wall.
