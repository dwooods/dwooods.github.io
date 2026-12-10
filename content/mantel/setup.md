---
title: "Hardware and setup"
description: "The parts, the printed cradle, the wiring and the accounts it took."
weight: 4
type: mantel
draft: true
date: 2026-12-10
images: ["/images/mantel/1-week-with-dinner-poster.jpg"]
---

What it takes to build one, in the order you'd do it. This page is the map; every command is in the full setup guide. Want the why behind each piece? See [How it all fits together](/mantel/under-the-hood/#how-it-all-fits-together) on Under the hood.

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
<li><a href="#photos-and-texts"><span class="n">9</span><span class="t">Photos and texts <em>Optional</em></span></a></li>
<li><a href="#check-it-works"><span class="n">10</span><span class="t">Check it works</span></a></li>
</ol>
</nav>

{{< head id="what-you-need" eyebrow="Step 1" title="What you need" >}}

Pick the features first; each one brings its own accounts. Everything plugs in, nothing to solder. You'll also need comfort with a terminal: cloning a repo, editing a config file, deploying to the cloud and the Pi.

| Feature | What it needs | Required? |
| --- | --- | --- |
| Calendar and meals | A Skylight account. The calendar is free; meals need Skylight Plus | Yes |
| The wall and the phone site | Cloudflare and Cloudflare Zero Trust (both free plans), and GitHub to clone the repo | Yes |
| Deploying | A computer with Node.js 22.12 or newer and Git. Ours is a Mac; Linux should work the same, and a Windows PC works as well | Yes |
| Texts to the wall | A domain on Cloudflare, Google Voice and Gmail (US only); ours run on the free tier | Optional |
| Address search | A Google Cloud project with the Places API; ours runs on the free tier | Optional |
| Nest thermostats | A Google Cloud project and Google Device Access (one-time $5 fee) | Optional |
| Smart Life lights and plugs | A Tuya developer account (free trial plan, renewable) | Optional |
| Photos from a NAS | A Synology NAS | Optional |
| Off-site photo copy | Cloudflare R2; ours runs on the free tier | Optional |
| Doorbell popup | A Ring doorbell | Optional |

Some things are still fixed to our house: Fahrenheit, a 12-hour clock, US holidays, US phone numbers and a 1920x1080 screen. Read [What you will have to change](https://github.com/dwooods/mantel/blob/main/docs/setup.md#what-you-will-have-to-change) before buying parts.

{{< head id="parts" eyebrow="Step 2" title="Parts" >}}

| Part | What it does |
| --- | --- |
| Raspberry Pi 5, 8 GB | The computer. The only size tested; 4 GB is a cautious, untested suggestion (see the [FAQ](/mantel/faq/)) |
| Raspberry Pi Active Cooler | Clip-on heatsink and fan, for a browser that never closes |
| Waveshare PCIe to M.2 HAT+ | Adapter for an NVMe drive (optional) |
| Any M.2 2230 NVMe SSD | Storage, ours is 512 GB (optional: I already had one; microSD is untested, and next on my list) |
| HOWENS 15.6 in IPS touchscreen | 1920x1080, 10-point touch, VESA 75 mount, 12 V. Mantel's layout is measured for 1920x1080 |
| Mean Well 12 V 5 A power supply | One 60 W supply for everything |
| 5.5 x 2.1 mm DC splitter, 1 female to 2 male | Feeds the screen and the converter |
| UCTRONICS 12 V to 5 V buck converter | 5 V 5 A over USB-C, which is what the Pi 5 wants |
| 3D-printed cradle (PLA+) | Y-shaped VESA stand that holds the screen (in use) |
| 3D-printed Pi case (PLA+) | Holds the Pi, converter and splitter (base printing 10 Dec, lid 11 Dec) |
| Synology DS918+ (already ours) | Photo source and backup for Mantel; also our Plex server. Optional; any Synology running DSM 7 with Synology Photos should do |

{{< head id="print-and-assemble" eyebrow="Step 3" title="Print and assemble" >}}

{{< status works >}} **The cradle.** A one-piece, Y-shaped VESA stand printed in PLA+, in use since 25 Nov. It's an open frame: no wood, no enclosure. The first print's holes sat slightly low and were forced to fit. After a second print, a revised design was made on 10 Dec.

{{< status printing >}} **The Pi case.** Designed 8 Dec in PLA+. The base is printing now (10 Dec) and the lid prints on 11 Dec; it hasn't been fitted or tested yet. It attaches to the back of the cradle. A closed box about 130 x 130 x 53 mm with a four-screw lid. It slides onto a dovetail rail on the stand's stem and lifts off upward, and holds the Pi (with its cooler and M.2 board), the converter and the splitter, with the cables exiting downward.

Any VESA 75 mount works until the print files are published.

{{< head id="power-and-wiring" eyebrow="Step 4" title="Power and wiring" >}}

One 12 V supply, split two ways: one lead to the screen, one to the converter, which feeds the Pi 5 V 5 A over USB-C.

![Power: wall plug to a 12 V 5 A supply, a 5.5 x 2.1 mm splitter, then 12 V to the screen and to a 12 V to 5 V 5 A converter that feeds the Pi 5 over USB-C](/images/mantel/power-wiring.svg)

{{< head id="accounts" eyebrow="Step 5" title="Accounts and the gotchas" >}}

The parts nobody sees. Two that bit me: use a Personal-type Google client for Nest, because a Testing one signs you out every 7 days. And Tuya's free IoT Core plan starts as a trial you have to extend; Mantel warns two weeks before it ends.

**Google, for the Nest thermostats.** A Device Access project, a Google Cloud project with the Smart Device Management API on, and a sign-in client for the Worker. Left in Testing mode, Google signed it out every 7 days; reconnected with a different project type to stop that. [Why it works this way](/mantel/under-the-hood/#nest-thermostats).

**Google, for address search.** The Places API turned on in Google Cloud, so typing an event's location suggests real addresses.

**Tuya, for the Smart Life lights.** A Tuya Cloud project linked to the Smart Life account, so the lights already in the app show up. The free cloud plan needs renewing now and then; the wall warns ahead. [Why it works this way](/mantel/under-the-hood/#smart-life-lights-and-plugs).

**Google Voice and Gmail, for texts.** A Voice number that forwards texts to email, and a Gmail filter that sends them on to an address on your domain.

**Cloudflare.** A domain, Access for sign-in, the Worker and its storage, Email Routing and an R2 bucket for photo backups. Step by step in the next section.

**Skylight.** Signed in once through Mantel's own setup page, never by pasting a token anywhere. One Skylight integration, used two ways: [skylight-mcp](https://github.com/dwooods/skylight-mcp) runs as an MCP server for Duet, Claude's AI assistant, which [plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/), and as a library inside Mantel's code. It is not two separate integrations.

**Synology NAS (optional).** A Mantel folder in Synology Photos, an hourly mirror, a backup share and a share for delete requests. Without a NAS, photos come from phones on the home Wi-Fi and USB sticks, with the off-site copy in R2. You lose the hourly feed from the family's photo library and the backup copy on the NAS.

{{< head id="domain-and-access" eyebrow="Step 6" title="Domain, DNS and Access" >}}

Every host name, address and id below is a placeholder: `mantel-worker.your-subdomain.workers.dev`, `example.com`,
`your-team.cloudflareaccess.com`.

The Worker does not have a custom domain. It runs on its `workers.dev` address with Cloudflare Access switched on
for that route. Mantel needs a domain for one reason: texts to the wall need Cloudflare Email Routing, and Email Routing
needs a domain on Cloudflare.

![Cloudflare setup: the Worker on workers.dev behind an Access application with Family and Pi display policies, and a domain used only for Email Routing](/images/mantel/mantel-domain-dns-access.svg)

What had to be set up, in order:

1. **Deploy the Worker** to `mantel-worker.your-subdomain.workers.dev`. With Access not yet configured, it refuses
   everything, which is the point.
2. **Turn on Access for the `workers.dev` route** and add a **Family** policy: an email list, signing in with a
   one-time code (then a passkey). Copy the application's audience tag and the team domain into the Worker's config
   and deploy again.
3. **Make a service token for the Pi** and add a **Service Auth** policy to the same Access application, not a second
   application. Cloudflare recommends strict service token mode, so a bad token gets a 401 instead of a login page.
4. **Buy a domain on Cloudflare Registrar** and turn on **Email Routing**,
   which adds the MX and SPF records. A `wall@example.com` address first forwards to Gmail to catch Gmail's
   confirmation code, then is switched to **Send to a Worker**.
5. **Add the Worker's address as the Google OAuth redirect** for Nest (`/app/setup/home/nest/done`).
6. **If your router blocks the NAS's name, point the Pi's DNS at 1.1.1.1.** Ours did: the home router's DNS rebind
   protection blocked the name Plex uses for the NAS, so our Pi skips the router's DNS.

**Why not move the Worker onto the domain:** Access, the Pi's config, everyone's home-screen bookmark and the Google
redirect would all have to change, for no gain. The domain does mail only. [Why each path was picked](/mantel/under-the-hood/#why-this-path-in-one-table).

Where the values go: your own copy of the config, `wrangler.local.jsonc`, which git ignores. An excerpt of the template, placeholders and all:

```jsonc
"vars": {
  "SKYLIGHT_FRAME_ID": "your_frame_id",
  "SKYLIGHT_TIMEZONE": "America/Los_Angeles",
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

1. **The Worker:** sign Wrangler in, make your config, deploy with Access off, turn Access on, deploy again, then add the Pi's service token. [Guide, step 4](https://github.com/dwooods/mantel/blob/main/docs/setup.md#4-the-worker-cloudflare).
2. **The Pi:** flash Raspberry Pi OS (64-bit) with desktop, the Debian 13 release with the labwc desktop; turn on desktop autologin; install Node 20 from NodeSource; then the services, the kiosk and the Access token. [Guide, step 7](https://github.com/dwooods/mantel/blob/main/docs/setup.md#7-the-pi).
3. **Ship it:** `npm run deploy:pi` from your computer builds, copies, restarts and runs a smoke check.

{{< head id="sign-ins" eyebrow="Step 8" title="Sign-ins" >}}

1. **Skylight:** find your frame ID, put it in the config, then sign the Worker in from `/app/setup/skylight` in a desktop browser. Check: `/app/week` shows `sources.skylight` as `ok`. [Guide, step 5](https://github.com/dwooods/mantel/blob/main/docs/setup.md#5-skylight).
2. **Family:** add each person's email to the Zero Trust list. [Guide, step 6](https://github.com/dwooods/mantel/blob/main/docs/setup.md#6-who-can-sign-in).
3. **Nest and Smart Life:** paste the keys on the phone's Manage page, then connect. [Guide, optional features](https://github.com/dwooods/mantel/blob/main/docs/setup.md#9-optional-features).

{{< head id="photos-and-texts" eyebrow="Step 9, optional" title="Photos and texts" >}}

Turn off what you skip in Settings > Display.

- **Photos:** a NAS share and the hourly photo job, or no NAS with phone and USB uploads plus the cloud copy. [Guide, photos](https://github.com/dwooods/mantel/blob/main/docs/setup.md#75-photos).
- **Texts:** Google Voice, Email Routing and a Gmail filter. [Guide, optional features](https://github.com/dwooods/mantel/blob/main/docs/setup.md#9-optional-features).

{{< head id="check-it-works" eyebrow="Step 10" title="Check it works" >}}

- `npm run deploy:pi` ends with `smoke: passed`.
- The wall shows this week from Skylight, with dinner on each day.
- Add a test event from the wall's + button, see it in the Skylight app, then delete it from the wall.
- Leave the wall alone for 5 minutes: the slideshow starts.
- On a phone, Manage shows the wall as green.

When something isn't right, [what the wall shows when things fail](/mantel/under-the-hood/#when-things-fail-and-what-the-wall-shows) says what each state means and what fixes it.

<p class="mantel-cta-row"><a class="mantel-btn mantel-btn-primary" href="https://github.com/dwooods/mantel/blob/main/docs/setup.md"><i class="fa-brands fa-github" aria-hidden="true"></i> Full setup guide</a></p>
