---
title: "Hardware and setup"
description: "The parts, the printed cradle, the wiring and the accounts it took."
weight: 4
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

What it takes to build one. Read the checklist before buying anything. Every step, account and command is in the full setup guide.

<!-- Placeholder URL: docs/setup.md is being written in dwooods/mantel; confirm the final link before publishing. -->
<p class="mantel-cta-row"><a class="mantel-btn mantel-btn-primary" href="https://github.com/dwooods/mantel/blob/main/docs/setup.md"><i class="fa-brands fa-github" aria-hidden="true"></i> Full setup guide</a></p>

## Before you start: a reality check

No subscription doesn't mean no setup. You'll need:

- The hardware below; everything plugs in, nothing to solder, plus a 3D printer for the cradle, or any VESA mount. The Pi case is an optional design, not needed to reproduce our wall.
- A Skylight account (its free calendar).
- A Cloudflare account and a domain name.
- A Google account with a Cloud project, for Nest and address search, plus Google Voice for texts.
- A Tuya developer account linked to Smart Life, if you want the lights.
- A Synology NAS, optional.
- Comfort with a terminal: cloning a repo, editing config, deploying to the cloud and the Pi.

Don't need House, Apps or a NAS? Turn them off in Settings and skip those accounts.

## Parts

| Part | What it does |
| --- | --- |
| Raspberry Pi 5, 8 GB | The computer. The only size tested; 4 GB is a cautious, untested suggestion (see the [FAQ](/mantel/faq/)) |
| Raspberry Pi Active Cooler | Clip-on heatsink and fan |
| Waveshare PCIe to M.2 HAT+ | Adapter for an NVMe drive (optional) |
| Any M.2 2230 NVMe SSD | Storage, ours is 512 GB (optional: I already had one; microSD is untested, and next on my list) |
| HOWENS 15.6 in IPS touchscreen | 1080p, 10-point touch, VESA 75 mount, 12 V |
| Mean Well 12 V 5 A power supply | One supply for everything |
| 5.5 x 2.1 mm DC splitter, 1 female to 2 male | Feeds the screen and the converter |
| UCTRONICS 12 V to 5 V buck converter | Powers the Pi over USB |
| 3D-printed cradle (PLA+) | Y-shaped VESA stand that holds the screen (in use) |
| 3D-printed Pi case (PLA+) | Holds the Pi, converter and splitter (designed, not yet printed) |

## The printed parts

{{< status works >}} **The cradle.** A one-piece, Y-shaped VESA stand printed in PLA+, in use since 25 Nov. It's an open frame: no wood, no enclosure. Its holes sit slightly low and were forced to fit; the fix waits on a measurement.

{{< status designed >}} **The Pi case.** Designed 8 Dec in PLA+, not printed or tested yet. It attaches to the back of the cradle. A closed box about 130 x 130 x 53 mm with a four-screw lid. It slides onto a dovetail rail on the stand's stem and lifts off upward, and holds the Pi (with its cooler and M.2 board), the converter and the splitter, with the cables exiting downward.

Print files: in the public repo and on Printables or Thingiverse. {{< placeholder "Links once the files are up" >}}

{{< placeholder "Photo: the cradle from the front. Waiting on the new cradle." >}}

{{< placeholder "Photo or render: the Pi case on its rail." >}}

## Power and wiring

One 12 V supply, split two ways: one lead to the screen, one to the converter, which feeds the Pi over USB.

![Power: wall plug to a 12 V supply, a splitter, then the screen and a 12 V to 5 V converter that feeds the Pi](/images/mantel/power-wiring.svg)

## Accounts and setup it took

The parts nobody sees. Two that bit me: use a Personal-type Google client for Nest, because a Testing one signs you out every 7 days. And Tuya's free IoT Core plan starts as a trial you have to extend; Mantel warns two weeks before it ends.

**Google, for the Nest thermostats.** A Device Access project, a Google Cloud project with the Smart Device Management API on, and a sign-in client for the Worker. Left in Testing mode, Google signed it out every 7 days; reconnected with a different project type to stop that.

**Google, for address search.** The Places API turned on in Google Cloud, so typing an event's location suggests real addresses.

**Tuya, for the Smart Life lights.** A Tuya Cloud project linked to the Smart Life account, so the lights already in the app show up. The free cloud plan needs renewing now and then; the wall warns ahead.

**Google Voice and Gmail, for texts.** A Voice number that forwards texts to email, and a Gmail filter that sends them on to an address on your domain.

**Cloudflare.** A domain, Access for sign-in, the Worker and its storage, Email Routing and an R2 bucket for photo backups.

**Skylight.** Signed in once through Mantel's own setup page, never by pasting a token anywhere.

**Synology NAS (optional).** A Mantel folder in Synology Photos, an hourly mirror, a backup share and a share for delete requests.

## Builder outline

{{< status mysetup >}} Only ever run by me, for one household. Treat it as an outline; the full setup guide has every step.

<p class="mantel-cta-row"><a class="mantel-btn mantel-btn-primary" href="https://github.com/dwooods/mantel/blob/main/docs/setup.md"><i class="fa-brands fa-github" aria-hidden="true"></i> Full setup guide</a></p>

Start by cloning the repo:

```bash
git clone https://github.com/dwooods/mantel.git
```

1. Worker: clone, configure, deploy with Access off, turn on Cloudflare Access, deploy again (`docs/deploy.md`).
2. Skylight sign-in through Mantel's own setup page.
3. Pi kiosk: install the services and the kiosk script, add the Access token, deploy to the Pi (README, `docs/runbook.md`).
4. Photos: NAS share and photo job, or no NAS with cloud backup only (`docs/photo-job.md`).
5. Texts: Google Voice, Email Routing, Gmail filter (`docs/texts.md`).
