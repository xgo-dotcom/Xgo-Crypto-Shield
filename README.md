# Xgo Crypto Shield — v1000.0

**Defensive, educational guidance on RSA, quantum risk, and getting your
encryption ready — in plain English.**

© 2026 Joel Garland / Xgo — All rights reserved. Do not copy,
redistribute or use commercially without permission.

Subscription: A$20/month

Built after Joel watched *"Is RSA-2048 Broken? What Actually Happened"*.
No working attack was shown in that video, and RSA-2048 is **not proven
broken**. The real issues are rumours, undisclosed-weakness speculation,
the future quantum threat, and "record now, decrypt later" risk. This
app helps you prepare for those, calmly and honestly.

## What it does

- **Plain-English explainer** — RSA-2048 not proven broken, rumour vs
  evidence table, honest/uncertain quantum timeline
- **Crypto readiness checklist with score** — software updates, TLS 1.3,
  remove RSA-1024/old keys, strong passwords + MFA, post-quantum
  messaging, encrypted backups, key rotation, inventory
- **Key-size checker (educational)** — RSA / ECC / post-quantum ML-KEM /
  AES guidance (1024 weak/remove, 2048 current minimum, 3072/4096
  stronger, hybrid post-quantum preferred). No real key generation,
  checking, or storage; never paste a private key anywhere
- **"Record now, decrypt later" guide** — protect health, finance and
  identity data longest first
- **Migration planner** — inventory add/remove saved on-device, priority
  levels, report copy/download/print, weekly/monthly demo summary
  (labelled DEMO SUMMARY, from saved snapshots only)
- **Rumour-spotting quiz**, settings (theme accent, font size), help with
  cyber.gov.au / Scamwatch / IDCARE pointers
- Dark terminal style, left-hand scrolling icon rail, phone-first 375px,
  everything in line, every button works

## How to run

Open `index.html` in any modern browser — phone or desktop. No install,
no account, no internet needed. Everything runs on your device.

## Tests

84/84 automated tests pass.

```
NODE_PATH=~/workspace/test-v130/node_modules node test.js
```

## Honest limits

Educational demo only. This app does **no real cryptography**, breaks
nothing, generates no keys, stores no secrets, and makes **no network
calls** — nothing is sent anywhere. Demo data is labelled. It cannot
tell you whether a specific system is safe; only a qualified
professional audit can do that. Guidance is general information, not
cryptographic advice for a specific system.

## Contributing — ask first

Contributions are welcome, but **please ask first**: open an issue and
wait for Joel's go-ahead before writing code. All changes come in by
pull request only — no direct pushes — need at least one approval from
Joel (@xgo-dotcom, see `CODEOWNERS`), and **Joel merges only**.
See [CONTRIBUTING.md](CONTRIBUTING.md) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). By contributing, you agree
your contribution is licensed to Joel Garland / Xgo under this project's
licence.

## Licence

Copyright © 2026 Joel Garland / Xgo — All Rights Reserved. This project
is **not** under a permissive open-source licence (no MIT / Apache).
See [LICENSE](LICENSE).

## Files

- `index.html` — single-file app, open in any browser
- `test.js` — automated tests
- `README.md`, `LICENSE`, `CODEOWNERS`, `CONTRIBUTING.md`,
  `BRANCH-PROTECTION.md`, `CODE_OF_CONDUCT.md`

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `CHANGELOG.md` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## New specifications v1000.0

Upgraded locally to the Xgo new specifications (28 Dec 2026): v1000.0
label visible in-app, left-hand scrolling icon rail with every button
working (active page marked for assistive tech), phone-first layout
with everything in line and no horizontal overflow at 390px, dark
terminal design, honest demo limits in-app and below, and
local/offline-first privacy — no network calls, your data stays on
this device.

### How to use

1. Open `index.html` in any browser (phone-first; use the left-hand scrolling icon rail to move between pages).
2. Start on Home for your readiness score, then read Is RSA broken? for rumour vs evidence.
3. Work the readiness checklist and add your own inventory items (demo items are labelled — replace them).
4. Try the quiz, then open Report to copy or print your plan; Settings changes theme and text size.

### Honest limits

Educational demo only — no real cryptography, no keys generated or handled, no secrets stored, no network calls. RSA-2048 is not proven broken; this app cannot tell you whether a specific system is safe — only a qualified professional audit can do that.

### Guide and promo

In the GitHub package, see the step-by-step guide picture
`guide.png` and the short promo video `promo.mp4` — they show what
this package does before you open it.

### Permission rules and licence

Ask first: open an issue and get permission before coding on this
project. Pull request only — no direct pushes — with at least one
approval, and moelzy merges. All Rights Reserved © 2026 Joel
Garland / Xgo — do not copy, redistribute or use commercially
without permission (see `LICENSE`).

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Crypto Shield uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Defensive, educational guidance on RSA, quantum risk, and getting your encryption ready — in plain English.
