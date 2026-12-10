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

<p class="mantel-cta-row"><a class="mantel-btn mantel-btn-primary" href="https://github.com/dwooods/mantel/blob/main/docs/setup.md"><i class="fa-brands fa-github" aria-hidden="true"></i> Full setup guide</a></p>

## Before you start: a reality check

No new subscription doesn't mean no setup. You'll need:

- The hardware below; everything plugs in, nothing to solder, plus a 3D printer for the cradle, or any VESA mount. The Pi case is an optional design, not needed to reproduce our wall.
- A Skylight account: the calendar is free, and meals need Skylight Plus.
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

**Skylight.** Signed in once through Mantel's own setup page, never by pasting a token anywhere. One Skylight integration, used two ways: [skylight-mcp](https://github.com/dwooods/skylight-mcp) runs as an MCP server for Duet, Claude's AI assistant, which [plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/), and as a library inside Mantel's code. It is not two separate integrations.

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

## How it all fits together

These diagrams show how Mantel's pieces connect, what each request goes through, where it can break and what the
wall shows when it does, and why each path was picked over the obvious alternative. Everything here comes from the
public code at [github.com/dwooods/mantel](https://github.com/dwooods/mantel) and its docs, plus the project's own
build notes. Where a step is inferred rather than read from code, it says so.

Every host name, address and id below is a placeholder: `mantel-worker.your-subdomain.workers.dev`, `example.com`,
`your-team.cloudflareaccess.com`.

### One Skylight integration, used two ways

Mantel does not have its own Skylight code. There is one integration,
[skylight-mcp](https://github.com/dwooods/skylight-mcp), and it is published two ways from the same package:

- **As an MCP server**, for AI assistants. This is how Duet, Claude's AI assistant, plans our dinners
  ([How an AI assistant plans our dinners](https://thewoodshed.dev/posts/ai-assistant-plans-our-dinners/)). A
  hosted copy runs on a Cloudflare Worker for Duet, and a local copy runs on the Mac for Claude there.
- **As a library**, for code. Mantel's Worker imports `createSkylight` from the package root and the sign-in helpers
  from `/setup`, pinned to one exact version, and calls typed functions such as `calendar.events` and
  `meals.sittings`.

All three sit on the same Skylight client inside the package (read from the code: the MCP server, the hosted Worker
and the library entry all import the same `src/api` client and endpoints). A fix or a newly found Skylight quirk
lands once and every user of the package gets it.

![One skylight-mcp package: Duet, Claude on the Mac and the Mantel Worker each sign in on their own and share one Skylight client, which reaches Skylight's free and Plus features](/images/mantel/mantel-skylight-one-integration.svg)

**Why one integration and not two.** Skylight has no official API, so the client is reverse-engineered, and it
breaks when Skylight changes something. Two clients would mean finding and fixing every break twice. The MCP server
already handled sign-in, token refresh and Skylight's odd record shapes, so on 2026-10-31 the decision was that
Mantel imports skylight-mcp as a library instead of talking to Skylight itself. The rule that came with it: Mantel
never works around the library. A missing field or a new kind of write goes into a skylight-mcp release first, and
Mantel moves its pinned version.

**Why the two faces differ.** An MCP server hands an AI model a set of tools, and the model decides when to call
them. That fits planning a week of dinners in a chat. A wall that redraws every five minutes and a phone form that
must show an exact preview need plain function calls with fixed inputs and outputs. The library also returns plain
objects with no emails, account ids or feed addresses in them, so Mantel never holds those.

**Each user signs in on its own.** Duet, the Mac and Mantel each hold their own Skylight sign-in. Skylight's refresh
tokens work once: if two programs shared one, the first to refresh would sign the other out.

**Free and paid.** We pay for Skylight Plus, so meals are on. Mantel shows and edits meals through the library, the
same as Duet does through the MCP server. What Skylight charges for, from Skylight's support pages as read on
2026-10-31:

| Skylight feature | Free or Plus | Used by Mantel? |
|---|---|---|
| Events: add, edit, delete | Free | Yes, read and write |
| Calendar sync (Google, iCloud) | Free | Yes, reads the synced events |
| Chores, lists | Free | Chores read for today only; lists no |
| Meals and recipes | Plus | Yes, read and write |
| Sidekick | Plus | No, we use it in the Skylight app |
| Photo screensaver | Plus | No, Mantel has its own slideshow |
| Subscribed calendars from a link, messages, people and labels, rewards | Unknown | Calendar links, people and labels yes; messages and rewards no |

Skylight's own list of Plus features says it is incomplete, so the last row stays unknown until checked.

### The big picture

The wall and the phones never talk to Skylight, Google or Tuya. They talk to one Cloudflare Worker, behind
Cloudflare Access, and the Worker holds every sign-in in Durable Objects. The Pi calls a few things directly:
weather, the doorbell, and the web apps on the Apps screen.

![The wall and phones reach one Cloudflare Worker through Access; the Worker alone calls Skylight, Google, Nest, Tuya and Places, while the Pi calls weather, the doorbell and apps directly](/images/mantel/mantel-big-picture.svg)

Inside the Pi, each job is its own small service, so one crashing does not take the wall with it. Everything listens
on 127.0.0.1 except the photo upload page, which is the only port open to the home network.

![Services on the Pi: wall page, Mantel server, screen service, viewer, upload listener, photo job, doorbell service and watchdogs](/images/mantel/mantel-inside-the-pi.svg)

### Where each secret lives

| Secret | Where it lives | Who can use it |
|---|---|---|
| Skylight sign-in (access and refresh tokens) | `SkylightSession` Durable Object | Only that object. No route, log line or error ever returns it |
| Nest client secret and refresh token, Tuya access secret | `HomeSession` Durable Object | Only that object. Typed once into password fields on the Manage page |
| Google Places key, optional Google service account key | Wrangler secrets | The Worker |
| Who may text the wall | `TextsBox` Durable Object | The Worker. Numbers never appear in a URL or a log |
| Account ids, team domain, Access audience tag | A config file that git ignores | Deploys from the Mac |
| The Pi's Access service token | A root-only file on the Pi | The Mantel server |
| Ring token | On the Pi, under the doorbell service's own user | Only the doorbell service |
| ring.com, Plex, YouTube and music sign-ins | Browser profiles on the Pi | The hidden ring.com window and the viewer window |

The Pi never holds a Skylight, Google, Nest or Tuya credential. If someone took the Pi, the worst they could do is
what the wall itself can do, until the service token is revoked in Cloudflare.

### Reading the week

The Pi asks the Worker for the week every five minutes, and not at all during the wall's sleep hours (nearly half of
all calls saved). The wall page only ever talks to the Pi.

![Sequence: the Pi asks the Worker for the week through Access every five minutes; the Worker reads Skylight and Google and returns one week](/images/mantel/mantel-reading-the-week.svg)

**Why the Skylight client lives inside one Durable Object:** refresh tokens work once. If every request built its
own client, two requests at the same moment could both send the old refresh token, and one of them would sign
Mantel out. One object per household means one client and one refresh at a time.

**Why the Worker checks the Access token itself:** a mistake in the Access policy should lock everyone out, not let
everyone in. With the Access settings missing, the Worker refuses every request.

### Signing Mantel in to Skylight

This is done once, from a desktop browser, on the Manage page. Skylight's sign-in uses a one-way challenge (PKCE,
read from the code): the secret half stays in the Durable Object, and only the challenge goes to Skylight.

![Sequence: signing Mantel in to Skylight once from the Manage page, with the tokens kept in the SkylightSession object](/images/mantel/mantel-skylight-sign-in.svg)

The Skylight password never touches Mantel. The pasted address goes in a POST body from a password field, never in
a URL, so it does not land in browser history or Cloudflare's logs.

### Changing the calendar: preview, then commit

Every change to Skylight, from the wall or a phone, is two steps. The preview changes nothing and shows exactly what
will happen. The commit checks everything again, writes, and reads the result back.

![Sequence: a change is previewed, then committed, written to Skylight and read back, with done, not confirmed and outcome unknown results](/images/mantel/mantel-preview-then-commit.svg)

**Why so careful:** these writes reach the family's phones through Skylight's Google sync, and some calendars belong
to other people. A double tap must not make two events, and a write that may have landed must never be sent again
blind. Skylight's event ids change when an event is edited, so Mantel never stores them: it holds an id only while a
sheet is open, and groups repeats by series. For a repeating event the person always picks which ones (this one,
this and later, all); Mantel never guesses.

Thermostats and lights are the one exception: a tap applies at once with no preview, because the tile shows the
device's own state read back a moment later.

### When things fail, and what the wall shows

![What the wall shows when reading the week works, partly fails, is signed out, is refused or can't connect](/images/mantel/mantel-failure-states.svg)

The rule everywhere is fail closed: show a clear stale or signed-out state, never fall back to another sign-in, and
never say "Nothing planned" when the truth is "couldn't read".

| What breaks | What you see | What fixes it |
|---|---|---|
| Home Wi-Fi drops | Last good week with its time; retries within seconds | A watchdog rejoins after 2 minutes offline; another reloads the Wi-Fi driver when throughput stalls |
| The wall's browser page dies | White screen, briefly | A watchdog restarts the browser |
| Cloudflare or the Worker is down | "Can't reach the calendar", last good week kept | Retries on its own |
| Service token expired or policy wrong | "Access refused" at once | Make a new token in Zero Trust, put it on the Pi |
| Skylight sign-in lost (a refresh token spent) | "Signed out" at once | Sign in again on the Manage page |
| Skylight changes its private API | The affected section says unavailable | A skylight-mcp fix and release, then a Mantel version bump |
| A change may or may not have landed | "Check the calendar before trying again" | Look, then retry by hand |
| Nest refuses a token refresh | House shows signed out | Connect Nest again on the Manage page |
| Tuya free plan lapses, or 800 calls used today | Lights shown as busy | Renew the plan (the wall warns ahead); the cap resets at midnight UTC |
| Weather service down | Last reading, hidden after 3 hours | Retries every 15 minutes |
| Google changes the Voice email format | Texts stop, silently | Worker log shows a reason code for each dropped text |
| ring.com changes its alert wording | Rings stop; Status may still say Working | Code change to the listener |
| NAS off or unreachable | Slideshow keeps the Pi's copies; nothing is deleted | Next hourly run |
| Address search over its daily cap | Find address is refused | Resets the next day |

The phone's Manage page checks each of these connections when it opens: Working, Having trouble, Needs attention or
Not set up, including the wall itself from a health report the Pi sends every minute.

### The domain, DNS and Access setup

The Worker does not have a custom domain. It runs on its `workers.dev` address with Cloudflare Access switched on
for that route. A domain was bought for one reason: texts to the wall need Cloudflare Email Routing, and Email Routing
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
6. **Point the Pi's DNS at 1.1.1.1.** The home router's DNS rebind protection blocked the name Plex uses for the NAS,
   so the Pi skips the router's DNS.

**Why not move the Worker onto the domain:** Access, the Pi's config, everyone's home-screen bookmark and the Google
redirect would all have to change, for no gain. The domain does mail only.

### Texts to the wall

A family member texts a Google Voice number and the words show on the wall as a sticky note. Three services none of
which is built for this, chained together, all free.

![Sequence: a text goes from Google Voice to Gmail to Email Routing to the Worker, is checked, and the Pi shows it as a sticky note](/images/mantel/mantel-texts-to-the-wall.svg)

**Why this chain:** a real SMS number costs money and registration, carrier email gateways are closing, and a
forwarding app needs an always-on phone. Google Voice is free and forwards texts to email. Rejected: letting Mantel
read the Gmail inbox (far too much access). The cost: if Google changes the email format, texts stop without any
error on the wall. Group texts and pictures are not supported.

### Nest thermostats

Nest goes through Google's official Smart Device Management API. It needs a Device Access registration (a one-time
fee) and a Google OAuth client.

![Nest: one-time Google Cloud and Device Access setup, then each tap goes from the Pi through the Worker to Google's Smart Device Management API](/images/mantel/mantel-nest.svg)

**The 7-day trap, and the fix:** a Google OAuth app left in "Testing" loses its sign-in every 7 days, and publishing
it properly needs a home page, a privacy policy and Google's review. The fix was a separate Google Cloud project made
with the **Personal** user type: only the account that created it can sign in, there is no 7-day expiry and no
review. The Device Access project was then pointed at that project's client.

**Limits:** Mantel reads Nest at most once every 50 seconds whoever asks, and the wall reads only while House is open.
Changes are capped at 30 in ten minutes. Google's own refusals (Eco on, thermostat off, no fan) come back as one plain
sentence.

### Smart Life lights and plugs

Smart Life devices go through Tuya's official cloud API, not a local hub. Tuya is the company behind the Smart Life
app.

![Smart Life: one-time Tuya cloud setup, then each tap goes through the Worker to Tuya, capped at 800 calls a day](/images/mantel/mantel-smart-life.svg)

**The catch:** Tuya's free developer plan has to be renewed by hand about every six months, and allows roughly
26,000 calls a month. Mantel stops at 800 a day so it can never run past that, and the wall starts warning two weeks
before the plan's end date. The data centre's host is fixed in code, so a Tuya project in another region needs a code
change.

**Why not Home Assistant:** we don't run one, and it would be one more always-on box to keep alive. The Worker already
holds sign-ins safely, so it talks to Google and Tuya directly. Only the doorbell needs something running in the
house.

### Photos

Photos never pass through Cloudflare on their way in. The NAS is optional; without one, photos come from phones (on
the home Wi-Fi only) and USB sticks, and an add-only copy goes to R2.

![Photos reach the Pi's own folder from the NAS, a phone on home Wi-Fi or a USB stick, with add-only backups to the NAS and R2](/images/mantel/mantel-photos.svg)

The slideshow plays from the Pi's own copy, so it keeps working when the NAS is asleep or the internet is down. The
backup can add photos but never delete them.

**Why not Skylight's photos:** Skylight's photo screensaver is a Plus feature, and there is no integration Mantel can
use for it: skylight-mcp can list photo albums, but nothing reads or adds the photos themselves. We already keep the
family's photos in [Synology Photos](https://www.synology.com/en-us/dsm/feature/photos) on our NAS, so Mantel mirrors
a folder from there instead, and phone uploads and USB sticks fill the gap for a home without a NAS.

**The NAS side.** Getting photos from the family's phones to the Pi took several pieces on the Synology NAS: a
Synology Photos shared folder the family uploads into, scheduled tasks that copy it and handle deletes, shared
folders for each job, and one account for the wall that can read the copy and nothing else.

![Synology NAS: a Synology Photos folder copied hourly to a read-only mirror the Pi mounts, plus delete-request and backup shares](/images/mantel/mantel-nas-photos.svg)

- **Upload:** phones add photos with the Synology Photos app to one Shared Space folder for the wall. Each uploader can
  reach only that folder.
- **Copy:** a Task Scheduler job runs hourly, copies only images into a separate mirror share with `rsync --delete`
  (so a photo removed in the app leaves the wall), then resets the files' permissions. Without that reset, Synology
  gave each copied file an admin-only ACL and the wall's account could list the photos but not open them.
- **Read:** the Pi mounts the mirror over SMB as a dedicated account with read-only access to that one share and SMB
  only. The Pi's photo job runs 15 minutes after the copy, resizes each photo to 1920 px, strips its metadata, and
  never deletes anything when the share looks empty or unmounted.
- **Delete from the wall:** the Pi writes a list of photos deleted on the wall to a requests share; a root-only script
  on the NAS deletes those originals at the next copy. The Pi never gets write access to the photo library itself.
- **Backup:** photos added on the wall from phones or USB are copied, add-only, to a backup share with the Recycle Bin
  on.

Docker containers on the NAS are not part of Mantel's code or docs, so they are not drawn here.

### The doorbell

Ring has no public API for this. The working path is the one ring.com's own website uses.

![Doorbell: Ring's web push reaches a hidden ring.com browser window, whose notification the doorbell service turns into a popup on the wall](/images/mantel/mantel-doorbell.svg)

**Why the odd route:** the open-source Ring library registers for alerts as if it were an Android phone, and Ring
stopped sending those. A real browser signed in to ring.com still gets them. So the Pi keeps a hidden browser window
on ring.com and listens for the desktop notification it raises. The picture is one frame from live view, because a
battery doorbell without a Ring plan has no snapshot of the ring itself. Polling Ring for rings was rejected.

### Shipping a change

![Shipping a change: local tests, a pre-push guard, a pull request with CI, then a Worker deploy and a Pi deploy with a smoke check](/images/mantel/mantel-shipping-a-change.svg)

The repo is public, so every push is published the moment it lands. A pre-push hook refuses a push that trips
gitleaks or contains any term from a private list of household details, checked commit by commit. Tests never touch
the real Skylight: they run the Worker in Cloudflare's own runtime against a fake. The wall reloads itself when the
Pi's files change, but waits while someone is using it.

### Why this path, in one table

| Choice | Instead of | Why |
|---|---|---|
| One skylight-mcp package, used as an MCP server and as a library | Mantel's own Skylight client | One reverse-engineered client to keep working, not two |
| All sign-ins in a Cloudflare Worker's Durable Objects | Keys on the Pi | A stolen or broken Pi gives away nothing; one place refreshes each token |
| Cloudflare Access in front of everything | Mantel's own logins | Family email sign-in and a revocable service token, with no passwords to store |
| `workers.dev`, no custom domain | The Worker on our domain | Nothing to gain, and Access, bookmarks and redirects would all move |
| Preview, then commit, with a read-back | Write and hope | Writes reach other people's phones; never a duplicate, never a blind retry |
| Google Voice, Gmail, Email Routing for texts | A rented SMS number | Free, and needs no phone left on |
| Nest and Tuya direct from the Worker | Home Assistant | No extra box to run; the keys sit beside the others |
| A Personal-type Google project | A Testing app or Google's review | No 7-day sign-out and no review |
| ring.com in a hidden browser | Polling Ring, or the Android-style library alerts | The only route Ring still delivers to in real time |
| Synology Photos on the NAS, copied to the Pi | Skylight's photos, or streaming from the NAS | Skylight's photos have no integration to use; a local copy works with the NAS off or the internet down |

### Read from code, or inferred

- **Read from the code or its docs:** every route, port, host, limit and Durable Object named above; the shared Skylight
  client inside skylight-mcp; the PKCE-style sign-in; the Tuya HMAC signing; the Nest consent and refresh flow; the
  retry timings and the six-hour last-good-week rule.
- **From the project's build notes, not the code:** why each path was chosen, the 2026-10-31 library decision, the
  domain purchase for Email Routing, the router DNS problem, and the Personal-type project fix.
- **Inferred:** that the Access policy names match what is shown here (they are set in the Cloudflare dashboard, not in
  code), and the free or paid status of features in the "Unknown" row.
