---
title: "Under the hood"
description: "How the pieces fit: the wall, the phone, the cloud worker and the services behind them."
weight: 6
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

How the pieces fit: what lives at home, what runs in the cloud, which outside services it talks to, and how each feature flows through them. The accounts behind all this are on [Hardware and setup](/mantel/setup/#accounts-and-setup-it-took).

## The big picture

![Mantel architecture: the wall, NAS and phones at home; Access, the Worker, Durable Objects and Email Routing on Cloudflare; Skylight, Google, Nest, Tuya and the weather services outside](/images/mantel/architecture.svg)

**At home.** The wall is a Raspberry Pi 5 and a 15.6 in touchscreen. Chromium in kiosk mode shows the page; a small Node.js server serves it, keeps the photos, reads the weather and asks the cloud for the calendar every five minutes. It holds no Skylight or Google sign-in, only a revocable Cloudflare token. The Synology NAS (optional) is where family photos start, plus a backup share and a small share for delete requests. Phones on the home Wi-Fi send photos straight to the wall by QR code.

**Cloudflare.** Access guards every page: family sign in with an emailed code, then a passkey, and the wall uses a service token. The Worker runs the phone website under /app/, every calendar and meal write, smart-home taps, and the inbox for texts. Durable Objects keep one locked box per kind of secret: SkylightSession, GoogleSession, HomeSession, TextsBox. R2 keeps an off-site copy of uploaded photos, and Email Routing hands forwarded texts to the Worker.

**Outside services.** Skylight is where events and meals live, reached through [@davidwoods/skylight-mcp](https://github.com/dwooods/skylight-mcp); Skylight syncs on to Google Calendar. That package is the one Skylight integration, used two ways: as an MCP server for Duet, Claude's AI assistant, which [plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/), and as a library inside Mantel's code. Google also provides Places (address search), Voice and Gmail (texts) and Nest Device Access (thermostats). Tuya / Smart Life runs the lights and plugs. Open-Meteo and the National Weather Service provide the forecast, air quality and alerts, read by the Pi directly.

## How each feature flows

One row per flow, left to right. <span class="mantel-key"><span style="background:#eef6ee">at home</span><span style="background:#fdf1e3">Cloudflare</span><span style="background:#eaf2fb">outside service</span><span style="background:#f4f4f4">a person</span></span>

### Adding an event

{{< status works >}} Every calendar and meal write works this way, from the wall or a phone.

{{< flow steps="person:Fill in the form|cloud:Preview: the Worker asks the library what it would do and shows exactly that|person:Tap Add it|cloud:Re-check for duplicates and changes|outside:Write to Skylight, then read it back|outside:Skylight syncs it to Google Calendar" >}}

### A text becomes a sticky note

{{< status works >}} About 30 seconds from send to wall.

{{< flow steps="person:Family member texts the number|outside:Google Voice forwards it to email|outside:Gmail filter forwards it on|cloud:Cloudflare Email Routing (own domain)|cloud:Worker checks the sender is allowed|cloud:Stored in TextsBox|home:The wall reads it|home:Note drops onto today" >}}

### Photos from the NAS

{{< status works >}} The NAS is off at night, so the mirror runs 7:30 AM to 10:30 PM.

{{< flow steps="home:Mantel folder in Synology Photos|home:NAS mirrors it hourly to a read-only share|home:Pi job copies, resizes, strips location data|home:Shows on the wall, even offline" >}}

### Photos from a phone or USB stick

{{< status works >}} Home Wi-Fi only, no sign-in, by design.

{{< flow steps="person:Scan the QR code on the wall|home:Phone uploads to the Pi|home:Shows on the wall within a minute|home:Hourly add-only backup to the NAS|cloud:and to R2 through the Worker" >}}

### Deleting a NAS photo from the wall

{{< status works >}} The NAS deletes the original only if it is still the same file.

{{< flow steps="person:Long press, confirm|home:Pi hides it at once|home:Pi leaves a delete request on a small share|home:NAS script checks and deletes the original|home:Pi forgets the hidden name" >}}

### Thermostats and lights

{{< status works >}} One tap, no preview: these are not calendar writes.

{{< flow steps="person:Tap on the wall or phone|cloud:Worker|cloud:HomeSession|outside:Nest or Tuya" >}}

### Sleep and wake

{{< status works >}} Off means off: the monitor really goes to standby.

{{< flow steps="home:Sleep hours start|home:Screen service powers HDMI off|home:Monitor goes to standby|person:A touch powers it back on|home:A watchdog restarts the browser if the page stops checking in" >}}

### The wall reports its own health

{{< status works >}} {{< status unproven "the amber warning" >}} A check from the cloud can't see the house's own link, so the wall measures itself. Amber "Having trouble" means a call took over 5 seconds or some failed; red means half are failing or no report for 3 minutes. The story is in [Build story](/mantel/story/#green-tiles-on-a-sick-wall).

{{< flow steps="home:Wall times every call to the last byte|home:Reports every minute|cloud:Worker|person:Manage tiles on the phone: green, amber “Having trouble”, or red" >}}

![The phone's Wall tile in its three states: green, amber "Having trouble" and red](/images/mantel/phone-manage-three-states.jpg "From demo mode. Amber and red were faked with made-up health reports; amber hasn't appeared on the real wall yet.")

### Slow Wi-Fi fixes itself

{{< status unproven >}} Acting since 8 Dec; not yet proven on a real stall. The story is in [Build story](/mantel/story/#the-film-that-broke-only-when-someone-watched-remotely).

{{< flow steps="home:Test download every 15 minutes|home:Slow for 9 minutes while the internet is reachable|home:Reload the Wi-Fi driver|home:Reboot only if that didn't help (capped daily)" >}}

## When something is down

Without the internet, photos and the last good calendar (up to six hours old) keep showing on the wall, under a banner that says when it was last fetched. If only Skylight fails, the banner says some events couldn't be read, and the Skylight tile on the phone's Manage page turns red. Any change needs the internet, and calendar and meal changes also need Skylight.

## Systems used

| System | What Mantel uses it for |
| --- | --- |
| Raspberry Pi OS, Chromium, Node.js | The wall: kiosk browser and the small local server. |
| Cloudflare Workers | The phone website and every write. |
| Cloudflare Durable Objects | One home per secret, so a sign-in never leaves its box. |
| Cloudflare Access | Family sign-in and the wall's service token. |
| Cloudflare Email Routing | Receives forwarded texts on the family domain. |
| Cloudflare R2 | Off-site copy of uploaded photos. |
| Skylight + skylight-mcp | Events and meals; the library is the only way in. |
| Google Calendar | Gets events through Skylight's own sync. |
| Google Voice + Gmail | The number family text, and the forward to email. |
| Google Places | Address search when adding an event. |
| Google Nest Device Access | Thermostats. |
| Tuya / Smart Life | Lights and plugs. |
| Synology NAS | Photo source and backup (optional). |
| Open-Meteo, National Weather Service | Weather and alerts. |

## Repos

- [github.com/dwooods/mantel](https://github.com/dwooods/mantel): the wall, the Pi server, the Worker and the deploy scripts (MIT).
- [github.com/dwooods/skylight-mcp](https://github.com/dwooods/skylight-mcp): the reverse-engineered Skylight client Mantel uses, published on npm as @davidwoods/skylight-mcp.
