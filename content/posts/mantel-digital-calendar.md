---
title: "Claude, Duct Tape, One Family Calendar, and Optimism"
date: 2026-12-12
draft: false
aliases: ["/posts/mantel-family-wall/"]
featuredImagePreview: "/images/mantel/mantel-counter-week.jpg"
images: ["/images/mantel/mantel-counter-week.jpg"]
tags: ["ai", "claude", "raspberry-pi", "skylight", "cloudflare-workers", "family", "home-automation", "mantel"]
description: "How Claude and I built Mantel, a family digital calendar on a Raspberry Pi, in about five weeks: what it does, what testing and iterating turned up, the calls I made, and why being the customer mattered more than the code."
summary: "\"What's for dinner?\" and \"wait, that's today?\" now have an answer on the kitchen counter. Claude wrote the code. I made the calls."
---

![Mantel on the kitchen counter, showing the week view with dinner on each day](/images/mantel/mantel-counter-week.jpg "Mantel on our kitchen counter, showing demo mode with a made-up family.")

Our family calendar lived on a screen in the living room. In the kitchen, where we actually needed it, we were still reaching for our phones: for the recipe, the timer, the thermostat, who's at the door.

So I took the Skylight connection I'd built for planning our dinners and kept going. Five weeks later, Mantel sits on our kitchen counter and does those phone jobs itself. It shows the family's week with dinner on every night, today's plans up front, and the weather, which our Skylight screen didn't show. Tap a meal and the recipe site opens, cooking video and all. Start a timer and it floats over everything. Text the screen and a sticky note drops onto today. Ring the doorbell and it pops up in the kitchen. The thermostat and the lights are a tap away, no phone needed. When nobody's touching it, our own photos take over, kept on our own storage and added without Skylight's app.

It's the screen my wife and I wanted for the whole family, and it needed no new subscription. Claude wrote nearly all of the code. I made the calls, starting with the first event Mantel ever wrote. It was set for 10:01 instead of 10:00, and the preview I'd insisted on caught it before it reached our calendar.

The product pages show [what Mantel does](/mantel/). This post is the story of building it.

## Why I built this

Mantel was my chance to build a product end to end, front end and all, around something we use every day. It's also my second project around Skylight. The first was [an AI assistant that plans our dinners](/posts/ai-assistant-plans-our-dinners/), and it left me with skylight-mcp, a reverse-engineered client for Skylight's private API, because Skylight doesn't offer an official one. That made Mantel possible without starting over. The same package runs two ways: as an MCP server (a small program that gives an AI assistant a menu of things it can do) for Duet, Claude's AI assistant, which plans the dinners, and as a library inside Mantel. When Skylight changes something and the client breaks, I fix it once.

So Mantel replaces the Skylight screen, not Skylight. Events and meals still live there. We still pay for Skylight Plus. We signed up for it to show photos, and meals are what I use it for now. It's a different screen on the same data, built the way our kitchen uses it.

The first plan was the opposite. On 11 November Mantel's first real events went to Google Calendar. Four days later, after the first run on the Pi, I reversed it: Mantel writes to Skylight, and Skylight's own sync carries events to Google. The first real Skylight write went in on 17 November. I didn't know yet how it would all work out, and I'd already built the Skylight integration for the dinner project. I wanted Mantel to use it rather than start a second path.

## What we built

[The Mantel pages](/mantel/) cover all nine jobs.

{{< clips layout="pair" >}}
{{< clip src="4-timer-from-meal" caption="On the counter: start a timer from a meal and it counts down in the corner." >}}
{{< clip src="3a-phone-add-event" shape="phone" caption="On a phone: adding an event." >}}
{{< /clips >}}

*Both clips were recorded in demo mode with a made-up family, not ours.*

Just as deliberate is what's not there: no PIN, no child-proofing, no undo, no lists, no chores, no night dimming. It's a family screen, not a locked-down one. And one thing can't be switched off: dinner shows on the calendar every day.

### Calls I made

Skylight stays where our events live, and Mantel writes to it only through the library, always with a preview first. Every sign-in stays in one locked-down place in the cloud, never pasted into a chat.

### The printed parts

The screen stands on a cradle I printed: a one-piece, Y-shaped VESA stand (VESA is the standard screw pattern on the back of a monitor) in PLA+, a common 3D-printing plastic, holding the screen since 25 November. Its first holes sat 10 mm too low for the monitor, so the 10 December version moved them up and added a dovetail rail for the Pi's case to slide onto. The case is PLA+ too, with a lid that slides down side grooves and needs no screws.

**Print files.** Download the STLs: [stand](/files/mantel/mantel-stand.stl), [Pi case](/files/mantel/mantel-pi-case.stl) and [lid](/files/mantel/mantel-pi-case-lid.stl), all printed in PLA+ with no supports. Any VESA 75 mount works instead of the stand.

![Exploded view of Mantel's hardware: the printed stand on the monitor's VESA mount, the Pi 5 and its power converter in the case, and the lid, with four assembly steps](/images/mantel/mantel-hardware-exploded.jpg "How the printed parts go together: stand, case, Pi and converter, lid.")

![The back of the screen on its printed stand, with the Pi in the open case base: SSD board on top, power converter beside it, ventilation slots in the side walls](/images/mantel/mantel-cradle-open-case.jpg "The printed stand from behind, with the Pi in the case base before the lid went on.")

![The screen from behind with the closed white Pi case on the stand's rail, on the kitchen counter](/images/mantel/mantel-pi-case-closed.jpg "The case with its lid on, on the stand's rail.")

## How it fits together

![The kitchen screen and phones reach one Cloudflare Worker through Access; the Worker alone calls Skylight, Google, Nest, Tuya and Places, while the Pi calls weather, the doorbell and apps directly](/images/mantel/mantel-big-picture.svg)

There are three parts. The kitchen screen is a Raspberry Pi 5 driving a 15.6 inch touchscreen, running the page in a full-screen browser. The phones use a small website, so nobody installs an app. Both talk to one Cloudflare Worker, a small program on Cloudflare's network that holds the sign-ins for Skylight, Google, the thermostats and the smart plugs. A stolen Pi holds no Skylight, Nest or Tuya credential and none of Mantel's Google keys. Revoke its service token in Cloudflare, the key that lets it reach the Worker, and it's cut off.

The [Under the hood](/mantel/under-the-hood/) page has a diagram for every flow, if you want the details.

### Tools & AI assist

Claude wrote the screen's page, the Pi's services, the Worker, the tests and the deploy scripts. By 8 December that came to 458 commits and 257 merged pull requests (batches of changes). It also kept a dated build log, which is where most of the dates here come from, and 250 numbered lessons.

I didn't read every line. What I did was test. Every feature got tests as it went in, and there are now 2,708 of them, plus 29 scripts that load the real page in Chrome, take screenshots and check that nothing runs off the screen. Then the real check: does it work on the real screen?

Mantel started in a private repo. In the first week of December it had burned through 1,803 of its 2,000 free GitHub Actions minutes, and Actions are free on public repos, so on 8 December all work moved to the [public one](https://github.com/dwooods/mantel). Now every push is public the moment it lands, so a guard checks each change for household details first.

### Where Claude got it wrong

Claude was wrong plenty, and always sounded sure. It gave me two causes for the slideshow's memory growth, and both were wrong when measured. It told me the Pi "peaks at 5 A", which turned out to be the power supply's rating. Its swipe passed every simulated test and failed the first time a real finger tried it. The bigger misses are in the stories below.

## What we ran into

All that makes it sound tidy. It wasn't.

### Testing without the real screen

For the first couple of weeks on the Pi, the touchscreen hadn't arrived, so I tested over a screen-sharing tool that shows the Pi's screen in a browser on my Mac. It got me surprisingly far, and it was wrong in four ways, each of which looked like a bug in Mantel. It scaled the Pi's picture to fit my window, so resizing proved nothing about layout. While it was watching, the Pi read its lit screen as off and wouldn't switch it, so the screen stayed lit at night. Its frame rate skipped a whole 0.7-second animation, so the sticky-note drop looked broken when it wasn't. And it caused the network collapse further down.

Passing tests didn't mean the screen worked. On 21 November a form passed every unit test with its Preview button below the bottom of the screen. That's why there's now a fit check that tries every form at every text size.

Once the touchscreen arrived, it showed things no test had. The monitor flashed a blue "No signal" screen before going dark. The UV tile read "3, Low" because the number was rounded and the word wasn't. The on-screen keyboard covered the Plex password box. A phone video from across the room showed the note drop reading as a pop, so it was slowed to 1.1 seconds with a bounce. I knew Mantel worked once the touchscreen was plugged in and I could stand in front of it.

### Iterating until it held up

Keeping a kitchen timer visible took six pull requests over two days. Each version passed its tests, and each failed once I used it like I would at the stove: a sheet covered it, then a recipe hid it entirely, because recipes open in a second browser window. It ended as a floating card above everything, with the countdown in the recipe window's close bar too. The sticky notes took four redesigns in one morning.

The one that could have hurt was saving. On 20 November a change could land in Skylight and still come back as an error, because the library read the calendar back after every write and didn't handle that read failing. The screen then said "Nothing was changed", which is exactly the message that makes you tap Save again and create a duplicate. Now there are three answers after Save, and two of them say plainly that Mantel isn't sure and to check before trying again. Even that took two more rounds of tests to get right.

### Designing for the kitchen

Claude spread Settings across six tabs, with Sleep on one and "keep the calendar up" on another and nothing saying which wins, so a screen that was correctly dark at 6:00 looked like the screen failing to wake. On 9 December Claude built a new "Schedule" tab to fix it. I closed that and drew my own: four tabs, with Sleep first and the times the calendar stays up inside it.

Claude graded its own layout 20 out of 20. A later review found the text too small to read across the room. Smaller things were the same story: "Every 2 weeks on Sunday, Monday, ... Saturday" wrapped to four lines and pushed the keyboard off the screen, so days now read as "Mon–Fri".

### The doorbell, and the shortcut I turned down

I wanted a popup on the screen when someone rings the doorbell. Ring's alerts never arrived through the library Mantel uses for Ring, even after its push receiver was fixed. Claude's proposal was to poll: ask Ring every few seconds whether anyone had rung.

I said no. I'm against polling. I'd rather the doorbell tell us when it rings than have the screen keep asking.

So I went looking myself. I searched ring.com and found its Notification Preferences, and inside them, Web Push Notifications: alerts sent to a web browser, switched on per device. Mantel already runs in Chromium. So the Pi keeps a signed-in browser window out of sight with alerts on, the browser hands each alert to the desktop's notification service like any other website would, and Mantel listens there:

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

No polling, and no traffic Ring didn't already send to every browser that asks for alerts. The catch is that it depends on the wording of Ring's alert. If Ring changes "Ding Alert", the popup stops, and the screen's status line says it's not getting rings.

### A show while we cook

The screen is meant to double as our kitchen TV: music or a show while dinner cooks, and the cooking video from the night's recipe. That turned out to be the hardest thing to get right.

Whenever I watched something on the screen while testing from my Mac, the network collapsed for minutes at a time. Claude was sure it was the Pi's Wi-Fi chip and drafted a bug report. When we measured both directions, the Pi was barely downloading and uploading up to 100 Mbps: the screen-sharing tool I was testing with was streaming the moving picture back to my Mac. On 8 December I disconnected it mid-stall, and the upload dropped to nearly nothing within two seconds. The Wi-Fi chip was innocent.

The same day, Plex was choppy, so I capped it at 720p and it played smoothly all afternoon. Claude called it fixed. That evening it was choppy again. The Pi 5 has no hardware decoder for H.264, the format most video uses, so the browser does the work in software and 720p is right at its limit. It settled at 480p, which is fine for a kitchen screen.

The stutter that kept coming back had nothing to do with the screen, the NAS or the network. Plex's own web player was flipping itself between playing and paused, dozens of times a second, on the first play after it opened. We found it only after I said I couldn't pause because "it keeps pausing and playing." Mantel now ignores a burst of pauses that nobody tapped, and a real Pause still works. Someone else had already reported the same loop on the Plex forum, and [we added what we found](https://forums.plex.tv/t/plex-web-keeps-rapidly-toggling-play-pause-after-releasing-held-space-chrome-ubuntu/942678). Both times, the fix I'd have reached for was in the wrong place. Measure before you fix.

{{< admonition type="note" title="Correction, December 14" open=true >}}
This paragraph first said the last round of choppy video came from the NAS (our network storage drive), which was still busy converting a movie. That was our guess on the morning of December 12, and it was wrong: the stutter came back, and the cause was Plex's own player. The 480p setting still stands.
{{< /admonition >}}

### Getting our photos off Skylight

*Added December 18, 2026.*

We signed up for Skylight Plus to show our photos on the frame. Mantel shows our photos from the NAS, so the ones already on Skylight had to come out.

The frame has its own photo feed, but it refuses a normal user sign-in. So the export reads the feed Skylight's web app uses instead, page by page. What comes back are display copies, resized to around 1200×1600, not the photos we took. They look fine on the counter, but they're no archive. If Skylight is the only place some of your photos live, that's a good reason to start keeping your own.

Each photo link is signed for one file and expires within about a week, so there's nothing worth storing or sharing. The export keeps the files and lets the links go.

I wanted a command I run myself in a terminal, not something an AI assistant can set off. A bulk download should be a step you choose, and the Skylight sign-in only ever goes to Skylight's API. Run it again and it fetches only what's new, so it works as a sync and can stay in your toolbox for as long as you keep Plus. Ours went straight into the NAS album, and every photo is showing on Mantel now. The command is on [Build your own](/mantel/setup/#photos-and-texts).

### Making a countdown worth looking at

*Added December 18, 2026.*

Mantel now has family countdowns: anyone adds one from a phone, and the nearest one sits beside today's date. Claude's first version of the countdown screen was just numbers. No color, nothing exciting. It was so mechanical.

A countdown is something people are excited to look at, so I wanted the screen to be exciting too. Before any more building, I asked Claude for design directions. It came back with three, and I picked "The path": stepping stones from the day the countdown was added. The screen went through three versions that evening. You can see where it ended up on [Features](/mantel/features/#countdowns).

## Lessons

**I was the customer.** That's the lesson I'd keep if I could keep only one. Claude could build anything I described, quickly, with tests, and check everything it could measure. What it couldn't do was stand across the room and try to use it.

**Nothing counted as fixed until it worked on the real screen.** Not in the simulator, not over screen sharing, not after one good afternoon.

A few smaller ones, each learned the hard way:

- **A retry with no limit is a load test.** The screen service retried about 1,000 times in 83 minutes before the screen's page died.
- **Read the fine print on test modes.** The thermostats kept dropping off, because Google signs out apps left in Testing mode after seven days. Switching the thermostat project to Personal fixed it.

**The one you can steal for your own project.** The builder can only grade what it can measure, and an AI builder will grade it confidently. If you're the person who has to live with the thing, the calls that need someone standing in the room are yours. Make them, and check the rest on the real thing, not on the tool you used to build it.

## What's next

The [Under the hood](/mantel/under-the-hood/#coming-next-under-the-hood) page tracks what's coming next.

Then, eventually, a Pi of its own. Mantel has only ever run on my 8 GB Pi 5, which I'd like back for other projects. The plan is a 4 GB Pi 5 running from a microSD card instead of the SSD, once memory prices come down, so it may be a while. Neither has been tried yet: the browser has peaked around 1 GB so far, so 4 GB should be enough, but "should" is exactly the word this project taught me not to trust.

## Try it yourself

Mantel is open source (MIT). It's a working product for our family, but not a kit: some things are hard-coded for our house, and there's no installer and no support. It also reads and writes Skylight through an unofficial, reverse-engineered client, so it can break whenever Skylight changes, and using it may break Skylight's terms. The README says so plainly.

- What it does: [the Mantel pages](/mantel/)
- Parts, accounts and setup: [Build your own](/mantel/setup/) and the [full setup guide](https://github.com/dwooods/mantel/blob/main/docs/setup.md)
- Code: [github.com/dwooods/mantel](https://github.com/dwooods/mantel), and the Skylight client at [github.com/dwooods/skylight-mcp](https://github.com/dwooods/skylight-mcp)

If something doesn't work for your setup, open an issue.

## The real test

Claude can tell me the tests pass, and I can tell you the screen fits. Whether it works is my wife's call. She'll let me know.
