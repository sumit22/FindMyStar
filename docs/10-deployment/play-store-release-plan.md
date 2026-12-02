# Google Play Release Plan: FindMyStar 1.0.0 (Android)

How to get FindMyStar from its current state (debug APK, version 0.1.0) to a staged production
rollout on Google Play. The plan follows the process already used to ship Ishaan Panchang
(ThakurPrasad repo, `docs/store/play/RELEASE.md`): the Play Console steps are the same. The build
differs: Ishaan Panchang is an Expo app built and signed on EAS, while FindMyStar is a bare React
Native app with a Rust native library, built with Gradle locally or in
[release.yml](../../.github/workflows/release.yml) and signed with our own upload key.

**Owner** = whoever holds the Play Console login. **Dev** = whoever works in this repo. Nothing
in this document publishes anything by itself: every store action is a click in Play Console.

Status as of 2 December 2026: planned, nothing started.

---

## Contents

0. [Where we stand](#0-where-we-stand)
1. [Owner decisions (before any work)](#1-owner-decisions-before-any-work)
2. [Phase A: product blockers](#2-phase-a-product-blockers)
3. [Phase B: Android platform compliance](#3-phase-b-android-platform-compliance)
4. [Phase C: signing, versioning and the release build](#4-phase-c-signing-versioning-and-the-release-build)
5. [Phase D: store listing kit](#5-phase-d-store-listing-kit)
6. [Phase E: Play Console setup](#6-phase-e-play-console-setup)
7. [Phase F: internal testing](#7-phase-f-internal-testing)
8. [Phase G: production rollout](#8-phase-g-production-rollout)
9. [Phase H: after launch and later releases](#9-phase-h-after-launch-and-later-releases)
10. [Timeline](#10-timeline)
11. [Risks](#11-risks)
12. [Master checklist](#12-master-checklist)
13. [Troubleshooting](#13-troubleshooting)

---

## 0. Where we stand

Audit of the repo on 2 December 2026 against Play's requirements and against what Ishaan Panchang
needed.

| Area | State | Verdict |
|---|---|---|
| Signing config | [release-signing.gradle](../../mobile/android/release-signing.gradle) reads `keystore.properties` (git-ignored) or `FINDMYSTAR_UPLOAD_*` env vars | Ready; no keystore created yet |
| App Bundle | `bundle { language/density/abi split }`, `./gradlew bundleRelease` | Ready |
| R8 / shrinking | `minifyEnabled true`, `shrinkResources true`, keep rules for the bridge | Ready |
| Application id | `com.findmystar` in [app/build.gradle](../../mobile/android/app/build.gradle); docs say `com.findmystar.app` | **Decide** (permanent after first upload) |
| Version | `versionCode 1`, `versionName "0.1.0"` hardcoded; `mobile/package.json` 0.1.0 | **Fix** |
| Target API | `targetSdkVersion 35`, `compileSdkVersion 35`, AGP 8.8.0, RN 0.78.2 ([build.gradle](../../mobile/android/build.gradle)) | **Blocker**: Play requires API 36 for new apps since 31 Aug 2026 |
| 16 KB page size | Rust `.so` linked by NDK r27 without `max-page-size=16384` | **Blocker**: required for new apps targeting Android 15+ |
| Launcher icon | Manifest uses `@android:drawable/sym_def_app_icon`; all `mipmap-*` folders are empty | **Blocker** |
| Alarm notifications | `AlarmScheduler.bindNotifications()` is never called and no notification library is installed, so alarms never notify | **Blocker** (the Alarms tab does not do what it says) |
| AR camera | [ARScreen.tsx:565](../../mobile/src/screens/ARScreen.tsx#L565) shows a "Camera Preview" placeholder; no CAMERA permission; README promises a live camera feed | **Blocker** for the listing as written; decide scope |
| Pro purchase | [PurchaseProvider.tsx](../../mobile/src/purchase/PurchaseProvider.tsx) release stub always fails ("Purchases not yet available") | **Blocker**: a visible buy button that never works is a rejection reason; digital goods must use Play Billing |
| Permissions | INTERNET, ACCESS_FINE/COARSE_LOCATION, POST_NOTIFICATIONS, SCHEDULE_EXACT_ALARM | Review (§3.4) |
| CI release job | [release.yml](../../.github/workflows/release.yml) passes `secrets.ANDROID_KEYSTORE_PATH`, but no step writes the keystore file to the runner | **Fix** |
| Privacy policy URL | None exists | **Blocker** (Play requires one, even for offline apps) |
| Store texts and graphics | None | **To do** |
| Play developer account | SutraOS organization account exists (Ishaan Panchang) | Reuse (decision D1) |

---

## 1. Owner decisions (before any work)

Each decision changes the work below. Recommendations first.

| # | Decision | Options | Recommendation | Why |
|---|---|---|---|---|
| D1 | **Which Play developer account** | (a) the existing SutraOS Platforms Pvt Ltd organization account; (b) a new personal account | **(a)** | Already verified, no new US$25 fee, no D-U-N-S wait. Organization accounts are exempt from the rule that new personal accounts must run a closed test with **12 testers for 14 days** before production. Trade-off: the listing shows "SutraOS Platforms Pvt Ltd" as developer |
| D2 | **Application id** (cannot change after the first upload) | `com.findmystar` (code today) or `com.findmystar.app` (docs) | **`com.findmystar.app`** if `com.findmystar` is taken or you want room for more apps; otherwise either. First check `https://play.google.com/store/apps/details?id=<id>` returns "not found" | A Play id is unique worldwide and permanent. Changing `applicationId` only (keep `namespace "com.findmystar"`) avoids moving the Kotlin package |
| D3 | **App name** | "FindMyStar" | Search Play for "FindMyStar" / "Find My Star" first. Title suggestion: `FindMyStar: Sky & Star Finder` (29 chars) | Avoid clashing with an existing app. Keep "Find My" from looking like Apple's product name in graphics |
| D4 | **Monetisation in 1.0.0** | (a) free, Pro features unlocked or paywall hidden; (b) ship with Google Play Billing for `findmystar_pro_lifetime` and `findmystar_pro_monthly` | **(a) for 1.0.0, (b) in 1.1.0** | Play Billing adds a library, entitlement wiring with the Rust core, merchant account setup in Play Console, products, licence testers and a Data safety review. Shipping free first gets the app reviewed and live sooner. **Caveat**: "Free or paid" in Play Console is about the download price; in-app purchases can still be added later |
| D5 | **AR camera in 1.0.0** | (a) ship the sensor-guided arrow without a camera feed (dark sky background), and remove "live camera feed" from README and listing; (b) add the camera preview now (e.g. `react-native-vision-camera` + CAMERA permission) | **(a)** unless the camera is nearly done | The arrow and lock-on work from sensors alone. A placeholder box labelled "Camera Preview" must go either way |
| D6 | **Alarm notifications** | (a) implement local notifications (e.g. Notifee trigger notifications) and call `bindNotifications()` at start-up; (b) hide the Alarms tab for 1.0.0 | **(a)** | Alarms are a headline feature in the README; the scheduling logic already exists, only the OS binding is missing |
| D7 | **Support email and privacy-policy host** | Any mailbox you read; GitHub Pages from this repo, or a SutraOS-owned site | A role address (e.g. `support@<domain>`), not a personal mailbox. Host on GitHub Pages: `https://sumit22.github.io/FindMyStar/privacy-policy` | The email is shown publicly on the listing |
| D8 | **Countries** | India only, or worldwide | **Worldwide** | The app is offline and not region-specific (unlike Ishaan Panchang). Restrict only if support capacity is a concern |
| D9 | **Minimum Android version** | `minSdkVersion 24` (code) vs "Android 10+" (README, docs, minSdk 29) | Keep **24** and fix the README, or raise to 29 and keep the README | Make the code and the README say the same thing |

Record the answers in the table at the end of this section (edit this file) before starting Phase A.

| # | Answer | Date |
|---|---|---|
| D1 | | |
| D2 | | |
| D3 | | |
| D4 | | |
| D5 | | |
| D6 | | |
| D7 | | |
| D8 | | |
| D9 | | |

---

## 2. Phase A: product blockers

Play reviewers install the app and tap through it. Anything that looks broken or unfinished
risks rejection under the *Minimum functionality* and *Broken functionality* policies.

### A1. Alarm notifications (D6)

1. Add a local-notification library that supports scheduled (trigger) notifications on Android,
   e.g. `@notifee/react-native`.
2. Create an Android notification channel (e.g. `visibility-alerts`, importance high).
3. In `App.tsx` start-up, call `AlarmScheduler.bindNotifications(schedule, cancel)` with
   functions that create/cancel a timestamp trigger notification keyed by the alarm id.
4. Exact timing: use `AlarmManager` exact triggers only when
   `AlarmManager.canScheduleExactAlarms()` is true; otherwise fall back to inexact triggers and
   show a one-time hint linking to *Settings → Alarms & reminders* (§3.4).
5. Reboot: scheduled alarms are cleared on reboot. Re-schedule on `BOOT_COMPLETED` (Notifee can do
   this) or rely on the background task recalculation and accept the gap; document which.
6. Tests: a unit test that `createAlarm` calls the bound `schedule` with the right time; a manual
   test on a device with the screen off (§7.4).

### A2. AR screen (D5)

- Option (a): replace the "Camera Preview" placeholder with a proper sky background (star field
  or plain night gradient) and keep the arrow, lock-on and guide. Update README ("live camera
  feed") and the listing text.
- Option (b): add the camera library and `CAMERA` permission, request it when AR opens, handle
  denial (fall back to option (a)'s background). Add CAMERA to the permission review in §6.3.

### A3. Pro purchase (D4)

- Option (a), recommended: in release builds, either unlock all features or hide every entry
  point to `PurchaseSheet`. No price strings and no "Pro" lock icons anywhere in 1.0.0.
- Option (b): implement a `PlayBillingPurchaseAdapter` with `react-native-iap` (or Google Play
  Billing Library through a native module) behind the existing `PurchaseAdapter` interface; create
  the two products in Play Console (*Monetize → Products*); add licence testers; verify the
  purchase token and grant the entitlement in the Rust core. This needs a Play merchant account on
  the developer account (payments profile), which is a separate setup step for the owner.

### A4. Housekeeping

- Make sure `src/__dev__/DevSettingsPanel.tsx` is unreachable in release builds (`__DEV__` guard).
- Remove `android-apk/app-debug.apk` from the repo working tree if it is not meant to be there.
- README: make claims match 1.0.0 (camera, Android version, notifications).

**Exit criteria for Phase A:** a release build on a real phone where every tab works and nothing
says "placeholder", "not yet available" or shows a price that cannot be paid.

---

## 3. Phase B: Android platform compliance

### B1. Target API 36

Play has required `targetSdkVersion 36` (Android 16) for new apps and updates since
31 August 2026.

1. Preferred: upgrade React Native to a version whose template targets API 36 (0.81 or later),
   which also brings a matching Android Gradle Plugin (AGP) and Gradle. Follow the React Native
   Upgrade Helper diff from 0.78.2.
2. Minimal alternative: stay on RN 0.78.2, set `compileSdkVersion = 36`, `targetSdkVersion = 36`,
   `buildToolsVersion = "36.0.0"`, and raise AGP to a version that supports API 36 (check the
   AGP/API compatibility table). Check that every native dependency still builds.
3. **Edge-to-edge** is enforced on Android 16 (the opt-out is gone). Check every screen for
   content under the status and navigation bars; `react-native-safe-area-context` is already a
   dependency, so use `SafeAreaView` / insets where needed.
4. Run the full test suite, Detox e2e and a manual pass afterwards.

### B2. 16 KB memory page support

New apps targeting Android 15+ must have native libraries aligned for 16 KB pages.

1. Rust core: add to [core/.cargo/config.toml](../../core/.cargo/config.toml)
   ```toml
   [target.aarch64-linux-android]
   rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384"]
   ```
   (and the same for any other Android target you build). NDK r28+ aligns to 16 KB by default;
   with r27c the flag is required.
2. Third-party `.so` files (Hermes, React Native, Reanimated, others): recent versions ship
   16 KB-aligned libraries; the RN upgrade in B1 helps here.
3. Verify: Android Studio → *Build → Analyze APK* on the `.aab` shows no 16 KB alignment warning;
   or `zipalign -c -P 16 -v 4 app-release.apk` on an APK built from the bundle. Play Console also
   flags non-compliant bundles on upload.

### B3. ABIs

`abiFilters "arm64-v8a"` only. This meets Play's 64-bit requirement and covers practically all
phones in use, but excludes 32-bit-only devices (old budget phones) and x86 Chromebooks. Accept
for 1.0.0; revisit if Play Console's device catalogue shows many unsupported devices that matter.
The release-checklist line about armeabi-v7a/x86_64 should be updated to match.

### B4. Permissions review

Target set for 1.0.0, with the reason each is there:

| Permission | Keep? | Notes |
|---|---|---|
| `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` | Keep | Foreground only, used for rise/set and pointing. No background location: do **not** add `ACCESS_BACKGROUND_LOCATION` (it needs a Play declaration and video). The background task must use the last saved location, not a new fix |
| `POST_NOTIFICATIONS` | Keep (with A1) | Runtime request on Android 13+ already handled in `PermissionService` |
| `SCHEDULE_EXACT_ALARM` | Keep | Not granted by default on Android 14+ for new installs; the app must check `canScheduleExactAlarms()` and work without it. Do **not** switch to `USE_EXACT_ALARM`: Play restricts that to alarm-clock and calendar apps and asks for a declaration |
| `RECEIVE_BOOT_COMPLETED` | Add only if A1 re-schedules on boot | Normal permission, no declaration |
| `INTERNET` | **Remove** in release if nothing uses the network | The README promises "no network calls". Removing it makes the "No data collected" answer self-evident. Add `tools:node="remove"` in the main manifest (keep it in the debug manifest for Metro). If a library merges it back, check why |
| `CAMERA` | Only with D5 (b) | |

After the first upload, compare against *App bundle explorer → Permissions* (§7.3).

### B5. Background work

`react-native-background-fetch` uses JobScheduler/WorkManager; no foreground service, so no
foreground-service type declaration is needed. If a foreground service is ever added, Play asks
for a declaration and a video.

---

## 4. Phase C: signing, versioning and the release build

### C1. Upload key (owner, once)

```sh
keytool -genkeypair -v -storetype PKCS12 \
  -keystore release.keystore -alias findmystar \
  -keyalg RSA -keysize 2048 -validity 10000
```

- Put `release.keystore` in `mobile/android/app/` (the path in `keystore.properties` is resolved
  from the `app` module) and copy
  [keystore.properties.example](../../mobile/android/keystore.properties.example) to
  `mobile/android/keystore.properties` with the real passwords. Both stay out of git; check that
  `git status` does not list them (add `*.keystore` / `*.jks` to `.gitignore` if it does).
- **Back up** the keystore file and both passwords in a password manager. With Play App Signing
  (§7.1) a lost upload key can be reset through Play support, but that takes days.
- This is the **upload key**. Google holds the **app signing key** that users' devices see.

### C2. Entitlement key

`core/build.rs` reads `FINDMYSTAR_ENTITLEMENT_KEY` (64 hex characters) for release builds. Use the
same value locally and as the CI secret; keep it in the password manager next to the keystore.

### C3. Versioning

- `versionName` = semantic version from `mobile/package.json` (1.0.0 for the first release).
- `versionCode` = an integer that must go up with every upload to Play, on any track. Simple
  scheme: `major*10000 + minor*100 + patch` (1.0.0 → 10000), with a manual bump when a build is
  rejected or replaced. Or the CI run number, as in
  [android-deployment.md §6](android-deployment.md#6-version-strategy).
- Read both in [app/build.gradle](../../mobile/android/app/build.gradle) instead of hardcoding:

```groovy
def packageJson = new groovy.json.JsonSlurper().parseText(file("../../package.json").text)
def (maj, min, pat) = packageJson.version.tokenize('.').collect { it.toInteger() }

defaultConfig {
    versionName packageJson.version
    versionCode (System.getenv("VERSION_CODE")?.toInteger() ?: (maj * 10000 + min * 100 + pat))
}
```

- Bump `mobile/package.json`, `core/Cargo.toml` and `CHANGELOG.md` to 1.0.0 together.

### C4. Local release build

```sh
# 1. Catalog database
bash scripts/build-catalog.sh db/findmystar.db
mkdir -p mobile/android/app/src/main/assets
cp db/findmystar.db mobile/android/app/src/main/assets/findmystar.db

# 2. Rust core (arm64, 16 KB aligned via core/.cargo/config.toml)
source scripts/setup-ndk-env.sh
export FINDMYSTAR_ENTITLEMENT_KEY=<64 hex chars>
cargo build --manifest-path core/Cargo.toml --target aarch64-linux-android --release
mkdir -p mobile/android/app/src/main/jniLibs/arm64-v8a
cp core/target/aarch64-linux-android/release/libfindmystar_core.so \
   mobile/android/app/src/main/jniLibs/arm64-v8a/

# 3. Bundle
cd mobile/android
./gradlew clean bundleRelease
# -> app/build/outputs/bundle/release/FindMyStar-<versionCode>-release.aab
```

Check the bundle:

```sh
jarsigner -verify -verbose -certs app/build/outputs/bundle/release/*.aab   # signed with the upload key
bundletool build-apks --bundle=<aab> --output=app.apks --mode=universal \
  --ks=app/release.keystore --ks-key-alias=findmystar
bundletool install-apks --apks=app.apks   # install on a connected phone
```

Keep `app/build/outputs/mapping/release/mapping.txt` for every uploaded build (Play uses it to
deobfuscate crash stack traces), plus the unstripped `libfindmystar_core.so` for native symbols.

### C5. Fix the CI release job

In [release.yml](../../.github/workflows/release.yml), `android-release` job:

1. Add a step before `bundleRelease` that writes the keystore from a base64 secret:
   ```yaml
   - name: Decode upload keystore
     run: echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > mobile/android/app/release.keystore
   ```
   and set `FINDMYSTAR_UPLOAD_STORE_FILE: release.keystore` instead of the
   `ANDROID_KEYSTORE_PATH` secret.
2. Secrets to create (*GitHub → Settings → Secrets and variables → Actions*):
   `ANDROID_KEYSTORE_BASE64` (`base64 -w0 release.keystore`), `ANDROID_KEYSTORE_PASSWORD`,
   `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, `FINDMYSTAR_ENTITLEMENT_KEY`.
3. Pass `VERSION_CODE` if you choose run-number versioning.
4. Also upload `mapping.txt` as an artifact.
5. Tag `v1.0.0` to run it, or run it manually from the Actions tab. The job builds a
   **draft** GitHub release with the `.aab`.

**Exit criteria for Phase C:** a signed `.aab` for 1.0.0 that installs from `bundletool` on a real
phone, launches, and passes the smoke test in §7.4.

---

## 5. Phase D: store listing kit

Create `docs/store/play/` (same layout as Ishaan Panchang) with `listing.md`, `data-safety.md`
and `assets/`. The drafts below assume decisions D4 (a), D5 (a) and D6 (a); adjust if you chose
otherwise. Rules: no "best/#1/top" claims, no emoji, no ALL CAPS, no keyword lists, no prices in
the text or graphics, no competitor names.

### D1. Listing fields

| Field | Value |
|---|---|
| App name | `FindMyStar: Sky & Star Finder` (29 / 30 characters) |
| Default language | English (United States) – en-US; add English (India) and Hindi later if you translate |
| App or game | App |
| Free or paid | Free (permanent; in-app products can still be added) |
| Category | **Education** (alternative: Tools). Most star-finder apps sit in Education |
| Tags | Astronomy, Education, Science, Space (pick the closest from the Console list) |
| Contact email | decision D7 |
| Website | `https://github.com/sumit22/FindMyStar` or a project page |
| Privacy policy URL | decision D7 (§5.4) |

### D2. Short description (≤ 80 characters)

```text
Point your phone at the sky and find any star, planet or Messier object offline
```
(79 characters)

### D3. Full description (≤ 4,000 characters), draft

```text
FindMyStar guides your phone to any star, planet or deep-sky object, with an arrow that walks you there and locks on when you arrive. Everything is computed on your phone: it works in a dark field with no signal.

Find anything in the sky
• Search about 620 objects: the Sun, Moon and planets, around 500 bright stars and all 110 Messier objects
• Follow the arrow until the target is locked, with sub-degree precision
• See what is visible right now from where you are

Know when to look
• Set an alert for any object and get a notification shortly before it rises above your horizon
• Rise, set and transit times for your exact location, including objects that never set or never rise

Precise, and private
• Positions from VSOP87 planetary theory and the Hipparcos and Messier catalogues, with atmospheric refraction
• Results checked against USNO and JPL Horizons reference data
• No account, no ads, no analytics, no network access: your location never leaves your phone

Made for observers
• Dark interface that keeps your night vision
• Works fully offline, anywhere

FindMyStar is open source under the MIT licence.
```

Before submitting, check every line against what 1.0.0 actually does (camera, alerts, object
count, dark interface).

### D4. Graphics (`docs/store/play/assets/`)

| Play field | Spec | Content |
|---|---|---|
| App icon | 512×512 PNG, 32-bit, ≤ 1 MB, no rounded corners (Play applies the mask) | Same art as the launcher icon |
| Launcher icon (in the app) | Adaptive icon: `mipmap-anydpi-v26/ic_launcher.xml` with foreground + background layers, plus PNG fallbacks in every `mipmap-*` density, and a monochrome layer for themed icons | Generate with Android Studio *Image Asset* from one SVG; set `android:icon="@mipmap/ic_launcher"` and `android:roundIcon="@mipmap/ic_launcher_round"` in the manifest |
| Feature graphic | 1024×500 PNG/JPEG, no transparency | Name + one line ("Find any star, planet or Messier object"), night-sky art. No device frames, no prices |
| Phone screenshots | 2–8, PNG/JPEG, sides 320–3840 px, long side ≤ 2× short side; 4+ at 1080 px or wider makes the app eligible for more Play placements | 1 Search with "Visible Now"; 2 AR arrow pointing; 3 target locked; 4 object details with rise/set; 5 alarms list; 6 settings |
| Tablet screenshots | Optional unless you declare tablet support | Skip for 1.0.0 |

Take screenshots from a **release** build (no dev menu, no debug banners) on a 1080×2400 or
1080×2160 emulator or phone, at night-mode settings that look good on a white Play page.

### D5. Privacy policy

Even "no data collected" apps need a public policy URL. Write `docs/privacy-policy.md` (or a
page on a SutraOS site) stating, consistently with the Data safety form:

- who publishes the app (developer name from D1) and a contact email (D7);
- location is used on the device only, to compute positions and rise/set times; it is not sent
  anywhere and not stored off the device;
- no account, no ads, no analytics, no crash-reporting SDK, no advertising ID, no network access;
- notifications are local, scheduled on the device;
- app data (alarms, preferences, cache) stays on the device and is deleted on uninstall;
- children: not directed at children under 13;
- effective date, and that the policy will be updated before any version that changes this
  (e.g. purchases in 1.1.0: Google processes payments under its own policy).

Hosting on GitHub Pages: *Settings → Pages → Deploy from branch → main, /docs*, then the URL is
`https://sumit22.github.io/FindMyStar/privacy-policy` (Jekyll renders the Markdown). That
publishes every page in `docs/`, which is fine for this public repo. Check the URL loads
**before** submitting. Also link it from the app's Settings screen.

### D6. Release notes (≤ 500 characters)

```text
The first version of FindMyStar: find any star, planet or Messier object with a guiding arrow, see what is visible now, and get alerts before objects rise. Fully offline, no account, no ads, no tracking.
```

---

## 6. Phase E: Play Console setup

All in Play Console with the owner's login, in the account chosen in D1.

### E1. Create the app

*Home → Create app*: name (D3), default language en-US, **App**, **Free**, accept the Developer
Program Policies and US export laws declarations.

### E2. Store listing

*Grow users → Store presence → Main store listing*: paste §5.1–§5.3, upload §5.4 graphics.
*Store settings*: category, tags, contact details.

### E3. App content (*Policy and programs → App content*)

Every item must be complete (green) before a release can go to review.

| Item | Answer for 1.0.0 |
|---|---|
| Privacy policy | URL from §5.5 |
| App access | **All functionality is available without special access** (no login) |
| Ads | **No, my app does not contain ads** |
| Content rating (IARC questionnaire) | Category **Reference, News, or Educational**. All content questions No (violence, sexuality, language, drugs, gambling). Users interact or exchange content: **No**. Shares the user's location with other users: **No**. Digital purchases: **No** (D4 a). Unrestricted web: **No**. Expected: **PEGI 3 / ESRB Everyone / IARC 3+** |
| Target audience | **13–15, 16–17, 18+**. Appeals to children: **No**. Keeping under-13 out avoids the Families policy requirements. (If you want 6–12 for an educational astronomy app, the Families policy and its SDK rules apply: decide deliberately) |
| News app | No |
| Data safety | See below |
| Government app | No |
| Financial features | None |
| Health | Not a health app |
| Advertising ID | **No** (no ads SDK; make sure no dependency adds `com.google.android.gms.permission.AD_ID`) |
| Exact alarms | No declaration needed for `SCHEDULE_EXACT_ALARM` (only `USE_EXACT_ALARM` needs one) |
| Foreground service, background location, photo/video, health permissions | None declared |

**Data safety form** (holds only if INTERNET is removed or genuinely unused, §3.4):

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **No**. Location is processed only on the device; Play does not count on-device processing as collection |
| Data encrypted in transit | Not applicable (nothing is transmitted) |
| Account creation | My app does not allow users to create an account |
| Data deletion | Not applicable; all data is deleted on uninstall |

This gives the "No data collected" label. If 1.1.0 adds Play Billing, re-check the form
(purchase history is handled by Google Play; usually still not "collected by the app", but
review it then).

### E4. Countries and pricing

*Test and release → Production → Countries/regions*: per D8. Pricing stays Free.

---

## 7. Phase F: internal testing

### F1. First upload

1. *Test and release → Testing → Internal testing → Create new release.*
2. **Play App Signing**: choose **"Use Google-generated key"** (recommended). Our key stays the
   upload key.
3. Upload the `.aab` from §4. The **first upload must be manual** (the Play Developer API only
   works for an app that already has a bundle).
4. Release name `1.0.0 (10000)`, release notes from §5.6, *Save → Review release → Start rollout
   to internal testing*.
5. Upload `mapping.txt` and native debug symbols for the bundle in *App bundle explorer* if Play
   warns about them.

### F2. Testers

Create an email list (owner, dev, a few friends with different phones, ideally one Android 16, one
Android 14 and one older Android 10/11). Share the opt-in link; testers install from Play. Internal
testing has no review and is available within minutes.

### F3. Automated checks

- *App bundle explorer → (version) → Permissions*: exactly the set from §3.4.
- *Pre-launch report* (runs automatically on Firebase Test Lab devices): no crashes, no
  accessibility errors worth fixing, no security warnings. Pre-launch crawlers cannot grant the
  location prompt sensibly; check that the app does not crash when location is denied.
- Play Console warnings on the bundle: target API, 16 KB alignment, deobfuscation file.

### F4. Smoke test on a Play-installed build (signed with Google's key)

1. Fresh install → permissions flow: location granted; then repeat with location denied (the app
   explains and does not crash).
2. Search → "Visible Now" fills in; search "Jupiter", "M31", "Vega".
3. AR: the arrow points sensibly outdoors; lock-on triggers; calibration hint appears when the
   compass is poor.
4. Alarms: create an alarm for an object rising in ~20 minutes with "notify 15 minutes before";
   lock the phone; the notification arrives on time. Repeat with *Alarms & reminders* permission
   turned off (inexact fallback, no crash).
5. Airplane mode: everything still works.
6. Reboot the phone: alarms still fire (or are re-scheduled by the background task, per A1).
7. Rotate, background/foreground, kill and reopen: no crash, state restored.
8. *Settings → Apps → FindMyStar → Permissions*: only the expected ones.
9. Android 16: no content under the status or navigation bar.
10. Release build has no dev menu and no developer settings panel.

Fix, bump `versionCode`, re-upload as needed. **Exit criteria:** two consecutive days of tester
use with no crashes in *Android vitals* / the pre-launch report.

---

## 8. Phase G: production rollout

1. *Test and release → Production → Create new release → Add from library* (the tested bundle),
   release notes.
2. Rollout percentage **20 %** → *Review release → Send for review*. A first review for a new app
   can take up to about a week; answer any policy email from the Console inbox promptly.
3. After approval, watch *Android vitals* (user-perceived crash rate, ANR rate) and reviews for
   2–3 days, then raise to 50 %, then 100 % (*Production → Releases → Manage rollout*).
   **Halt the rollout** if the user-perceived crash rate goes over about 1 % or ANRs over about
   0.5 %.
4. Tag the commit: `git tag android-v1.0.0+10000 && git push origin android-v1.0.0+10000` (or the
   `v1.0.0` tag that also triggers the CI release).

---

## 9. Phase H: after launch and later releases

- README: add the Google Play badge and link
  (`https://play.google.com/store/apps/details?id=<D2 id>`). CHANGELOG: date the 1.0.0 entry.
- Reply to early reviews; watch the support mailbox.
- **Later releases:** bump `mobile/package.json` (and `versionCode` if not automatic), update
  CHANGELOG, build, upload to internal testing, smoke test, promote to production with a staged
  rollout.
- **Automated upload (optional, after the first manual upload):** create a Google Cloud service
  account, grant it *Release manager* for this app only in Play Console (*Users and
  permissions*), store its JSON key as a GitHub secret, and add an upload step to `release.yml`
  (e.g. `r0adkll/upload-google-play` to the **internal** track as a **draft**, with the mapping
  file). Promote to production by hand.
- **1.1.0 (if D4 a):** Play Billing for the two Pro products; this changes the content rating
  answer (digital purchases: Yes), the listing ("In-app purchases" label is automatic), the
  privacy policy, and possibly Data safety.
- **iOS** follows separately ([ios-deployment.md](ios-deployment.md)).

---

## 10. Timeline

Rough, for one developer working part-time; the long poles are Google's review and the target-API
upgrade.

| Week | Work |
|---|---|
| 1 | Owner decisions (§1). Phase A (notifications, AR screen, paywall) |
| 2 | Phase B (API 36 / RN upgrade, 16 KB, permissions, edge-to-edge). Icon and graphics |
| 3 | Phase C (keystore, versioning, CI fix, release build). Phase D (listing, privacy policy on GitHub Pages). Phase E (Play Console forms) |
| 3–4 | Phase F internal testing, fixes |
| 4–5 | Phase G: production review (up to ~1 week for a new app), staged rollout |

---

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Rejection for broken or unfinished features (placeholder camera, failing purchase, silent alarms) | High if Phase A is skipped | Review restarts, days lost | Phase A exit criteria; check every screen in a release build |
| RN/AGP upgrade for API 36 breaks native modules (`react-native-sqlite-storage`, `react-native-sensors`, background fetch) | Medium | Days of work | Upgrade on a branch first; run Detox e2e; replace unmaintained libraries if needed |
| 16 KB alignment missed in a third-party `.so` | Medium | Upload blocked | Check with APK Analyzer before upload; upgrade the library |
| Exact alarms denied by default on Android 14+ | Certain on new installs | Alerts late by minutes | Inexact fallback + one-time hint (A1) |
| Upload key lost | Low | Upload blocked for days | Password-manager backup (C1); Play App Signing allows an upload-key reset |
| Application id or name already taken | Low–medium | Rename late | Check in D2/D3 before any listing work |
| Data safety answer wrong (e.g. a library sends data) | Low | Policy strike | Remove INTERNET; review merged manifest and dependencies before declaring "No data collected" |
| Pre-launch report crashes on location denial | Medium | Delays | Test denial paths (F4.1) |

---

## 12. Master checklist

Copy into an issue or tick here.

**Decisions**
- [ ] D1–D9 recorded in §1

**Phase A: product**
- [ ] Local notifications bound; alarm fires with screen off
- [ ] AR placeholder removed (or camera implemented)
- [ ] Paywall hidden/unlocked (or Play Billing working with licence testers)
- [ ] Dev settings unreachable in release
- [ ] README claims match 1.0.0

**Phase B: platform**
- [ ] `targetSdkVersion 36`, `compileSdkVersion 36`, matching AGP/RN
- [ ] Edge-to-edge checked on Android 16
- [ ] Rust `.so` and all native libs 16 KB-aligned
- [ ] Permissions match §3.4 (INTERNET removed in release; no background location; no AD_ID)
- [ ] Exact-alarm denial handled

**Phase C: build**
- [ ] Upload keystore created and backed up; entitlement key backed up
- [ ] `keystore.properties` and keystore not tracked by git
- [ ] versionName/versionCode from `package.json`; versions bumped to 1.0.0 everywhere
- [ ] Launcher icon (adaptive + monochrome) in place
- [ ] `bundleRelease` signed `.aab` installs via bundletool
- [ ] `release.yml` keystore decode step + secrets; CI build green
- [ ] `mapping.txt` archived

**Phase D: listing kit**
- [ ] `docs/store/play/listing.md`, `data-safety.md`, `assets/`
- [ ] 512 icon, feature graphic, 4–8 phone screenshots
- [ ] Privacy policy live at its URL and linked in the app

**Phase E: Play Console**
- [ ] App created in the D1 account with the D2 id
- [ ] Store listing complete
- [ ] All App content items green
- [ ] Countries set

**Phase F: internal testing**
- [ ] Play App Signing (Google-generated key) enrolled
- [ ] First `.aab` uploaded manually
- [ ] Permissions in App bundle explorer as expected
- [ ] Pre-launch report clean
- [ ] Smoke test F4 passed on a Play-installed build

**Phase G: production**
- [ ] Release sent for review at 20 %
- [ ] Approved; vitals watched; 50 % → 100 %
- [ ] Commit tagged; README badge; CHANGELOG dated

---

## 13. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Play: "You need to use a different version code" | That `versionCode` was already uploaded (any track). Bump it and rebuild |
| Play: "Your app currently targets API level 35" | Phase B1 not done |
| Play: 16 KB page size warning or block | A native library is 4 KB-aligned: rebuild the Rust core with the linker flag; upgrade the third-party library |
| Play: "The Android App Bundle was not signed" / wrong key | `keystore.properties` missing or empty passwords: `release-signing.gradle` falls back to empty values. Check `jarsigner -verify` |
| Play: "Upload certificate does not match" | The bundle was signed with a different key from the first upload. Use the original upload key, or request an upload-key reset in *App integrity* |
| CI: `Keystore file ... not found` | The decode step (C5) is missing or the secret is empty |
| App crashes at start in release only | R8 removed something the bridge needs: check `proguard-rules.pro` keeps `com.findmystar.**` natives and RN classes; reproduce with `./gradlew installRelease` |
| `UnsatisfiedLinkError: findmystar_core` | `libfindmystar_core.so` missing from `jniLibs/arm64-v8a` at build time, or built for the wrong target |
| Alarms arrive late | Exact alarms not granted (Android 14+): expected fallback; the hint should point the user to *Alarms & reminders* |
| Data safety rejected ("app transmits data") | Something uses the network: check the merged manifest for INTERNET and the dependencies for SDKs that send data |

---

## Related documents

- [Android Deployment](android-deployment.md): build configuration reference
- [Release Checklist](release-checklist.md): per-release procedure (both platforms)
- [Version Strategy](version-strategy.md)
- [Security](../SECURITY.md): privacy and data-handling claims the Data safety form must match
