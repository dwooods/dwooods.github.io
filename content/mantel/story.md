---
title: "How it was built"
description: "How Mantel was built with Claude in about five weeks, and what's next."
weight: 5
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

Mantel was built with Claude in about five weeks. Claude wrote nearly all of the code, and nothing counted as working until it worked on the real screen. The full story, with the misses and the decisions behind them, is in [the blog post](/posts/mantel-family-wall/).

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

## What's next

- Finish the cradle and the Pi case, then hang the screen in the kitchen.
- Eventually, once Pi prices come down: a 4 GB Pi 5 running Mantel from a microSD card, so the 8 GB Pi 5 is free for other projects. That will also test two things the FAQ marks as untried: whether [a Pi 5 with less memory](/mantel/faq/#can-i-use-a-pi-5-with-less-memory) is enough, and whether [a microSD card](/mantel/faq/#what-hardware-does-it-need) works.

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
