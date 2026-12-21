# Release checklist — pending metadata updates

App Store Connect metadata URLs (Support URL, Privacy Policy URL) can only be edited
when submitting a **new app version**. These updates are deferred to the next release
of each app. Nothing is broken in the meantime:
- WindRunner's old `/privacy/` path still works — it 301/redirects to `/windrunner/privacy/`.
- Old `wildboar-studio.github.io/...` URLs auto-redirect to the custom domain.

## Do on the next WindRunner version
- [ ] Support URL → `https://wildboarstudios.io/support/`
- [ ] Privacy Policy URL → `https://wildboarstudios.io/windrunner/privacy/`
- [ ] Marketing URL → `https://wildboarstudios.io`  (this is what AdMob's crawler reads
      to verify app-ads.txt — there is NO developer-URL field inside AdMob itself)

## Do on the next Selah version
- [ ] Support URL → `https://wildboarstudios.io/support/`
- [ ] Privacy Policy URL → `https://wildboarstudios.io/selah/privacy/`
- [ ] Marketing URL → `https://wildboarstudios.io`

## Before Flip Fall / YapIt first release
- [ ] Finalize the draft privacy policies (`/flipfall/privacy/`, `/yapit/privacy/`)
      — remove the "Draft — pending release" note once reviewed.
- [ ] Flip Fall: create an app icon (AppIcon.appiconset is currently empty) and swap
      the placeholder on the website's app card.
- [ ] Set Support URL `https://wildboarstudios.io/support/` and the matching Privacy
      URL for each new app.
- [ ] Add the new app's App Store link to the website app card (replace "Coming soon").

## Before ClassTrack first public release
- [x] Privacy policy (`/classtrack/privacy/`): draft note removed 2026-12-17 after checking it against the iOS build (no accounts/server, on-device speech on iPhone/iPad, iCloud backup row, children's statement). Legal review of the Children's Privacy wording is still recommended.
- [x] Terms of Service (`/classtrack/terms/`): draft note removed 2026-12-17 (owner decision); store wording updated for the App Store release. No separate legal review was done on the minors/consent, Colorado venue and liability-cap text.
- [ ] Google Play Console: Privacy policy URL → `https://wildboarstudios.io/classtrack/privacy/`;
      contact/support → `https://wildboarstudios.io/support/` (support@wildboarstudios.io).
- [ ] If ClassTrack ships on iOS: Support URL + Privacy URL as for Selah, and confirm the
      Apple rows in the privacy policy match the iOS build.
- [x] Add the Google Play link to the website app card (done; `com.wildboar.classtrack`).
- [ ] When the iOS build ships, add the App Store link to the ClassTrack card.

## Before EZ Slumber first release (Google Play internal testing first)
- [ ] Google Play Console: Privacy policy URL → `https://wildboarstudios.io/ezslumber/privacy/`;
      support → `https://wildboarstudios.io/ezslumber/support/` (support@wildboarstudios.io).
- [ ] Re-check the privacy policy against the release build (permissions table, Free Library
      = only network use, no analytics/ads; Android backup of settings).
- [ ] When it's live: swap the "Coming soon" badge for the store link(s) on the homepage card.

## Other (whenever convenient)
- [ ] AdMob: after the marketing URLs above are live on a new version, open AdMob →
      Apps → View all apps → app-ads.txt → expand the app → "Check for updates" to
      force a re-crawl (it verifies against the store's marketing URL; no URL field
      exists inside AdMob).
- [ ] Google Search Console: add property + submit `sitemap.xml`.
- [ ] Optionally tighten DMARC from `p=none` once reports confirm mail passes.
