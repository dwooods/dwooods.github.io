---
title: "Build story"
description: "How I built Mantel with Claude in about five weeks: what worked, what broke, and how I knew."
weight: 5
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

Claude wrote nearly all the code. I made the decisions, and checked its work on the real wall. Here's how five weeks went, what broke, and what I'd tell someone starting their own.

## How I knew it worked

- Nothing counted as fixed until it worked on the real wall: not in a simulator, and not over screen sharing.
- Measure before deciding: pixels on the rendered wall, network traffic in both directions, the browser's CPU.
- When Claude proposed a cause, I tested it on the Pi. Two memory explanations and the Wi-Fi-chip theory were refuted that way.
- One good session isn't proof. Plex looked fixed at 720p one afternoon and was choppy again that evening.
- Not every feature has passed this bar yet. The labels on [Features](/mantel/features/) and [Under the hood](/mantel/under-the-hood/) say which.

## Timeline

| Date | What happened |
| --- | --- |
| 31 Oct | First commit: the photo screensaver, and the product design. |
| 9 Nov | The Skylight library gains what Mantel needs; Mantel gets its own Claude project and its first cloud route. |
| 10 Nov | Plan: write events to Google Calendar. |
| 14–15 Nov | First run on the Pi. Plan reversed: write to Skylight and let its sync carry events to Google. |
| Late Nov | Event writes, meals, repeats, weather, holiday themes, photos from phone and USB. |
| 1 Dec | The public repo goes live. |
| 2–7 Dec | Smart home, apps, Wi-Fi from the wall, per-person view, texts to the wall, the phone website, photo backup. |
| 7–8 Dec | Kitchen timers, Spotify and Pandora, music behind the wall, holiday themes on every screen, and phone tiles that read the wall's own health. |
| 8 Dec | All work moves to the public repo. |
| 9 Dec | A demo mode with a made-up family, used for every clip on these pages. A Wi-Fi firmware update, the likely cause of the slowdowns, is rolled back. The wall switches to its backup network on its own for the first time, in about 20 seconds. |

## What Claude did

Wrote the wall, the Pi server, the cloud Worker, the tests and the deploy scripts, plus the docs, a dated build log and 250 numbered lessons. Across the old private repo and the public one, that's 458 commits and 257 merged pull requests, as of 8 Dec. Debugged on the real hardware from journals and screenshots I pasted. Rendered the wall in a headless browser to review layouts.

## Where Claude got it wrong

- Gave two confident causes for the screensaver's memory growth; both were wrong when measured.
- Said the Pi "peaks at 5 A" when that was the power supply's rating.
- Told me to set a spending cap that Google doesn't offer for that API.
- The swipe passed every simulated test and failed on the real touchscreen.
- Proposed a cause for the white screen; tested on the Pi and refuted. The cause is still unknown.
- Merged a change before its test check had passed (it passed later).
- Blamed the Pi's Wi-Fi chip when the network collapsed during films. The real load was screen sharing, sending the picture to my Mac while I tested remotely.
- Called choppy Plex "fixed" at 720p after one smooth afternoon; it was choppy again that evening. It settled at 480p.
- Graded its own design 20 out of 20; a later review found the text too small to read across the room.
- Spread Settings across six tabs, with Sleep and "Keep the calendar up" on different ones and nothing saying which wins, so a correctly dark screen at 6:00 looked like the wall failing to wake. It's now four tabs: Display, Calendar, Meals, General.

## Calls I made

- Skylight stays where events live; Mantel writes to it, preview first, through the library only.
- One locked box per sign-in; no token ever pasted into a chat.
- No PIN on the wall, no child-proofing, no undo.
- Dinner is never hidden on the calendar.
- Texts became loose sticky notes; I redesigned them four times in one morning.
- Thermostats and lights direct, not through Home Assistant. No lists, chores or night dimming.
- **Music plays on; films don't.** Spotify and Pandora keep playing behind the wall with a Back to wall button ("music keeps on, wall comes back"). Plex, Prime Video and YouTube close when the wall goes idle and never play unseen.
- **Timers float over everything.** A kitchen timer runs across every screen as a card you drag anywhere, like a sticky note, and it sits on top of every other sheet.
- **Photos with no app and no sign-in.** Anyone on the home Wi-Fi scans the QR code and uploads from their phone's browser. There's no PIN and no account.
- **A year of calendar, not two months.** You can browse four weeks back and 52 forward (it was eight), and tapping the dates opens a month picker that jumps to any week.
- No polling the doorbell. Ring's alerts never arrived through the library, even with its push receiver fixed, and Claude proposed polling Ring for rings instead. I said no. Searching ring.com, I found its Notification Preferences and, inside, Web Push Notifications: alerts sent to a browser, switched on per device, Ring on and Motion off. Mantel already runs in Chromium, so the browser's own notifications were the natural way in: the wall listens to a hidden ring.com window.

## Problems worth telling

### The sign-in that works only once

Skylight's refresh token rotates every time it's used. Mantel keeps exactly one Skylight client, inside one Durable Object, so there's only ever one refresher. The header comment says why:

```ts
 * SkylightSession: the one place Mantel holds a Skylight sign-in and talks to Skylight.
 *
 * Why the client lives here and not in the Worker: refresh tokens rotate on use, and the
 * refresh is a network call made by the library's client. The client shares one in-flight
 * refresh, but only within one client object. One object, one client, one refresher.
```

```ts
  #skylight(): Skylight {
    if (!this.#client) {
      this.#client = createSkylight({
        frameId: this.env.SKYLIGHT_FRAME_ID ?? "",
        timezone: this.env.SKYLIGHT_TIMEZONE ?? "",
        credential: credentialStore(this.ctx.storage),
        labels: "as-is",
      });
    }
    return this.#client;
  }
```

From [`worker/session.ts`](https://github.com/dwooods/mantel/blob/acc86b2/worker/session.ts#L472-L484) (one comment trimmed).

### The wall that turned white

The root cause is still unknown. What's in place is a watchdog: the page asks the screen service about the screen every few seconds, and when those questions stop for two minutes, the browser is restarted, waiting longer after each try, from 10 minutes up to an hour. It hasn't yet been seen firing on its own.

```ts
    const silent = now - lastAsked;
    if (silent < this.opts.silentMs) return "ok";
    if (this.opts.restart === null) {
      if (!this.told) this.log(`kiosk: the wall page has been silent for ${Math.round(silent / 1000)} s; no restart command is set`);
      this.told = true;
      return "disabled";
    }
    const wait = this.streak === 0 ? this.opts.backoffMs : Math.min(this.opts.backoffMs * 2 ** (this.streak - 1), this.opts.maxBackoffMs);
    if (now - this.lastRestart < wait) return "waiting";
    // Set before the command runs, so a tick that lands while it is still running waits like any other.
    this.streak += 1;
    this.lastRestart = now;
    this.log(`kiosk: the wall page has been silent for ${Math.round(silent / 1000)} s; restarting the browser (try ${this.streak})`);
    try {
      await this.opts.restart();
      return "restarted";
    } catch (err) {
      this.log(`kiosk: restart failed (${err instanceof Error ? err.message : String(err)})`);
      return "failed";
    }
```

From [`src/kiosk-watchdog.ts`](https://github.com/dwooods/mantel/blob/acc86b2/src/kiosk-watchdog.ts#L49-L68).

### SSH that kept resetting

A phantom address conflict made the Pi delete its route to its own network, and from then on the router reset about one SSH connection in 25. The fix is one setting:

```ini
# No IPv4 duplicate-address detection (2026-12-05). At the wall NetworkManager 1.52.1 reported
# "conflict detected for IP address ... with host 00:00:00:00:00:00" (no real device) about 1 h 40 min after boot,
# and in the same instant deleted the on-link route for the home network. From then on the Pi sent replies to
# neighbours through the router (ping TTL 63), and the router reset about 1 ssh connection in 25.
# Adding the route back by hand stopped both. A profile that sets its own ipv4.dad-timeout overrides this.
[connection]
ipv4.dad-timeout=0
```

From [`deploy/pi/networkmanager-mantel.conf`](https://github.com/dwooods/mantel/blob/acc86b2/deploy/pi/networkmanager-mantel.conf#L1-L10) (the file's first three comment lines trimmed).

### The film that broke only when someone watched remotely

This led to [the Wi-Fi flow](/mantel/under-the-hood/#slow-wi-fi-fixes-itself), and to my [Raspberry Pi forum post](https://forums.raspberrypi.com/viewtopic.php?t=402150) asking for a cap on screen sharing.

### Choppy Plex

The Pi 5 has no hardware H.264 decoder, so three fixes failed before it settled at 480p. Along the way we also tried a loudness boost for quiet dialogue; it sounds about the same.

### The Christmas tree that never showed on busy weeks

Fixed 8 Dec.

### Green tiles on a sick wall

See [the health flow in Under the hood](/mantel/under-the-hood/#the-wall-reports-its-own-health).

### Timers

The ask moved four times in 30 hours, each time from using it in the kitchen.

## Going public

Mantel started in a private repo, copied to the public one in cleaned snapshots. On 8 Dec all work moved to the public repo, for a plain reason: the private repo had used 1,803 of its 2,000 free GitHub Actions minutes in the first week of December, and Actions are free on public repos. Every push is now public the moment it lands, so the checks run first: a secret scanner, and a guard that checks every added line, file name and commit message against a list of household terms. It can't see pull request text, comments or screenshots, so I check those by hand. The old repo is archived, not published, because its history holds household details.

## What's next

- Print and test the Pi case, and fix the cradle's VESA holes.
- Set up the USB Wi-Fi adapter.
- Watch for a week whether rolling back the Wi-Fi firmware ended the slowdowns.
- Prove the Wi-Fi watchdog and the amber warning on the first real slowdown.
- Try running from a microSD card.

## Lessons worth borrowing

**Touch is proven only on the real screen.** The swipe worked in every test and failed on the wall.

**A retry with no limit is a load test.** The screen service retried about 1,000 times in 83 minutes before the wall page died.

**A browser that's running isn't a page that's working.** Watch the thing that fails.

**Measure, don't count.** Render it and measure pixels before calling a layout done.

**The preview step paid for itself on the first real write.** Someone typed 10:01 instead of 10:00.

**Check the schedule against when the machine is on.** The NAS is off at night.

**Measure both directions before blaming a link.** The stall was upload, from the tool watching the screen.

**A health check from the cloud can't see the house's own link.** Measure on the wall and report out.

**A guard that hides decoration can hide it every time.** If it must always show, reserve its space first.

**Score only what you've measured or seen.** A fix isn't done until the screenshot from the wall.
