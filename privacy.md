# Pocket — Privacy Policy

_Last updated: 2026-12-15._

Pocket is operated by 為善彰之股份有限公司 (Shan Corp. Ltd.), a company registered in Taiwan
(unified business number 60618215). Contact: [service@pocketone.app](mailto:service@pocketone.app).
A Traditional Chinese version of this policy is published at
[pocketone.app/privacy](https://pocketone.app/privacy). Where the two differ,
this English text governs.

## Plain summary

Pocket is an iOS and macOS companion for AI agent runtimes (Claude Code, Codex,
Hermes, OpenClaw, Gemini) that run on **a computer you operate** — your own Mac,
or a cloud host you rent from us. Your conversations, files and agent memory live
on the machine you connect to. **We do not sell, share, or monetise your
information.** There is no analytics SDK, no advertising identifier, and no
third-party tracker in either app.

We do run services of our own, and some of them hold data about you. The full
list is under *Hosts we run* below. In short:

- **Pocket ID** holds your account record: an account identifier, which sign-in
  provider you used, the email address that provider gives us, your subscription
  status, the machines you have registered, and any relay subdomain or cloud host
  assigned to you. It never receives your conversations or your files.
- **Pocket Relay** is optional and off by default. When you turn it on, your
  traffic — including message text and file contents — passes through a server we
  operate, in plaintext at that hop. **We do not store it.**
- **Cloud hosts**, if you rent one from us, are machines we run for you. Your
  files and your agent's work live on that machine.
- A public route to your own computer passes through a tunnel provider
  (for example Cloudflare, or Tailscale if you configure it). That hop is not
  ours and we cannot read it, but it exists, and we will not pretend otherwise.

**A correction.** Versions of this policy published before today stated that we
hold no data about you on any server we control. That ceased to be true when
Pocket ID accounts shipped. This version corrects it rather than leaving it
standing.

## Apps covered

- **Pocket (iOS)** — iPhone/iPad companion. Distributed through the App Store (and TestFlight for beta builds).
- **Pocket (macOS)** — desktop app that pairs your phone with your Mac. Distributed as a notarized direct download.

## The data involved, and where it lives

### Stays on your device

- **Conversation copies.** Messages you exchange with your agents and personas are cached locally so the app opens instantly and works offline. You can erase this at any time: Account → Local data → *Clear local chat history*.
- **Credentials.** Connection tokens and (if you use the SSH feature) an SSH private key are stored in the iOS Keychain, marked `AfterFirstUnlockThisDeviceOnly` — unreachable while the device is locked and **never synced to iCloud**.
- **Preferences.** Appearance, language, notification and behaviour settings.
- **Diagnostics awaiting upload.** See *Diagnostics* below.

### Stays on your Mac

Your agent sessions, personas, memories, files and command history live on your Mac, under your control. Neither app copies them anywhere else.

### Synced via your own iCloud account (optional — not in the App Store build)

In builds that include it, a small set of preferences (appearance, behaviour defaults) roams between your own devices through **your** iCloud account using Apple's CloudKit. We cannot read it. Conversations and credentials are **not** included.

**The App Store build of Pocket for iOS does not do this at all.** It is compiled without CloudKit (`POCKET_KERNEL`), so no preference ever leaves the device by that route. This section applies to the macOS app and to future builds.

## Accounts and sign-in

Two mutually exclusive modes:

- **Signed in** — with Apple, or with another provider where offered. The
  provider gives us an opaque identifier and, if you allow it, your email
  address; for Sign in with Apple that may be a private relay address. We use it
  to associate your own devices, to hold your subscription entitlement, and to
  reach you about your account. It is stored in Pocket ID (see *Hosts we run*).
  You can revoke Sign in with Apple at any time in iOS Settings → Apple ID →
  Sign-In & Security, and you can delete the account itself from inside the app
  (see *Your rights*).
- **Private mode** — no account at all. You pair with your computer by scanning
  a QR code; nothing about your identity is stored or transmitted. Features that
  depend on an account, including subscriptions and the relay, are unavailable
  in this mode.

There is also a built-in **Demo Mode** (offered on the sign-in screen) that runs entirely on bundled sample data and makes **no network requests whatsoever**.

## Push notifications

Push notifications are **active** in current builds. When you enable them:

- Apple issues a device token to the app, and the app sends that token **only to your own Mac**, so your Mac can address notifications back to your phone.
- Notification content (for example, a persona's reply preview, or a request for your approval) is generated on your Mac and delivered through Apple's APNs infrastructure. Apple processes the delivery; **we never see it**, because we do not operate the sending server — your Mac does.
- You can turn off message previews (Account → Notifications) so notifications show only the sender's name, and you can disable notifications entirely in iOS Settings.

## Diagnostics and problem reports

Two things, both optional and both sent **only to your own Mac** — never to us or any third party:

- **Automatic diagnostics.** With *Diagnostics & usage data* enabled (Account → Diagnostics; on by default), Apple's MetricKit crash and performance reports are uploaded to your Mac so you can inspect them. Payloads contain crash stacks, app version, device model, OS version, and a short excerpt of the app's own error log. **They never contain conversation content.** Turn the switch off to stop all automatic uploads.
- **Report a problem.** When you tap *Report a problem*, your description plus the same technical metadata is sent to your Mac. Nothing is sent unless you tap send.

Because these go to your own machine, we have no copy of them and no way to obtain one.

## What the apps do NOT do

- **No analytics or telemetry.** No event tracking, no install counters, no "improve our product" beacons, no third-party analytics SDK.
- **No advertising.** IDFA/IDFV are never read. No ad networks, no ad identifiers, no profiling.
- **No selling or sharing of personal data**, for any purpose, ever.
- **No message store.** We operate no server that keeps your conversations, your files, or your agent's memory. Pocket ID holds account and routing records only; Pocket Relay carries traffic through without retaining it. Both are itemised under *Hosts we run*.

## Network connections

The apps connect to:

1. **The computer you paired with** — your own Mac over your local network, over
   your own private network (for example Tailscale), or over a public address;
   or the cloud host you rent from us. All agent, persona, media, report and
   diagnostic traffic goes here.
2. **A tunnel provider**, when the route to your own Mac is a public one. The
   desktop app can open a zero-configuration **Cloudflare Tunnel**
   (`cloudflared`, bundled with the desktop app) and hand your phone the
   resulting address in the pairing QR. The tunnel's TLS terminates at
   Cloudflare's edge and the leg from there to the bridge on your Mac is local
   (`127.0.0.1`), so that traffic exists in plaintext at that edge, as it does
   for any site behind Cloudflare. We neither operate it nor can read it.

   To avoid it, set your own fixed address in the desktop app's advanced
   settings (for example your own Tailscale hostname or reverse proxy); the
   desktop app then does not start the tunnel at all. **Being on the same Wi-Fi
   as your Mac is not by itself enough**: the pairing QR carries a single
   address, so the phone keeps using that address even at home.
3. **Hosts we run** — see the next section.
4. **Apple** — Sign in with Apple (only if you choose it), APNs push delivery,
   CloudKit preference roaming where present (your own account), and App
   Store/TestFlight distribution. Notification previews pass through APNs; that
   is how iOS push works. You can turn previews off (Account → Notifications)
   so notifications show fixed text only.
5. **A weather service** — the dashboard shows the day's forecast. The request
   is made **by the machine you paired with**, not by your phone, and carries no
   identifier of you.

In Demo Mode, the app makes no network requests at all.

## Hosts we run

This is the complete list of services we operate. Two of them can carry your
content; the rest hold only account and routing records. We update this list
when it changes.

1. **Pocket ID (`id.pocketone.app`)** — your account. It stores your account
   identifier, which sign-in provider you used, the email address that provider
   gives us (for Sign in with Apple this may be a private relay address), the
   token needed to keep that sign-in valid, your subscription status and the
   store transaction identifier behind it, the machines you have registered
   (name, platform, the candidate addresses your phone should try, the features
   they support, and when each was last seen), any relay subdomain assigned to
   your machine, and — if you rent a cloud host from us — that host's record and
   its credit usage. Login and enrolment tokens are stored as hashes, not in
   plaintext. **It never receives your conversations or your files.**
2. **Pocket Relay (`*.relay.pocketone.app`)** — **optional, off by default, and
   the one case where your own traffic passes through us.** HTTPS terminates on
   our server and the remaining leg runs inside the tunnel to your machine, so
   your requests and your machine's replies — **including message text and file
   contents** — exist in plaintext on our machine while they pass through.
   **We do not store them.** What we keep is the machine's registration, its
   assigned subdomain, and connection timestamps.
3. **Cloud hosts you rent from us** — if you choose not to use your own
   computer, we run a virtual machine for you at our infrastructure provider
   (Vultr, Tokyo). Your files and your agent's work live on that machine, and if
   the plan includes snapshots we hold those too. These hosts are not on general
   sale at the time of writing.
4. **Model routing for included credit (OpenRouter)** — when you use credit
   included with a plan, your prompts are sent through OpenRouter to the model
   provider you selected. We hold only a hashed reference to the per-machine key
   and the amount spent. If you bring your own API key, this path is not used.
5. **Sign in with Apple callback** — a fixed host we operate, because Apple
   requires the callback URL to be constant. It relays Apple's sign-in result
   and keeps none of your content. Anonymous QR pairing does not use it at all.
6. **Support and email (`mail.pocketone.app`, support channels)** — if you write
   to us, we hold your message and the address you wrote from, so we can answer
   you and keep a record of the case.

## Security

- Keychain items use `AfterFirstUnlockThisDeviceOnly`; no iCloud Keychain sync.
- Traffic to your Mac is authenticated with a bearer token established during QR pairing; SSH connections use standard strict host-key verification and key-based authentication.
- That bearer token travels inside the same HTTPS connection as everything else, so on the public route it is also present in plaintext at the Cloudflare edge. Treat the pairing QR and the token as secrets; re-pair to rotate them.
- The macOS app is notarized by Apple on every release.
- The iOS app runs in the standard iOS sandbox.

## Children's privacy

Neither app is directed at children under 13, and we do not knowingly collect data from them.

## Your rights

We hold the account data listed under *Hosts we run*. You can ask us for a copy
of it at [service@pocketone.app](mailto:service@pocketone.app).

**Deleting your account.** You can delete your account from inside the app. That
removes your account record, your sign-in sessions, your enrolment tokens, your
registered machines, your entitlements and your relay grants. Two things that
deletion does **not** do, stated plainly because a promise we cannot keep is
worse than none:

- **A cloud host you rent from us is not destroyed by deleting your account.**
  Its record, the machine and any snapshots persist until the host is destroyed.
  Destroy it from the app, or write to us and we will do it.
- **An established relay tunnel does not drop the instant you delete.** The
  relay does not re-check authorisation for a connection that is already open,
  so a machine of yours may stay reachable through it until it next reconnects.
  To cut it immediately, turn the relay switch off on that machine.

To remove data the apps hold locally:

- **iOS**: Account → Local data → *Clear cache* / *Clear local chat history*, or
  delete the app (iOS purges the Keychain group and app container).
- **macOS**: delete the app from `/Applications`, then remove its Application
  Support and Preferences folders if you wish.

Data on the machine you paired with remains yours to manage. If you signed in
with Apple and want the roamed preferences gone, sign out in the app and delete
the app's data in iOS Settings → Apple ID → iCloud → Manage Storage.

## TestFlight beta

If you join via TestFlight, Apple shares anonymised crash reports and the email you used to redeem the invitation with the developer. Apple's [TestFlight terms](https://www.apple.com/legal/internet-services/itunes/testflight/) govern that data.

## Third-party components

Pocket is built on open-source software, used under its respective licences. Attribution and licence information for those components is available on request at [service@pocketone.app](mailto:service@pocketone.app).

## This website

The sections above are about the apps. The website that publishes this policy,
pocketone.app, is a separate thing, and this is what it does.

The site is hosted for us by Lovable, and we use the visitor analytics that come
with that hosting. On every page a first-party script (`/__l5e/events.js`)
records the page you opened, the referrer that brought you, any UTM parameters
on the address, your browser window size, and an in-memory session identifier
that lets consecutive page views be counted as one visit. It posts those to
`pocketone.app/__l5e/trackevents`, which our host proxies on our behalf. The
session identifier is not connected to a Pocket ID account, and we do not use
these figures to identify individual visitors.

What the site does not do, as published today:

- **No cookies.** The site sets none. That is why you are never asked to accept
  any.
- **No browser storage.** Nothing is written to `localStorage` or
  `sessionStorage`.
- **No session replay.** The analytics script is capable of recording a replay
  of a visit. That mode is switched off here and we have not turned it on.
- **No third-party trackers.** No advertising pixels, no Google Analytics, no
  Meta pixel. Every script and image the site loads is served from
  pocketone.app itself.

One page reaches further. When you open the Traditional Chinese FAQ, your
browser fetches the current answers from `admin.pocketone.app/api/faq`. That is
a public request carrying no credentials, and the server we run there sees the
same network information described under "Network connections".

## Changes

Material changes will be published on this page with a new "Last updated" date. Continued use after a change means you accept the updated policy.

## Contact

Questions, privacy requests, or security reports: [service@pocketone.app](mailto:service@pocketone.app).
