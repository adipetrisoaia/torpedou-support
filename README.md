# torpedou-support

Support page, privacy policy and the remote `legal.json` for the Torpedou iOS and Android apps.
Published with GitHub Pages at `https://adipetrisoaia.github.io/torpedou-support/` (the URLs in
`TorpedouCore/AppLinks.swift` and `LegalInfoStore.remoteURL`).

- `index.html`: support page and FAQ (Romanian, then English).
- `privacy.html`: privacy policy (Romanian, then English), effective 2026-12-23, with an Android section.
- `style.css`: shared styles; light and dark via `prefers-color-scheme`. No JavaScript, no external fonts, no analytics.
- `v1/legal.json`: the "Ce spune legea" text the app fetches at most once every 7 days.

## Publish before App Review (review C2)

The site must be live before the app is submitted: App Review opens the privacy and support URLs.
Publishing is an external step that needs Adrian's OK (release checklist, external step 2):

1. Copy the contents of this folder to the root of the `torpedou-support` repository and enable GitHub Pages.
2. Check that each URL answers 200:
   ```sh
   curl -I https://adipetrisoaia.github.io/torpedou-support/
   curl -I https://adipetrisoaia.github.io/torpedou-support/privacy.html
   curl -I https://adipetrisoaia.github.io/torpedou-support/v1/legal.json
   ```

## Keep `v1/legal.json` in sync (review M7)

`v1/legal.json` must be byte-identical to `TorpedouKit/Sources/TorpedouCore/Resources/legal.json`.
`LegalSiteCopyTests` (TorpedouCoreTests) fails when they differ, so change both in the same commit.
The app replaces its bundled text only when the remote `version` is higher, and only if every source URL is https.

## Privacy policy facts

When the app changes, re-check the policy against the code: what syncs through CloudKit, what the wallet seals
(`WalletRepository`, `WalletCrypto`), what the widget and notifications show (`VehicleLabel` `.short`: the plate or
the last 6 VIN characters), and that `LegalInfoUpdater` is still the only network request of our own.
Update the effective date when the text changes.
