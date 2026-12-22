---
title: "Build your own"
description: "The parts, the printed cradle, the wiring and the accounts it took."
weight: 5
type: mantel
draft: false
date: 2026-12-12
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

What it takes to build one, in the order you'd do it. This page is the map; every command is in the full setup guide. Want the why behind each piece? See [How it all fits together](/mantel/under-the-hood/#how-it-all-fits-together) on Under the hood. Built once, for one family; nobody else has followed it end to end. How that build went is in [the blog post](/posts/mantel-digital-calendar/).

{{< admonition type="warning" title="Skylight is unofficial" open=true >}}
Mantel reads and writes Skylight through a reverse-engineered private API. It can break whenever Skylight changes, and using it may break Skylight's terms.
{{< /admonition >}}

<nav class="mantel-steps" aria-label="Build steps">
<p class="mantel-steps-title">The build in 10 steps</p>
<ol>
<li><a href="#what-you-need"><span class="n">1</span><span class="t">What you need</span></a></li>
<li><a href="#parts"><span class="n">2</span><span class="t">Parts</span></a></li>
<li><a href="#print-and-assemble"><span class="n">3</span><span class="t">Print and assemble</span></a></li>
<li><a href="#power-and-wiring"><span class="n">4</span><span class="t">Power and wiring</span></a></li>
<li><a href="#accounts"><span class="n">5</span><span class="t">Accounts</span></a></li>
<li><a href="#domain-and-access"><span class="n">6</span><span class="t">Domain and Access</span></a></li>
<li><a href="#deploy"><span class="n">7</span><span class="t">Worker, then Pi</span></a></li>
<li><a href="#sign-ins"><span class="n">8</span><span class="t">Sign-ins</span></a></li>
<li><a href="#photos-and-texts"><span class="n">9</span><span class="t">Photos, texts and portrait <em>Optional</em></span></a></li>
<li><a href="#check-it-works"><span class="n">10</span><span class="t">Check it works</span></a></li>
</ol>
</nav>

{{< head id="what-you-need" eyebrow="Step 1" title="What you need" >}}

Pick the features first; each one brings its own accounts. Everything plugs in, nothing to solder. You'll also need comfort with a terminal: cloning a repo, editing a config file, deploying to the cloud and the Pi.

| Feature | What it needs | Required? |
| --- | --- | --- |
| Calendar and meals | A Skylight account (no Skylight device needed). The calendar is free; meals need Skylight Plus | Yes |
| The screen and the phone site | Cloudflare and Cloudflare Zero Trust (both free plans), and GitHub to clone the repo | Yes |
| Deploying | A computer with Node.js 22.12 or newer and Git. Ours is a Mac; Linux should work the same; Windows is untested (it needs WSL, the Linux layer built into Windows, or Git Bash) | Yes |
| Texts to Mantel | A domain on Cloudflare (a yearly registration), Google Voice and Gmail (US only). Voice, Gmail and Email Routing are free | Optional |
| Address search | A Google Cloud project with the Places API and billing turned on; cap its quotas first | Optional |
| Nest thermostats | A Google Cloud project and Google Device Access (one-time $5 fee) | Optional |
| Smart Life lights and plugs | A Tuya developer account (free IoT Core trial, extended by hand every six months) | Optional |
| Photos from a NAS | A Synology NAS | Optional |
| Off-site photo copy | Cloudflare R2; ours runs on the free tier | Optional |
| Doorbell popup | A Ring doorbell (no Ring subscription needed) | Optional |
{.wide}

Some things are still fixed to our house: Fahrenheit, a 12-hour clock, US holidays, US phone numbers and a 1920x1080 screen. Read [What you will have to change](https://github.com/dwooods/mantel/blob/main/docs/setup.md#what-you-will-have-to-change) before buying parts.

{{< admonition type="tip" title="Use Ethernet if you can" open=true >}}
The Pi 5's built-in Wi-Fi had slowdowns that only a reboot fixed. Mantel has watchdogs for it, but a cable avoids the problem.
{{< /admonition >}}

{{< head id="parts" eyebrow="Step 2" title="Parts" >}}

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

{{< head id="accounts" eyebrow="Step 5" title="Accounts and the gotchas" >}}

The parts nobody sees. Two that are easy to miss: use a Personal-type Google client for Nest, because a Testing one signs you out every 7 days. And Tuya's free IoT Core plan is a trial you extend by hand every six months. Tuya reviews each extension, so apply weeks before it ends; Mantel's two-week warning may not leave enough time.

**Google, for the Nest thermostats.** A Device Access project (a one-time $5 registration fee, not a subscription), a Google Cloud project with the Smart Device Management API on, and a sign-in client for the Worker. [Why it works this way](/mantel/under-the-hood/#nest-thermostats).

**Google, for address search.** The Places API turned on in Google Cloud, so typing an event's location suggests real addresses.

{{< admonition type="warning" title="Places can bill" open=true >}}
It's the one part of Mantel that can cost money. Use its own Cloud project, restrict the key, cap the quotas and set a budget alert before you add the key.
{{< /admonition >}}

**Tuya, for the Smart Life lights.** A Tuya Cloud project linked to the Smart Life account, so the lights already in the app show up. [Why it works this way](/mantel/under-the-hood/#smart-life-lights-and-plugs).

{{< admonition type="tip" title="Extend Tuya's trial early" open=true >}}
The free IoT Core plan ends on its date unless you extend it. On platform.tuya.com go to Cloud > Cloud Services > IoT Core > My Subscriptions > Extend Trial Period, and choose 6 Months, Individual Developer and Less than 50 devices, with a short overview saying it's for personal home use. The request sits at "being reviewed" until Tuya approves it, so do it weeks before the end date, then save the new date on Manage > Home. [Full steps](https://github.com/dwooods/mantel/blob/main/docs/runbook.md#home-control-set-up-thermostats-and-lights).
{{< /admonition >}}

**Ring, for the doorbell.** A Chromium window on the Pi signed in to ring.com, with Web Push Notifications turned on (Control Center > Notification Preferences > Web Push Notifications), Ring on and Motion off for the doorbell. [Why it works this way](/mantel/under-the-hood/#the-doorbell).

**Google Voice and Gmail, for texts.** A Voice number that forwards texts to email, and a Gmail filter that sends them on to an address on your domain.

**Cloudflare.** Access for sign-in and the Worker and its storage; a domain with Email Routing if you want texts, and an R2 bucket for the off-site photo copy. Step by step in the next section.

**Skylight.** Signed in once through Mantel's own setup page, never by pasting a token anywhere. The same client also powers Duet, Claude's AI assistant: see [one Skylight integration, used two ways](/mantel/under-the-hood/#one-skylight-integration-used-two-ways).

{{< admonition type="warning" title="One Skylight sign-in per app" open=true >}}
Never copy a Skylight token from another app. Refresh tokens work once, so the first app to refresh signs the other out.
{{< /admonition >}}

**Synology NAS (optional).** A Mantel folder in Synology Photos, an hourly mirror, a backup share and a share for delete requests. Without a NAS, photos come from phones on the home Wi-Fi and USB sticks, with the off-site copy in R2. You lose the hourly feed from the family's photo library and the backup copy on the NAS. How ours is set up:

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
- **Backup:** photos added on the screen from phones or USB are copied, add-only, to a backup share with the Recycle Bin
  on.

{{< head id="domain-and-access" eyebrow="Step 6" title="Domain, DNS and Access" >}}

Every host name, address and id below is a placeholder: `mantel-worker.your-subdomain.workers.dev`, `example.com`,
`your_team.cloudflareaccess.com`.

The Worker runs on its `workers.dev` address with Cloudflare Access switched on for that route, and that's all Mantel
needs. A domain on Cloudflare is optional and adds two things: texts to Mantel, which need Cloudflare Email Routing, and
an easier address for the phone app.

![Cloudflare setup: the Worker on workers.dev behind an Access application with Family and Pi display policies, and a domain used only for Email Routing](/images/mantel/mantel-domain-dns-access.svg)

The diagram shows `workers.dev` only. An address of your own (step 6) is a second host name on the same Access application.

What to set up, in order (steps 4 to 6 are optional):

1. **Deploy the Worker** to `mantel-worker.your-subdomain.workers.dev`. With Access not yet configured, it refuses
   everything, which is the point.
2. **Turn on Access for the `workers.dev` route** and add a **Family** policy: an email list, signing in with a
   one-time code (then a passkey). Copy the application's audience tag and the team domain into the Worker's config
   and deploy again.
3. **Make a service token for the Pi** and add a **Service Auth** policy to the same Access application, not a second
   application. Cloudflare recommends strict service token mode, so a bad token gets a 401 instead of a login page.
4. **For texts, buy a domain on Cloudflare Registrar** and turn on **Email Routing**,
   which adds the MX and SPF records. A `mantel@example.com` address first forwards to Gmail to catch Gmail's
   confirmation code, then is switched to **Send to a Worker**.
5. **Add the Worker's address as the Google OAuth redirect** for Nest (`/app/setup/home/nest/done`).
6. **Give the phone app its own address (optional)**, such as `mantel.example.com`, on a domain whose DNS is on
   Cloudflare. Add it to the existing Access application as a second public hostname first, then add it to the Worker as
   a custom domain, so the address is never up without a sign-in in front of it. Don't make a second application: the
   Worker would refuse its sign-ins. The `workers.dev` address keeps working, and each phone signs in once on the new
   one. [Guide, your own address](https://github.com/dwooods/mantel/blob/main/docs/deploy.md#7-your-own-address-for-the-phone-app-optional).

Where the values go: your own copy of the config, `wrangler.local.jsonc`, which git ignores. An excerpt of the template, placeholders and all:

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

{{< head id="deploy" eyebrow="Step 7" title="Deploy the Worker, then the Pi" >}}

{{< status mysetup >}} Only ever run by me, for one household. Each step links to the guide.

```bash
git clone https://github.com/dwooods/mantel.git
```

1. **The Worker:** sign Wrangler (Cloudflare's command-line tool) in, make your config, deploy with Access off, turn Access on, deploy again, then add the Pi's service token. [Guide, step 4](https://github.com/dwooods/mantel/blob/main/docs/setup.md#4-the-worker-cloudflare).
2. **The Pi:** flash Raspberry Pi OS (64-bit) with desktop, the Debian 13 release with the labwc desktop; turn on desktop autologin; install Node 24 LTS from NodeSource; then the services, the kiosk and the Access token. [Guide, step 7](https://github.com/dwooods/mantel/blob/main/docs/setup.md#7-the-pi).
3. **Ship it:** `npm run deploy:pi` from your computer builds, copies, restarts and runs a smoke check.

{{< head id="sign-ins" eyebrow="Step 8" title="Sign-ins" >}}

1. **Skylight:** find your frame ID, put it in the config, then sign the Worker in from `/app/setup/skylight` in a desktop browser. Check: `/app/week` shows `sources.skylight` as `ok`. [Guide, step 5](https://github.com/dwooods/mantel/blob/main/docs/setup.md#5-skylight).
2. **Family:** add each person's email to the Zero Trust list. [Guide, step 6](https://github.com/dwooods/mantel/blob/main/docs/setup.md#6-who-can-sign-in).
3. **Nest and Smart Life:** add the `HOME` Durable Object binding and the `v3` migration to `wrangler.local.jsonc` and deploy, then paste the keys on the setup page, `/app/setup/home`, and connect. [Guide, optional features](https://github.com/dwooods/mantel/blob/main/docs/setup.md#9-optional-features).

{{< head id="photos-and-texts" eyebrow="Step 9, optional" title="Photos, texts and portrait" >}}

Turn off what you skip in Settings > Display.

- **Photos:** a NAS share and the hourly photo job, or no NAS with phone and USB uploads plus the cloud copy. [Guide, photos](https://github.com/dwooods/mantel/blob/main/docs/setup.md#75-photos).
- **Bring your Skylight photos (optional):** run this once, with the Skylight sign-in from [Step 8](#sign-ins). We pointed `--out` at our NAS album. Without a NAS, point it at any folder and copy the files onto a USB stick. Run it again later and it fetches only the new ones. [Guide, Skylight photos](https://github.com/dwooods/mantel/blob/main/docs/setup.md#bring-your-existing-skylight-photos-optional).

  ```bash
  npx -y @davidwoods/skylight-mcp photos export --out /path/to/your/nas/photos
  ```

- **You get display copies:** Skylight keeps resized copies (around 1200×1600), not your camera's originals. They look fine on the screen; keep the originals on your phones.
- **Mantel never reads Skylight's photos:** each Skylight photo link is signed for one file and expires within about a week, so after the export your NAS is the only photo source. On Windows with OneDrive backing up Pictures, always pass `--out`.
- **Texts:** Google Voice, Email Routing and a Gmail filter. [Guide, optional features](https://github.com/dwooods/mantel/blob/main/docs/setup.md#9-optional-features).
- **Portrait:** a mount that turns, and the window-rule install (`labwc-install.sh`) from [the guide's Pi step](https://github.com/dwooods/mantel/blob/main/docs/setup.md#7-the-pi), once. Then turn the screen and pick Top left or Top right in Settings > Display > "Which way the screen stands". The touch turns with it. [Runbook, turning the screen to portrait](https://github.com/dwooods/mantel/blob/main/docs/runbook.md#turning-the-screen-to-portrait).

{{< head id="check-it-works" eyebrow="Step 10" title="Check it works" >}}

- `npm run deploy:pi` ends with `smoke: passed`.
- The screen shows this week from Skylight, with dinner on each day.
- Add a test event from the screen's + button, see it in the Skylight app, then delete it from the screen.
- Leave the screen alone for 5 minutes (the default; change it in Settings > Display > Screensaver): the slideshow starts.
- On a phone, Manage shows the screen as green.

**Lock down the Pi.** Before you start using it:

1. Turn on two-factor for your Raspberry Pi ID if you use Raspberry Pi Connect.
2. Check that your router has no port forwards to the Pi and that UPnP is off.
3. Install unattended-upgrades and add the Raspberry Pi archive, which is where Chromium comes from. Hold back the kernel, firmware and Mesa if a bad update would leave your screen dark.
4. Turn off anything you didn't set up for Mantel, such as remote desktop (xrdp) and rpcbind, and file sharing (Samba) if you don't use it.
5. Use ssh keys only, and turn password login off.
6. Use Mantel-only accounts for Ring and for any Google or streaming sign-in on the Pi.
7. Give the NAS account SMB access only, with no DSM or app access, so its password is useless from outside.
8. Use Node.js 24 LTS on the Pi, not 20.

When something isn't right, [what the screen shows when things fail](/mantel/under-the-hood/#when-things-fail-and-what-the-screen-shows) says what each state means and what fixes it.

<p class="mantel-cta-row"><a class="mantel-btn mantel-btn-primary" href="https://github.com/dwooods/mantel/blob/main/docs/setup.md"><i class="fa-brands fa-github" aria-hidden="true"></i> Full setup guide</a></p>
