# AlphaReversi launch checklist

The app is in TestFlight. The site can describe the shipping build now, but it must not
link to an App Store listing until that listing exists.

## Status

- [x] Overview rewritten for 13 levels / 39 achievements
- [x] Review, online play, and strength copy added
- [x] Support FAQ rewritten and grouped
- [x] Privacy policy updated for Game Center and online play
- [x] Current-build screenshots installed
- [x] App Store CTA gated behind `PUBLIC_APP_STORE_URL`
- [ ] App Store listing exists
- [ ] `PUBLIC_APP_STORE_URL` / `PUBLIC_APP_STORE_ID` set in the build
- [ ] App Store badge replaced with the official asset (currently a text button)

## App Store Connect

- **Privacy Policy URL:** https://dinsor.org/alphareversi/privacy/
- **Support URL:** https://dinsor.org/alphareversi/support/
- **Marketing URL:** https://dinsor.org/alphareversi/
- **Privacy label:** decide between `Data Not Collected` and declaring
  `User ID` + `Gameplay Content` for Game Center. The policy must match the label.
- **Age rating:** complete the questionnaire, including Game Center online play.
- **Screenshots:** use current-build captures (13 levels, 39 achievements, Review, online).
- **Review notes:** no account or login; Game Center is optional; online uses turn-based
  Game Center matches; everything else works offline.
- **Sign-in required:** No.
- **Game Center capability:** already enabled.
- **Export compliance:** already answered in the build.

## Launch-day deploy

Set these for the site build:

```sh
PUBLIC_APP_STORE_URL="https://apps.apple.com/app/idXXXXXXXX"
PUBLIC_APP_STORE_ID="XXXXXXXX"
```

Then rebuild and deploy. Verify:

- [ ] The badge/link appears in the hero and at the bottom
- [ ] `<meta name="apple-itunes-app">` is present
- [ ] `SoftwareApplication` JSON-LD includes `downloadUrl`
- [ ] The link opens the correct App Store listing
- [ ] Social preview shows the new OG image

## Verification

```sh
bun run build
bun run preview
```

- [ ] `/alphareversi/`, `/alphareversi/story/`, `/alphareversi/support/`, `/alphareversi/privacy/`, and `/404` load
- [ ] The overview's "How it learned" paragraph says human games first, then self-play, and links to the story
- [ ] 375px and 1280px: no horizontal overflow; FAQ groups and privacy table read cleanly
- [ ] Links: support/privacy cross-links, mailto, Apple privacy, Game Center privacy
- [ ] `grep -rn "seven levels\|0/33\|1 of 33" src/pages/alphareversi src/data`
- [ ] OG preview and JSON-LD validate
- [ ] Screenshots show 13 levels and 39 achievements

## Before launch

- [ ] Replace the text CTA with Apple's official App Store badge
- [ ] Name the email provider in the privacy policy, or confirm "our email provider" is enough
- [ ] Replace TestFlight-profile screenshots with clean captures if desired
- [ ] Update the privacy effective date if the policy changes materially
- [ ] Confirm the App Store privacy label with App Store Connect

## Privacy requirements (App Review 5.1.1)

- [ ] Privacy policy URL in App Store Connect and in-app (Settings → Help → Privacy policy)
- [ ] Policy identifies what data is collected, how, and every use
- [ ] Policy confirms third parties protect data to the same standard
- [ ] Policy explains retention and deletion, and how to withdraw consent
- [ ] Game Center friend-list purpose string is accurate (`NSGKFriendListUsageDescription`)
- [ ] No AlphaReversi account exists; Game Center accounts are managed by Apple
- [ ] App Store privacy label matches the policy
- [ ] No tracking, no ATT prompt

---

# ByteWise launch checklist

Pages: `/bytewise/`, `/bytewise/support/`, `/bytewise/privacy/`. Screenshots are 2880×1800
captures of a synthetic demo folder (see `mac-disk-analyser/scripts/make-demo.sh`), so no
real files appear; they also meet the Mac App Store screenshot size.

## Status

- [x] Overview, support FAQ, and privacy policy written
- [x] Icon, OG image, portfolio card, screenshots installed
- [x] App Store CTA gated behind `PUBLIC_BYTEWISE_APP_STORE_URL`
- [x] Mac App Store build is sandboxed (`bundle-appstore.sh`)
- [x] Support/privacy copy re-checked against the sandboxed build (2026-12-06)
- [ ] App Store listing exists; `PUBLIC_BYTEWISE_APP_STORE_URL` / `_ID` set in the build

## App Store Connect

- **Privacy Policy URL:** https://dinsor.org/bytewise/privacy/
- **Support URL:** https://dinsor.org/bytewise/support/
- **Marketing URL:** https://dinsor.org/bytewise/
- **Privacy label:** Data Not Collected (no network access, no analytics).
- **Category:** Utilities.

## Sandbox build

Done: `mac-disk-analyser/scripts/bundle-appstore.sh` builds the sandboxed variant; see
`mac-disk-analyser/APPSTORE.md` for what differs and how to sign and submit. Before
submission, re-read the support and privacy pages against that build (folder permission
is asked once per folder; no Full Disk Access needed).

## Verification

```sh
bun run build
bun run preview
```

- [ ] `/bytewise/`, `/bytewise/support/`, `/bytewise/privacy/` load
- [ ] 375px and 1280px: no horizontal overflow; screenshot strip scrolls
- [ ] Links: support/privacy cross-links, mailto, Apple privacy
