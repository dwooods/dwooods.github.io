---
title: "Claude Was the Workhorse. The Kitchen Screen Was My Idea."
date: 2026-12-10
draft: true
tags: ["ai", "claude", "raspberry-pi", "skylight", "cloudflare-workers", "family", "home-automation", "mantel"]
description: "How Claude and I built Mantel, a family wall display on a Raspberry Pi, in about five weeks: the calls I made, the ones Claude got wrong, and why being the customer mattered more than the code."
summary: "Claude wrote nearly all the code for our new kitchen screen. The parts that made it work for my family were the calls only someone standing in that kitchen could make."
---

{{< clip src="1-week-with-dinner" caption="Mantel's week view with dinner on each day. Recorded in demo mode with a made-up family, not ours." >}}

I wanted a family calendar that works the way we do, without every new feature sitting behind another subscription. So I built one.

Five weeks later, a Raspberry Pi touchscreen on my office desk shows the family's week with dinner on every day, waiting for its spot in the kitchen. When nobody touches it, our photos take over, and it also runs kitchen timers, plays music, controls the thermostat and pops up when someone rings the doorbell. Claude wrote nearly all of the code. I made the calls, and the calls turned out to be the part that mattered.

I call it Mantel. The product pages show [what it does](/mantel/). This post is the story of building it.

## Why I built this

We use Skylight every day, and I kept running into the same wall: the features I wanted either weren't there, or came with a price tag. I didn't want to wait for someone else's roadmap, or pay for each idea one at a time. I'm a product person, and this was a product I use every day. I wanted to build the whole experience end to end, the screen, the phone and everything behind them, with features I hadn't seen anyone offer.

Claude was the workhorse. The problem, the design and the ideas were mine.

This is my second project around Skylight. The first was [an AI assistant that plans our dinners](/posts/ai-assistant-plans-our-dinners/), and it left me with skylight-mcp, a reverse-engineered client for Skylight's private API, because Skylight doesn't offer an official one. That made Mantel possible without starting over. The same package runs two ways: as an MCP server for Duet, Claude's AI assistant, which plans the dinners, and as a library inside Mantel. When Skylight changes something and the client breaks, I fix it once.

So Mantel replaces the Skylight screen, not Skylight. Events and meals still live there. We still pay for Skylight Plus, which is what meals need, and Mantel adds no new subscription. It's a different screen on the same data, built the way our kitchen uses it.

The first plan was the opposite. On 10 November the plan was to write events to Google Calendar. Five days later, after the first run on the Pi, I reversed it: Mantel writes to Skylight, and Skylight's own sync carries events to Google. I didn't know yet how it would all work out, and I'd already built the Skylight integration for the dinner project. I wanted Mantel to use it rather than start a second path.

## How it fits together

![The wall and phones reach one Cloudflare Worker through Access; the Worker alone calls Skylight, Google, Nest, Tuya and Places, while the Pi calls weather, the doorbell and apps directly](/images/mantel/mantel-big-picture.svg)

There are three parts. The wall is a Raspberry Pi 5 driving a 15.6 inch touchscreen, running the page in a full-screen browser. The phones use a small website, so nobody installs an app. Both talk to one Cloudflare Worker, a small program on Cloudflare's network that holds every sign-in (Skylight, Google, the thermostats, the smart plugs). The Pi never holds any of those, so if someone walked off with it, the worst they could do is what the wall itself can do.

The [Under the hood](/mantel/under-the-hood/) page has a diagram for every flow, if you want the details.

### Tools & AI assist

Claude wrote the wall, the Pi's services, the Worker, the tests and the deploy scripts. By 8 December that came to 458 commits and 257 merged pull requests. It also kept a dated build log and, by the end, 250 numbered lessons, which is where most of the dates in this post come from.

I didn't read every line. What I did was test. Every feature got tests as it went in, and there are now 2,708 of them, plus 29 scripts that load the real page in Chrome, take screenshots and check that nothing runs off the screen. Then the real check: does it work on the wall?

For the first couple of weeks on the Pi I couldn't answer that properly. The touchscreen hadn't arrived, so I tested over Raspberry Pi Connect, which shows the Pi's screen in a browser on my Mac. It got me surprisingly far, and it also lied to me in ways I'll come back to. I knew Mantel worked once the touchscreen was plugged in and I could stand in front of it.

Mantel started in a private repo. In the first week of December it had burned through 1,803 of its 2,000 free GitHub Actions minutes, and Actions are free on public repos, so on 8 December all work moved to the [public one](https://github.com/dwooods/mantel). Now every push is public the moment it lands, so a guard checks each change for household details first.

### Where Claude got it wrong

Claude was wrong plenty, and confidently:

- It gave two confident causes for the slideshow's memory growth. Both were wrong when measured.
- It said the Pi "peaks at 5 A". That was the power supply's rating.
- It told me to set a spending cap that Google doesn't offer for that API.
- The swipe passed every simulated test and failed on the real touchscreen.
- It proposed a cause for the wall turning white. Tested on the Pi, it was wrong, and the cause is still unknown. A watchdog now restarts the browser when it happens.
- It merged a change before its test check had passed. It passed later.
- It spread Settings across six tabs, with Sleep and "keep the calendar up" on different ones and nothing saying which wins. A screen that was correctly dark at 6:00 looked like the wall failing to wake.
- It blamed the Wi-Fi chip, and called Plex fixed after one good afternoon. More on both below.
- It graded its own design 20 out of 20. A later review found the text too small to read across the room.

### Calls I made

Claude built what I described. These were the descriptions:

- Skylight stays where our events live. Mantel writes to it, always with a preview first, and only through the library.
- Every sign-in is kept in one locked-down place in the cloud, and no token is ever pasted into a chat.
- No PIN on the wall, no child-proofing and no undo.
- Dinner is never hidden on the calendar.
- Texts to the wall became loose sticky notes. I redesigned them four times in one morning.
- Thermostats and lights are controlled directly, not through Home Assistant. No lists, no chores and no night dimming.
- Music plays on; films don't. Spotify and Pandora keep playing behind the calendar. Plex, Prime Video and YouTube close when the wall goes idle and never play unseen.
- Timers float over everything, a card you can drag anywhere on every screen.
- Photos with no app and no sign-in: anyone on the home Wi-Fi scans a QR code and uploads from their phone's browser.
- A year of calendar, not two months: four weeks back and 52 forward, with a month picker to jump to any week.
- The "where" box on a new event looks up real addresses.
- How each screen navigates, which apps go on the wall, what the House screen controls, and how the weather screen and the holiday themes look.

## What went wrong

### The doorbell, and the shortcut I turned down

I wanted a popup on the wall when someone rings the doorbell. Ring's alerts never arrived through the library Mantel uses for Ring, even after its push receiver was fixed. Claude's proposal was to poll: ask Ring every few seconds whether anyone had rung.

I said no. I'm against polling. I'd rather the doorbell tell us when it rings than have the wall keep asking.

So I went looking myself. I searched ring.com and found its Notification Preferences, and inside them, Web Push Notifications: alerts sent to a web browser, switched on per device. Mantel already runs in Chromium. So the Pi keeps a hidden ring.com window signed in with alerts on, Chromium hands each alert to the desktop's notification service like any other website would, and Mantel listens there:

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

### A show while we cook

The wall is meant to double as our kitchen TV: music or a show while dinner cooks, and the cooking video from the night's recipe. That turned out to be the hardest thing to get right.

Whenever I watched something on the wall while testing from my Mac, the network collapsed for minutes at a time. Claude was sure it was the Pi's Wi-Fi chip and drafted a bug report. When we measured both directions, the Pi was barely downloading and uploading up to 100 Mbps: the screen-sharing tool I was testing with was streaming the moving picture back to my Mac. On 8 December I disconnected it mid-stall, and the upload dropped to nearly nothing within two seconds. The Wi-Fi chip was innocent.

The same day, Plex was choppy, so I capped it at 720p and it played smoothly all afternoon. Claude called it fixed. That evening it was choppy again. The Pi 5 has no hardware decoder for H.264, the format most video uses, so the browser does the work in software and 720p is right at its limit. It settled at 480p, which is fine for a kitchen screen.

### Nest's seven-day trap

Controlling the thermostats from the wall took more Google paperwork than code. Google charges a one-time $5 Device Access fee before any app can reach Nest devices, which I paid on 2 December. Then it wants two separate projects: Device Access, which decides which devices an app may touch, and a Google Cloud project, which holds the sign-in the Worker uses.

It worked, and then a week later the wall said the thermostats were signed out. A Google sign-in app left in Testing mode gets sign-ins that expire after seven days. That's Google's rule for unpublished apps. The way out is to publish the app, which normally means a home page, a privacy policy and sometimes Google's review, and the Publish button stayed greyed out for me anyway. The fix was a Personal-type project, meant for your own use, whose sign-ins don't carry the seven-day limit. On 10 December, a week after the switch, I changed a thermostat from the wall and it took.

## Lessons

**I was the customer.** That's the lesson I'd keep if I could keep only one. Claude could build anything I described, quickly, with tests. What it couldn't do was stand in my kitchen.

You could see it in the Settings screen. Over three weeks it kept getting worse: a new group pushed Status 63 pixels off the screen, and one section needed up to 250 pixels of scrolling. On 9 December Claude built a new "Schedule" tab to fix it. I closed that and drew my own: four tabs, with Sleep first and the times the calendar stays up inside it.

You could see it in the timers. Keeping a timer visible took six pull requests over two days. Each version passed its tests, and each failed once I used it like I would at the stove: a sheet covered it, then a recipe hid it entirely, because recipes open in a second browser window. It ended as a floating card above everything, with the countdown in the recipe window's close bar too.

And you could see it in the design grade. Claude gave its own layout 20 out of 20. It had checked everything it could measure, but nobody had stood across the room and tried to read it.

Even the cautious calls paid off where I could see them. Every change to the calendar shows a preview before it saves, and on the very first real write the preview caught a typed 10:01 instead of 10:00.

**Nothing counted as fixed until it worked on the real wall.** Not in the simulator, not over screen sharing, not after one good afternoon.

**The one you can steal for your own project.** The builder can only grade what it can measure, and an AI builder will grade it confidently. If you're the person who has to live with the thing, the calls that need someone standing in the room are yours. Make them, and check the rest on the real thing, not on the tool you used to build it.

## What's next

First, finishing the printed cradle and the case for the Pi, so Mantel can leave my office and go on the wall. Then, eventually, a Pi of its own. Mantel has only ever run on my 8 GB Pi 5, which I'd like back for other projects. The plan is a 4 GB Pi 5 running from a microSD card instead of the SSD, once memory prices come down, so it may be a while. Neither has been tried yet: the browser has peaked around 1 GB so far, so 4 GB should be enough, but "should" is exactly the word this project taught me not to trust. After that, maybe more apps, once this is out and I've lived with it a while longer.

## Try it yourself

Mantel is open source (MIT), but it's a reference, not a product. It was built for one family's wall, some things are hard-coded for our house, and there's no installer and no support. It also reads and writes Skylight through an unofficial, reverse-engineered client, so it can break whenever Skylight changes, and using it may break Skylight's terms. The README says so plainly.

- What it does: [the Mantel pages](/mantel/)
- Parts, accounts and setup: [Hardware and setup](/mantel/setup/) and the [full setup guide](https://github.com/dwooods/mantel/blob/main/docs/setup.md)
- Code: [github.com/dwooods/mantel](https://github.com/dwooods/mantel), and the Skylight client at [github.com/dwooods/skylight-mcp](https://github.com/dwooods/skylight-mcp)

If something doesn't work for your setup, open an issue.

## The real test

It hasn't happened yet. Mantel still sits in my office while I finish its cradle and the Pi's case, and the Skylight is still on the wall. The real test is the day I take the Skylight down and hang Mantel in its place, in the kitchen or the living room.

Claude can tell me the tests pass, and I can tell you the screen fits. Whether it works is my wife's call. She'll let me know.
