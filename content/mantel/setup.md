---
title: "Build your own"
description: "The parts, the printed cradle, the wiring and the accounts it took."
weight: 5
type: mantel
draft: false
date: 2026-12-12
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
toc: false
---

What it takes to build one, in the order you'd do it. This page is the map; every command is in the [full setup guide](https://github.com/dwooods/mantel/blob/main/docs/setup.md). Steps 1 to 8 get you a working calendar. Everything optional waits in Step 9. Want the why behind each piece? See [The big picture](/mantel/under-the-hood/#the-big-picture) on Under the hood. Built for one family, on a Raspberry Pi 5, with an old touchscreen PC as a second one for testing. Nobody else has followed it end to end. How that build went is in [the blog post](/posts/mantel-digital-calendar/).

{{< admonition type="warning" title="Skylight is unofficial" open=true >}}
With Skylight, Mantel reads and writes through a reverse-engineered private API. It can break whenever Skylight changes, and using it may break Skylight's terms. You can also [build it without Skylight](#without-skylight).
{{< /admonition >}}

<nav class="mantel-steps" aria-label="Build steps">
<p class="mantel-steps-title">The build in 10 steps</p>
<ol>
<li><a href="#what-you-need"><span class="n">1</span><span class="t">What you need</span></a></li>
<li><a href="#parts"><span class="n">2</span><span class="t">Parts</span></a></li>
<li><a href="#print-and-assemble"><span class="n">3</span><span class="t">Print and assemble</span></a></li>
<li><a href="#power-and-wiring"><span class="n">4</span><span class="t">Power and wiring</span></a></li>
<li><a href="#accounts"><span class="n">5</span><span class="t">Accounts</span></a></li>
<li><a href="#domain-and-access"><span class="n">6</span><span class="t">The Worker and Access</span></a></li>
<li><a href="#sign-ins"><span class="n">7</span><span class="t">Sign-ins</span></a></li>
<li><a href="#deploy"><span class="n">8</span><span class="t">The Pi or PC</span></a></li>
<li><a href="#optional-features"><span class="n">9</span><span class="t">Optional features</span></a></li>
<li><a href="#check-it-works"><span class="n">10</span><span class="t">Check it works</span></a></li>
</ol>
</nav>

{{< head id="what-you-need" eyebrow="Step 1" title="What you need" >}}

The required rows are the core build. Each optional feature brings its own accounts, and you can add any of them later. Everything plugs in, nothing to solder. You'll also need comfort with a terminal: cloning a repo, editing a config file, deploying to the cloud and the Pi.

| Feature | What it needs | Required? |
| --- | --- | --- |
| Calendar | **Either** a Skylight account (no Skylight device needed; ours has Skylight Plus, and a free account hasn't been tried), **or** Google Calendar with a Google Cloud service account ([without Skylight](#without-skylight)) | Yes, one of them |
| The screen and the phone site | Cloudflare and Cloudflare Zero Trust (both free plans), and GitHub to clone the repo | Yes |
| Your computer, for deploying | Node.js 22.12 or newer and Git. Ours is a Mac; Linux should work the same; Windows is untested (it needs WSL, the Linux layer built into Windows, or Git Bash). The Pi gets its own Node.js, 24 LTS, in [Step 8](#deploy) | Yes |
| Meals | Skylight Plus with Skylight; nothing extra without it | Optional |
| [Ask Mantel](#ask-mantel) | An Anthropic API key, paid by use (under a cent a question in our test) | Optional |
| [Speak](#speak) | Ask Mantel, Cloudflare Workers AI (free at a family's use) and a screen with a microphone, such as a PC | Optional |
| [House guide in a Google Doc](#house-guide-doc) | The same Google Cloud service account and the Docs API. The guide itself needs nothing | Optional |
| [Photos from a NAS](#photos-and-texts) | A Synology NAS | Optional |
| [Photos from the phone app, and an off-site copy](#photos-and-texts) | Cloudflare R2; ours runs on the free tier | Optional |
| [Texts to Mantel](#texts) | A domain on Cloudflare (a yearly registration), Google Voice and Gmail (US only). Voice, Gmail and Email Routing are free | Optional |
| [Address search](#address-search) | A Google Cloud project with the Places API and billing turned on; cap its quotas first | Optional |
| [Nest thermostats](#nest) | A Google Cloud project and Google Device Access (one-time $5 fee) | Optional |
| [Smart Life lights and plugs](#smart-life) | A Tuya developer account (free IoT Core trial, extended by hand every six months) | Optional |
| [Doorbell popup](#ring-doorbell) | A Ring doorbell (no Ring subscription needed) | Optional |
{.wide}

Some things are still fixed to our house: Fahrenheit, a 12-hour clock, US holidays, US phone numbers and a 1920x1080 screen. Read [What you will have to change](https://github.com/dwooods/mantel/blob/main/docs/setup.md#what-you-will-have-to-change) before buying parts.

{{< admonition type="tip" title="Use Ethernet if you can" open=true >}}
The Pi 5's built-in Wi-Fi had slowdowns that only a reboot fixed. Mantel has watchdogs for it, but a cable avoids the problem.
{{< /admonition >}}

{{< head id="parts" eyebrow="Step 2" title="Parts" >}}

There are two ways to run the screen. Pick one:

| | Raspberry Pi 5 and a touchscreen | A touchscreen PC you already have |
| --- | --- | --- |
| Good for | A small, quiet build you put together | Reusing an old all-in-one; nothing to buy or wire |
| Runs | Raspberry Pi OS | Debian 13 Linux, alone or beside Windows. Mantel does not run in Windows |
| Microphone, for [Speak](#speak) | None on ours | Usually built in |
| How long ours has run | Since November, and in the kitchen since December | First run on 28 Dec, then set up again on a new SSD on 1 Jan. It's our test system |

### A touchscreen PC {#touchscreen-pc}

{{< status parts "one PC" >}} Ours is a second system for testing; the Raspberry Pi stays the main one, in the kitchen. It's a 2015 Lenovo all-in-one (IdeaCentre AIO 700-22ISH) with a two-core Pentium, 8 GB of memory, a built-in touchscreen and a new SSD with Debian alone. Before that, it ran beside Windows on the old spinning drive. It runs the same code and the same deploy command as the Pi. Mantel and the browser used about 1.1 GB of memory.

- **Worked on ours:** it starts to the calendar by itself; Sleep turns the backlight fully off and a touch wakes it; photos, timers and sound from the built-in speakers; YouTube, Plex, Spotify, Prime Video and YouTube TV; Speak.
- **Not checked yet:** a power cut, a full night of sleep hours, starting Windows from the menu, and adding a photo by QR code. The doorbell and USB sticks stay on our Pi, so they aren't checked on the PC either.
- **Before you start:** back up first. Debian alone erases the whole disk; Debian beside Windows shrinks the Windows partition. Other PCs may need different drivers. Ours is the only one tried.

Follow [the PC guide](https://github.com/dwooods/mantel/blob/main/docs/linux-pc.md) in place of the Pi's own setup, then skip to [Accounts](#accounts): the parts below, the stand and the wiring are for the Pi.

### Raspberry Pi 5 {#raspberry-pi}

| Part | What it does |
| --- | --- |
| Raspberry Pi 5, 8 GB | The computer. The only size tested; 4 GB is a cautious, untested suggestion (see the [FAQ](/mantel/faq/)) |
| Raspberry Pi Active Cooler | Clip-on heatsink and fan, for a browser that never closes |
| Waveshare PCIe to M.2 HAT+ | Adapter for an NVMe drive, a small fast SSD (optional) |
| Any M.2 2230 NVMe SSD | Storage, ours is 512 GB (optional; microSD is untested) |
| HOWENS 15.6 in IPS touchscreen | 1920x1080, 10-point touch, VESA 75 mount (the standard 75 mm screw pattern on a screen's back), 12 V. Mantel's layout is measured for 1920x1080, or 1080x1920 turned to portrait |
| Mean Well 12 V 5 A power supply | One 60 W supply for everything |
| 5.5 x 2.1 mm DC splitter, 1 female to 2 male | Feeds the screen and the converter |
| UCTRONICS 12 V to 5 V buck converter | 5 V 5 A from its USB-A socket, through a USB-A to USB-C lead to the Pi |
| 3D-printed cradle (PLA+) | Y-shaped VESA stand that holds the screen (in use). Optional; any VESA 75 mount works |
| A VESA 75 mount that turns | Only if you want the screen in portrait; our printed stand holds it in landscape. Optional |
| 3D-printed Pi case (PLA+) | Holds the Pi and the converter; the splitter sits outside. Optional |
| A Synology NAS (ours is a DS918+) | Photo source and backup. Optional; any Synology running DSM 7 with Synology Photos should do |
{.wide}

{{< head id="print-and-assemble" eyebrow="Step 3" title="Print and assemble" >}}

![An exploded render of the hardware: the stand, the Pi case, the Pi 5 and 12 to 5 V converter, the lid and the 15.6 inch touchscreen, with four assembly steps](/images/mantel/mantel-hardware-exploded.jpg "How the stand, case and lid go together.")

{{< status works >}} **The cradle.** A one-piece, Y-shaped VESA stand printed in PLA+ (a common 3D-printing plastic), holding the screen since 25 Nov. It's an open frame: no wood, no enclosure. The 10 Dec revision (v16) moved the VESA holes up 10 mm to match the monitor and added the dovetail rail the Pi case slides onto; it has been reprinted.

{{< status printed "case v23 and lid v22" >}} **The Pi case.** Printed in PLA+, about 154 x 132 x 53 mm. It slides onto the dovetail rail on the cradle's stem and lifts off upward. Inside: the Pi (with its cooler and M.2 board) and the converter, which sits in its own cradle with its power end outside the case. The splitter sits outside too, and the cables exit downward. The lid is one piece, roof and back panel, with no screws: it slides down side grooves, has a finger hole and two roof vents.

![The back of the screen on its printed stand, with the Pi in the open case base: SSD board on top, power converter beside it, ventilation slots in the side walls](/images/mantel/mantel-cradle-open-case.jpg "The printed stand from behind, with the case base open.")

![The screen from behind with the closed white Pi case on the stand's rail](/images/mantel/mantel-pi-case-closed.jpg "The case with its lid on, on the stand's rail.")

**Print files.** Download the STLs: [stand](/files/mantel/mantel-stand.stl), [Pi case](/files/mantel/mantel-pi-case.stl) and [lid](/files/mantel/mantel-pi-case-lid.stl), all printed in PLA+ with no supports. Any VESA 75 mount works instead of the stand.

![A render of the assembled hardware from behind: the Pi case with its lid on the stand's rail, behind the 15.6 inch screen](/images/mantel/mantel-hardware-assembled.jpg "The assembled stand and case, from behind.")

{{< head id="power-and-wiring" eyebrow="Step 4" title="Power and wiring" >}}

{{< status works >}} One 12 V supply, split two ways: one lead to the screen, one to the converter, which feeds the Pi 5 V 5 A through a USB-A to USB-C lead.

{{< admonition type="note" title="Check the Pi's power once" open=true >}}
A plain 5 V converter has no USB-PD, so the Pi 5 may limit USB current and warn about the supply. Once it runs, check that `vcgencmd get_throttled` reads `0x0`.
{{< /admonition >}}

![Power: wall plug to a 12 V 5 A supply, a 5.5 x 2.1 mm splitter, then 12 V to the screen and to a 12 V to 5 V 5 A converter that feeds the Pi 5 through a USB-A to USB-C lead](/images/mantel/power-wiring.svg)

{{< head id="accounts" eyebrow="Step 5" title="Accounts" >}}

The core build needs three: GitHub, to clone the repo, Cloudflare, and one place for your events: Skylight or Google Calendar.

**Cloudflare.** The Worker, its storage, and Access for sign-in. You set it up in the next step.

**Skylight.** Signed in once through Mantel's own setup page, never by pasting a token anywhere. The same client also powers Duet, Claude's AI assistant: see [one Skylight integration, used two ways](/mantel/under-the-hood/#one-skylight-integration-used-two-ways).

### Without Skylight {#without-skylight}

{{< status built "tested against a stand-in for Google; no real home has run it yet" >}} `npm run setup` asks "Do you have Skylight?" and writes the settings for your answer.

| | With Skylight | Without Skylight |
| --- | --- | --- |
| Events | Skylight | Google Calendar |
| Repeating events | Added in Mantel or the phone app | Shown, but added and changed in Google Calendar |
| Meals | Skylight Plus | Kept in Mantel only, with no other copy |
| People | From Skylight | The names you type in setup |
| Chores and subscribed calendars | From Skylight | Not available |
| What you need | An account and its frame ID | A Google Cloud service account, and each calendar shared with it |
{.wide}

{{< admonition type="warning" title="One Skylight sign-in per app" open=true >}}
Never copy a Skylight token from another app. Refresh tokens work once, so the first app to refresh signs the other out.
{{< /admonition >}}

The accounts for optional features are with each feature in Step 9: [photos and the NAS](#photos-and-texts), [texts](#texts), [address search](#address-search), [Nest](#nest), [Smart Life](#smart-life), [Ring](#ring-doorbell), and [Ask Mantel](#ask-mantel) with [Speak](#speak).

{{< head id="domain-and-access" eyebrow="Step 6" title="Deploy the Worker, turn on Access" >}}

{{< status mysetup >}} Only ever run by me, for one household. Steps 6 to 8 link to the guide for every command.

This step runs on your computer, with Node.js 22.12 or newer. The Worker runs on its `workers.dev` address with
Cloudflare Access switched on for that route, and that's all Mantel needs; you don't have to buy a domain. Every host
name, address and id below is a placeholder: `mantel-worker.your-subdomain.workers.dev`, `example.com`,
`your_team.cloudflareaccess.com`.

![Cloudflare setup: the Worker on workers.dev behind an Access application with Family and Pi display policies, and a domain used only for Email Routing](/images/mantel/mantel-domain-dns-access.svg)

The domain and Email Routing in the diagram are only for [texts](#texts), and the Google client is only for [Nest](#nest).

1. **Get the code:**

   ```bash
   git clone https://github.com/dwooods/mantel.git
   cd mantel
   npm ci
   ```

2. **Make your config.** Sign Wrangler (Cloudflare's command-line tool) in, then run `npm run setup`. It asks
   whether you have Skylight, your time zone, and then your Skylight frame ID, or your family's names and Google
   Calendar ID. It writes `wrangler.local.jsonc`, which git ignores, and lists your next steps. It never asks for a
   password or a key.
3. **Deploy the Worker** to `mantel-worker.your-subdomain.workers.dev`. With Access not yet configured, it refuses
   everything, which is the point.
4. **Turn on Access for the `workers.dev` route** and add a **Family** policy: an email list, signing in with a
   one-time code (then a passkey). Copy the application's audience tag and the team domain into the config
   and deploy again.
5. **Make a service token for the Pi** and add a **Service Auth** policy to the same Access application, not a second
   application. Cloudflare recommends strict service token mode, so a bad token gets a 401 instead of a login page.
   Put the token's Client ID in `DISPLAY_CLIENT_ID` and deploy once more. Without it, the screen can't add events and
   Manage never shows it as green. Save the Client Secret for the Pi; Cloudflare shows it once.

[Guide, step 4](https://github.com/dwooods/mantel/blob/main/docs/setup.md#4-the-worker-cloudflare) has the commands. An excerpt of the config with Skylight, placeholders and all:

```jsonc
"vars": {
  "SKYLIGHT_FRAME_ID": "your_frame_id",
  "SKYLIGHT_TIMEZONE": "America/Chicago",
  "ACCESS_TEAM_DOMAIN": "your_team.cloudflareaccess.com",
  "ACCESS_AUD": "your_access_audience_tag",
  "DISPLAY_CLIENT_ID": "your_display_client_id",
  "WRITE_BACKEND": "skylight"
}
```

Until the Access values are real, the Worker refuses every request. That's your first check that it's locked down.

{{< head id="sign-ins" eyebrow="Step 7" title="Sign-ins" >}}

Do this before the Pi or PC. Its first deploy ends with a check that reads your calendar, and it fails until Skylight or Google Calendar is connected.

1. **With Skylight:** find your frame ID, put it in the config and deploy, then sign the Worker in from `/app/setup/skylight` in a desktop browser. Pick a default calendar on the same page. Check: `/app/week` shows `sources.skylight` as `ok`. [Guide, with Skylight](https://github.com/dwooods/mantel/blob/main/docs/setup.md#with-skylight).
2. **Without Skylight:** make a Google service account, share each calendar with its address, and save its key in the Worker. Check: Google Calendar is green on `/app/setup`. [Guide, without Skylight](https://github.com/dwooods/mantel/blob/main/docs/setup.md#without-skylight-google-calendar).
3. **Family:** add each person's email to the Zero Trust list. [Guide, step 6](https://github.com/dwooods/mantel/blob/main/docs/setup.md#6-who-can-sign-in).

{{< head id="deploy" eyebrow="Step 8" title="The Pi or PC" >}}

On a PC, follow [the PC guide, with or without Windows](https://github.com/dwooods/mantel/blob/main/docs/linux-pc.md) instead of step 1, and ship it with `MANTEL_PI_HOST=wallpc npm run deploy:pi`, where `wallpc` is the name you gave the PC.

1. **Set up the Pi:** flash Raspberry Pi OS (64-bit) with desktop, the Debian 13 release with the labwc desktop; turn on desktop autologin; install Node.js 24 LTS from NodeSource (the Pi's version, separate from the one on your computer); then the services, the kiosk and the Access token. [Guide, step 7](https://github.com/dwooods/mantel/blob/main/docs/setup.md#7-the-pi).
2. **Ship it:** `npm run deploy:pi` from your computer builds, copies, restarts and runs a smoke check.

{{< admonition type="success" title="Your core build is done when" open=true >}}
- The screen shows this week.
- A test event you add on the screen reaches Skylight or Google Calendar.
- Your phone's Manage page shows the screen as green.

Want only the calendar? Skip Step 9, but do [lock down the Pi](#lock-down-the-pi) before you start using it.
{{< /admonition >}}

{{< head id="optional-features" eyebrow="Step 9" title="Optional features" >}}

Add these in any order, whenever you like. Turn off what you skip in Settings > Display. The commands for all of them are in the [guide's optional features](https://github.com/dwooods/mantel/blob/main/docs/setup.md#9-optional-features).

### Ask Mantel {#ask-mantel}

An API key from the [Claude Console](https://platform.claude.com/), saved in the Worker. You pay Anthropic by use: our test questions cost under a cent each. Mantel stops at 20 questions a person and 40 a household a day, and at $40 a month. Set a lower spend limit in the Console too.

```bash
npx wrangler secret put ANTHROPIC_API_KEY -c wrangler.local.jsonc
```

Then, in the phone app, tap the profile icon in the upper right corner, then **Ask Mantel**, and pick who can use it. Nobody can until you do. Anthropic has extra rules for people under 18, so we kept it to adults. [What is sent](/mantel/how-the-features-work/#ask-mantel-and-speak).

### Speak {#speak}

Set up Ask Mantel first. Speak needs a screen with a microphone, so it's for a PC; our Pi has none. Check that your config has the `"ai"` line, deploy the Worker, then let the kitchen browser use the microphone. Cloudflare's free daily allowance covers far more than a family says. The off switch is on the same **Ask Mantel** page in the phone app. [Guide, Speak](https://github.com/dwooods/mantel/blob/main/docs/runbook.md#speak-set-up).

### House guide in a Google Doc {#house-guide-doc}

The house guide works with no setup: in the phone app, Family, then House guide. To edit it on a computer or share it with a sitter, link one Google Doc. Turn on the Google Docs API, share a blank document with your service account as an Editor, and paste its link on the phone. Mantel looks at it every two minutes. Share it with a sitter by name as a Viewer, not with "Anyone with the link", because your contacts are in it. [Guide, the house guide Doc](https://github.com/dwooods/mantel/blob/main/docs/setup.md#the-house-guide-as-a-google-doc).

### Photos {#photos-and-texts}

Photos come from the phone app, a QR code on the home Wi-Fi, USB sticks or a NAS. The phone app needs an R2 bucket, which also holds an off-site copy. An hourly job on the Pi brings in the NAS photos and sends the backup copies. [Guide, photos](https://github.com/dwooods/mantel/blob/main/docs/setup.md#75-photos).

**With a Synology NAS.** A Mantel folder in Synology Photos, an hourly mirror, a backup share and a share for delete requests. Without a NAS, you lose the hourly feed from the family's photo library and the backup copy on the NAS. How ours is set up:

- **Upload:** phones add photos with the Synology Photos app to one Shared Space folder for Mantel. Each uploader can
  reach only that folder.
- **Copy:** a Task Scheduler job runs hourly, copies only images into a separate mirror share with `rsync --delete`
  (so a photo removed in the app leaves the screen), then resets the files' permissions. Without that reset, Synology
  gave each copied file an admin-only ACL and Mantel's account could list the photos but not open them.
- **Read:** the Pi mounts the mirror over SMB as a dedicated account with read-only access to that one share and SMB
  only. The Pi's photo job runs 15 minutes after the copy, resizes each photo to 1920 px, strips its metadata, and
  never deletes anything when the share looks empty or unmounted.
- **Delete from the screen:** the Pi writes a list of photos deleted on the screen to a requests share; a root-only script
  on the NAS deletes those originals at the next copy. The Pi never gets write access to the photo library itself.
- **Full-size photos (optional):** a second root-only script in the same hourly task files photos added on phones into
  `Mantel/Added on phones`. It uses the requests share, so the Pi still has no write access to the library. It switches on
  by itself once the script has run, and off again if the script hasn't run for three days. Check it after a DSM update,
  which may remove scripts outside the shared folders. [Guide, full-size photos](https://github.com/dwooods/mantel/blob/main/docs/photo-job.md#full-size-photos-2026-12-23).
- **Backup:** photos added on the screen from phones or USB are copied, add-only, to a backup share with the Recycle Bin
  on.

**Moving from Skylight.**

- **Bring your Skylight photos (optional):** run this once, with the Skylight sign-in from [Step 7](#sign-ins). We pointed `--out` at our NAS album. Without a NAS, point it at any folder and copy the files onto a USB stick. Run it again later and it fetches only the new ones. [Guide, Skylight photos](https://github.com/dwooods/mantel/blob/main/docs/setup.md#bring-your-existing-skylight-photos-optional).

  ```bash
  npx -y @davidwoods/skylight-mcp photos export --out /path/to/your/nas/photos
  ```

- **You get display copies:** Skylight keeps resized copies (around 1200×1600), not your camera's originals. They look fine on the screen; keep the originals on your phones.
- **Mantel never reads Skylight's photos:** each Skylight photo link is signed for one file and expires within about a week, so after the export your NAS is the only photo source. On Windows with OneDrive backing up Pictures, always pass `--out`.

### Texts to Mantel {#texts}

A Google Voice number that forwards texts to email, and a Gmail filter that sends them on to an address on your domain. Buy the domain on Cloudflare Registrar and turn on **Email Routing**, which adds the MX and SPF records. A `mantel@example.com` address first forwards to Gmail to catch Gmail's confirmation code, then is switched to **Send to a Worker**. [Guide, texts](https://github.com/dwooods/mantel/blob/main/docs/texts.md).

### Address search {#address-search}

The Places API turned on in Google Cloud, so typing an event's location suggests real addresses. [Guide, address search](https://github.com/dwooods/mantel/blob/main/docs/setup.md#address-search-places).

{{< admonition type="warning" title="Places can charge you by usage" open=true >}}
Use its own Cloud project, restrict the key, cap the quotas and set a budget alert before you add the key.
{{< /admonition >}}

### Nest thermostats {#nest}

A Device Access project (a one-time $5 registration fee, not a subscription), a Google Cloud project with the Smart Device Management API on, and a sign-in client for the Worker. [Why it works this way](/mantel/how-the-features-work/#nest-thermostats).

Use a Personal-type Google client, because a Testing one signs you out every 7 days. Add the Worker's address as the client's redirect URI (`/app/setup/home/nest/done`), then paste the keys on the setup page, `/app/setup/home`, and connect. [Guide, home control](https://github.com/dwooods/mantel/blob/main/docs/runbook.md#home-control-set-up-thermostats-and-lights).

### Smart Life lights and plugs {#smart-life}

A Tuya Cloud project linked to the Smart Life account, so the lights already in the app show up. Paste its keys on the same setup page, `/app/setup/home`. [Why it works this way](/mantel/how-the-features-work/#smart-life-lights-and-plugs).

Tuya's free IoT Core plan is a trial you extend by hand every six months. Tuya reviews each extension (ours took up to 4 days), so apply weeks before it ends. Mantel shows a yellow warning a week ahead, and can notify your phone two weeks ahead.

{{< admonition type="tip" title="Extend Tuya's trial early" open=true >}}
The free IoT Core plan ends on its date unless you extend it. On platform.tuya.com go to Cloud > Cloud Services > IoT Core > My Subscriptions > Extend Trial Period, and choose 6 Months, Individual Developer and Less than 50 devices, with a short overview saying it's for personal home use. The request sits at "being reviewed" until Tuya approves it, so do it weeks before the end date, then save the new date on Manage > Home. [Full steps](https://github.com/dwooods/mantel/blob/main/docs/runbook.md#home-control-set-up-thermostats-and-lights).
{{< /admonition >}}

### Ring doorbell {#ring-doorbell}

A Chromium window on the Pi signed in to ring.com, with Web Push Notifications turned on (Control Center > Notification Preferences > Web Push Notifications), Ring on and Motion off for the doorbell. [Why it works this way](/mantel/how-the-features-work/#the-doorbell).

### An easier address for the phone app {#phone-address}

Give the phone app its own address, such as `mantel.example.com`, on a domain whose DNS is on Cloudflare. Add it to the existing Access application as a second public hostname first, then add it to the Worker as a custom domain, so the address is never up without a sign-in in front of it. Don't make a second application: the Worker would refuse its sign-ins. The `workers.dev` address keeps working, and each phone signs in once on the new one. [Guide, your own address](https://github.com/dwooods/mantel/blob/main/docs/deploy.md#7-your-own-address-for-the-phone-app-optional).

### Portrait {#portrait}

A mount that turns, and the window-rule install (`labwc-install.sh`) from [the guide's Pi step](https://github.com/dwooods/mantel/blob/main/docs/setup.md#7-the-pi), once. Then turn the screen and pick Top left or Top right in Settings > Display > "Which way the screen stands". The touch turns with it. [Runbook, turning the screen to portrait](https://github.com/dwooods/mantel/blob/main/docs/runbook.md#turning-the-screen-to-portrait).

{{< head id="check-it-works" eyebrow="Step 10" title="Check it works" >}}

- `npm run deploy:pi` ends with `smoke: passed`.
- The screen shows this week from Skylight or Google Calendar, with dinner on each day if you use meals.
- Add a test event from the screen's + button, see it in the Skylight app or Google Calendar, then delete it from the screen.
- Leave the screen alone for 5 minutes (the default; change it in Settings > Display > Screensaver): the slideshow starts, if you use photos.
- On a phone, Manage shows the screen as green.

### Lock down the Pi {#lock-down-the-pi}

Before you start using it:

1. Turn on two-factor for your Raspberry Pi ID if you use Raspberry Pi Connect.
2. Check that your router has no port forwards to the Pi and that UPnP is off.
3. Install unattended-upgrades and add the Raspberry Pi archive, which is where Chromium comes from. Hold back the kernel, firmware and Mesa if a bad update would leave your screen dark.
4. Turn off anything you didn't set up for Mantel, such as remote desktop (xrdp) and rpcbind, and file sharing (Samba) if you don't use it.
5. Use ssh keys only, and turn password login off.
6. Use Mantel-only accounts for Ring and for any Google or streaming sign-in on the Pi.
7. Give the NAS account SMB access only, with no DSM or app access, so its password is useless from outside.
8. Use Node.js 24 LTS on the Pi, not 20.

When something isn't right, [what the screen shows when things fail](/mantel/when-something-breaks/) says what each state means and what fixes it.

<p class="mantel-cta-row"><a class="mantel-btn mantel-btn-primary" href="https://github.com/dwooods/mantel/blob/main/docs/setup.md"><i class="fa-brands fa-github" aria-hidden="true"></i> Full setup guide</a></p>
