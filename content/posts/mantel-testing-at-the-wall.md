---
title: "Claude's Theories Were Wrong. The Wall Was Right."
date: 2026-12-10
draft: true
tags: ["ai", "claude", "testing", "raspberry-pi", "debugging", "mantel"]
description: "Building Mantel, our kitchen wall display, Claude gave me confident causes for half a dozen problems. Most were wrong. Here's how testing at the real wall caught them, and what four watchdogs still can't explain."
summary: "Claude blamed the Wi-Fi chip and drafted a bug report. The real culprit was the tool I was testing with. Five weeks of confident theories, and the wall that disproved them."
---

<!-- DRAFT. Lines marked NEED are waiting on David's answers. Nothing here is approved yet. -->

Whenever I watched a show on our kitchen wall, the network collapsed for two to six minutes at a time. Claude was sure it was the Raspberry Pi's Wi-Fi chip, and drafted a bug report. At 1:55:56 PM on 8 December, in the middle of a stall, I disconnected the screen-sharing tool I'd been testing with. Within two seconds the Pi's upload fell from tens of megabits a second to nearly nothing. The Wi-Fi chip was innocent. The tool I was using to watch the wall was the load.

That happened a lot while building [Mantel](/posts/mantel-family-wall/), our family wall display. Claude wrote nearly all the code and gave confident explanations for every problem. Many of those explanations were wrong, and the only thing that caught them was testing on the real wall.

{{< clip src="5-text-note-drops" caption="A note dropping onto the wall. Over screen sharing this animation looked broken; a phone video of the real screen showed it was fine. Recorded in demo mode with a made-up family." >}}

## What "tested" meant

For the first couple of weeks on the Pi, the touchscreen hadn't arrived. I tested over Raspberry Pi Connect, which shows the Pi's screen in a browser on my Mac, and judged animation smoothness from phone videos of the screen, frame by frame. Layout was checked off the Pi: the real page rendered at the wall's 1920x1080 in desktop Chrome, with screenshots.

Every feature got tests as it went in. Today there are 2,708 of them in 142 files. On top of those are 29 scripts that drive the real page in Chrome against made-up data and save screenshots. One of them, the fit check, tries every form at every text size to make sure nothing runs off the screen. It exists because on 21 November a form passed every unit test with its Preview button below the bottom edge. The last piece was a demo mode with a made-up family, so I could record clips like the one above without showing our real calendar.

None of that is the point of this post. All of it passed while the wall was still wrong.

### Tools & AI assist

Claude wrote the tests, the scripts and the code they test. It also wrote a dated build log and 250 numbered lessons, which is where every time and number in this post comes from. And it wrote the theories. **NEED:** who ran the checks at the wall: you by hand, Claude over SSH while you watched, or both? The sections below say "we" until this is settled.

## The theories testing disproved

| Problem | Claude's theory | The test | What was true |
|---|---|---|---|
| Browser memory climbing 10 to 13 MB a minute | The slideshow keeps churning while the screen is dark | Read the code: going dark stops the slideshow. Two overnight runs | No leak. Memory climbed and fell back to the same floor. The churn's cause was never found |
| Same | The tool recording the measurements caused it | Turned measurement off | The same or higher without it |
| The wall turned white | A leak in the screen service, one file per retry | 20 real cycles on the Pi, 3 December | The count barely moved. The page's renderer had died; the cause is still unknown |
| Network stalls during video | The Pi's Wi-Fi chip | Measured upload and download separately, then disconnected Connect mid-stall | Connect's screen sharing uploading the picture to my Mac |
| The wall went dark and wouldn't wake | A screen-sharing session left open (the same log line had meant that twice before) | Tried the system update without the overclock | A graphics update combined with the overclock. The overclock is gone for good |

The pattern wasn't that Claude was careless. Each theory fit the evidence it had. The memory theory matched a real climb. The Connect theory for the dark wall matched a log line that had meant exactly that on two earlier days. What none of them had was a test that could prove them wrong, until we ran one.

## What screen sharing hid

Connect was the reason I could test at all before the touchscreen arrived. It was also wrong in four different ways, and each one looked like a bug in Mantel:

- **Layout.** Connect shows the Pi's fixed 1920x1080 picture scaled to fit, so resizing the window never re-lays out the page. Everything looked fine at any size, which proved nothing.
- **Screen power.** While Connect was watching, the Pi's screen tool read the lit screen as "off" and refused to switch it. The wall stayed lit at night until sleep was changed to end any open Connect session.
- **Frame rate.** A recording of the sticky-note drop through Connect showed no animation at all. Connect's frame rate is low and uneven, and it skipped the whole 0.7-second move.
- **Bitrate.** The one from the top of this post: watching video on the wall through Connect made the Pi upload 60 to 100 Mbps against 2 to 6 Mbps of download. I asked on the [Raspberry Pi forum](https://forums.raspberrypi.com/viewtopic.php?t=402150) for a way to cap it.

Once the touchscreen went up, the real screen showed things no test had. The monitor flashes a blue "No signal" screen before it goes dark. The UV tile read "3, Low" because the number was rounded and the word wasn't. The on-screen keyboard covered the Plex password box. A phone video from across the room showed the note "drop" read as a pop, so it was slowed to 1.1 seconds with a bounce.

## Trial and error

### Plex: one good afternoon

On 8 December, Plex was choppy on the wall even with Connect off. The browser was using more than a full CPU core to decode the video in software. Around 2:12 PM I capped Plex's home streaming at 720p, which makes the server convert the video to something lighter, and it played smoothly. Claude called it fixed.

At 7:47 PM it was choppy again. That evening's film was a small 1080p file, under the cap, so Plex sent it as-is. Forcing a 720p conversion was still choppy, and by 8:05 PM it was playing and stopping with the browser at 240% CPU. 480p was smooth, and it's been 480p since 8:07 PM. At 9:47 PM the graphics chip was ruled out, and the real limit turned up: the Pi 5 has no hardware decoder for H.264, the format most video uses, and the browser can't decode 720p or above smoothly in software.

The build log's own note says it best: "smooth at 720p this afternoon" was misleading. One good session isn't evidence when the hardware is at its limit.

### The Christmas tree that was never there

The holiday themes draw a small scene in the bottom corner of the calendar, like a Christmas tree in December. On 1 December the tree covered a "No school" bar, so Claude added a guard: hide the scene whenever it would cover a card. The tests passed. On 8 December it turned out the tree had simply never been there on a busy week, because on a busy week something is always in that corner. The guard hid it every time. The fix reversed the rule: the tree always shows, and the list under it makes room.

### "Nothing was changed", when it was

This is the one that could have hurt. On 20 November, a change written to Skylight from the wall could land and still come back as an error, because the Skylight library read the calendar back after every write and didn't handle that read failing. The wall then told you "Nothing was changed", which is exactly the message that makes a person tap Save again and create a duplicate.

The fix was to stop pretending to know. Mantel now has three different answers for after you press Save, and two of them say plainly that it isn't sure:

```ts
  nothing: "Nothing was changed.",
  // The write was sent, but reading it back didn't find it.
  not_confirmed: "Sent to Skylight, but Mantel could not see it there afterwards. Check the meals before trying again.",
  // Skylight's answer couldn't be read at all. It may or may not have landed.
  outcome_unknown: "Skylight did not answer clearly. Check the meals before trying again.",
```

From [`worker/meals-page.ts`](https://github.com/dwooods/mantel/blob/36d413a/worker/meals-page.ts#L53-L56) (one line left out, comments added).

Even that took two more rounds. A deliberate break in the code still passed the tests until a test was added where the write itself throws. Then two plain refusals, like "Skylight isn't set up yet", started showing as "not sure", and the fix there was a test that ties every error the library can return to its right message.

### The rest, in short

| What | How long it took | What the wall showed that tests didn't |
|---|---|---|
| Keeping a kitchen timer visible | Six pull requests over two days | A sheet covered the timer, then a recipe hid it entirely, because recipes open in a second browser window |
| The Settings screen | Three weeks of growth, then a redesign | A new section pushed Status 63 pixels off the screen at the largest text size. Claude built a new tab to fix it. It was closed in favor of my own four-tab design |
| Repeating events on several days | One fix, after the fit check learned new cases | "Every 2 weeks on Sunday, Monday, ... Saturday" wrapped to four lines and pushed the keyboard off the screen. Days now read as "Mon–Fri" |

## Four watchdogs, no causes

Some problems never got a cause. For those, the wall has watchdogs: small programs that notice something has gone wrong and restart it. There are four of them, and not one has ever explained anything.

| Watchdog | Watches for | Fired for real? | Cause found? |
|---|---|---|---|
| Browser | The wall page going silent for 2 minutes (the white screen) | Not seen yet | No. Memory, a runaway script, the graphics chip and the leak theory were all ruled out |
| Wi-Fi reconnect | The Pi sitting disconnected for 2 minutes | Never needed | Partly. Drops stopped after three router changes made at once, so I can't tell which one fixed it |
| Wi-Fi address | Connected, but no address for 2 minutes | Not seen | No |
| Wi-Fi throughput | A test download staying slow for 9 minutes while the network still answers | Never acted | Half. The video stalls were Connect. Other stalls that only a reboot fixed are unexplained |

There is one suspect for those last stalls: a Wi-Fi firmware update that arrived on 27 November. We rolled it back on 9 December, and no stall has been recorded since. That might be the fix. A day of quiet isn't proof, and after Plex, I'm not calling it.

## Lessons

**One good session isn't evidence.** Plex at 720p was smooth for an afternoon. The hardware was at its limit, and the next film tipped it over.

**The tool you measure with can be the load.** I spent days on a Wi-Fi problem that was my own screen sharing. Measure both directions before blaming a link.

**Passing tests aren't the same as fitting on the screen.** The Preview button below the fold, the hidden tree and the covered timer all passed their tests.

**A watchdog keeps the wall up, but it doesn't tell you why.** Four of them, zero causes found.

**The one you can steal for your own project.** Treat every confident explanation, from an AI or from yourself, as a guess until a test could have proved it wrong. Then run that test where the thing actually lives, not on the tool you use to look at it. Claude was never short of a theory. The wall was the only thing that ever settled one.

## Try it yourself

The code, tests and wiring scripts are all in [github.com/dwooods/mantel](https://github.com/dwooods/mantel) (MIT). It's a reference, not a product, and it reads and writes Skylight through an unofficial, reverse-engineered client, so read the README first. The [Mantel pages](/mantel/) cover what it does and how to build one, and [the story of building it](/posts/mantel-family-wall/) covers why. If a check of mine is wrong, open an issue.

**NEED (ending):** the closing beat. Either a moment from the wall, or where the firmware question stands by the time this publishes.
