# OTA release, download and verification pipeline
 
The app checks GitHub and the configured GitLab mirror, selects release metadata, downloads an APK, compares its bytes with the expected SHA-256 and hands off installation to Android. Source: `ota/OtaReleaseFetcher`, `OtaReleaseAssets`, `OtaUpdateManager`, `OtaApkVerifier` and `OtaController`.
 
> **Installation is always user-confirmed.** The app never performs a silent install.
 
---
 
## How It Works
 
| Step | What happens |
|------|--------------|
| 1 | Open **Settings** — the OTA controller starts a release check immediately |
| 2 | The update badge shows the current state (see below) |
| 3 | If an update is available, tap the badge to start the download |
| 4 | A warning is shown if the connection is metered (cellular) |
| 5 | After download, the APK is verified via SHA-256 |
| 6 | Only after a successful integrity check does **Install update** appear |
| 7 | Tapping **Install update** opens the Android package installer |
 
### Badge States
 
| Badge | Meaning |
|-------|---------|
| `Checking for updates…` | Check in progress |
| `You are up to date` | Installed version matches latest release |
| `Update available: <version>` | A newer release is ready to download |
| `Tap to retry update check` | Both sources failed; tap to retry |
 
---
 
## Release Source Logic
 
The app queries **both** GitHub and the GitLab mirror on every check so it can show per-source health in the Update section.
 
**Priority:**
 
```
1. GitHub   (primary)
2. GitLab   (fallback)
```
 
- GitHub is preferred when it returns successful release metadata with an APK download URL. This is not a rule that the numerically newest release from either host always wins.
- GitLab is the fallback when GitHub has no usable release result; each source still reports its own status.
- If both fail, the badge falls back to `Tap to retry update check`.
Release selection excludes drafts and respects the saved **Allow beta updates** setting; prerelease/version parsing uses the source-specific metadata. A local experimental build is not automatically an uploaded OTA release.

The source status rows in the Update section show:
- ✅ green checkmark — source available
- ❌ red cross — source unavailable
---
 
## Release Asset Requirements
 
Every OTA-capable release **must** include both of these assets:
 
```
MG4-360-Camera-App-vX.Y-release.apk
MG4-360-Camera-App-vX.Y-release.apk.sha256
```
 
### `.sha256` File Format
 
Either of the following formats is accepted:
 
```text
<sha256>
```
 
```text
<sha256>  MG4-360-Camera-App-vX.Y-release.apk
```
 
The second form (with filename) is preferred.
 
The app also accepts a `SHA256SUMS` file as a fallback if it contains a matching entry for the APK filename.
 
> ⚠️ **Critical:** The SHA-256 hash must be generated **after** signing the APK. A hash generated before signing will not match the uploaded file and OTA installation will be blocked.
 
---
 
## Release Build Automation
 
Use the helper script to build, sign, and hash the release in one step:
 
```bash
./tools/build_sign_release.sh
```
 
The script:
1. Builds the release APK
2. Signs it with the configured platform key
3. Renames the output to the versioned release filename
4. Generates the matching `.sha256` file from the **signed** APK
Output files are written to:
 
```
app/build/outputs/apk/release/
```
 
Publishing requires both the signed APK and matching checksum. The configured app-repository workflow is intended to copy release assets to GitLab; that depends on the workflow and external credentials succeeding. Running the build helper only prepares local files, and does not upload or publish anything.
 
---
 
## GitLab Mirror Pipeline
 
The mirror workflow (`.github/workflows/mirror-to-gitlab.yml`) runs two jobs:
 
| Job | What it does |
|-----|-------------|
| `mirror` | Mirrors branches and tags to GitLab |
| `mirror-release` | Recreates the GitHub release on GitLab and uploads all release assets |
 
With correctly configured credentials and successful jobs, app repository branches/tags and published release assets are mirrored by those jobs. This is not proof of a successful mirror run. The separate GitHub **wiki Git repository** is not included merely because the app repository is mirrored.
 
---
 
## Download & Storage
 
OTA APKs are staged in the app's own external storage directory (`ota_updates/`), **not** in the public Downloads folder. This means:
 
- The updater does not stage its normal downloads directly in public Downloads; that location choice alone is not an authenticity guarantee.
- The app cleans up old staged files before starting a new download.
- Public files outside the staging directory are never touched by OTA cleanup.
---
 
## Integrity Verification
 
After download, the app computes the local SHA-256 of the staged APK and compares it against the expected hash from the release asset.
 
- The app prefers `DownloadManager.openDownloadedFile()` for file access and retries a few times before failing.
- Installation is only enabled when the computed hash **exactly** matches the expected hash.
**If verification fails:**
- The **Install update** button stays hidden.
- The dialog shows an integrity failure message.
- The failed staged file is replaced or cleaned on the next OTA download.
### Missing Hash Asset
 
If a release contains a newer APK but no valid `.sha256` asset:
- The app still shows `Update available`.
- Tapping the OTA entry will **not** start the download.
- The app explains that the SHA-256 asset is missing.
This is intentional — incomplete releases stay visible but cannot be installed through OTA.
 
---
 
## Mobile Data Warning
 
Before downloading, the app checks the active network transport. A warning is shown when:
- The active transport is **cellular**, or
- The network is **metered** and not recognized as Wi-Fi or ethernet.
This protects the limited data plan included with the MG4 SIM.
 
---
 
## Troubleshooting
 
| Symptom | Likely cause |
|---------|-------------|
| Badge stays at `Tap to retry` | No internet, both sources unreachable, or malformed release metadata |
| Update shown but download never starts | Missing or invalid `.sha256` asset |
| Download finishes but **Install update** never appears | SHA-256 mismatch — hash may have been generated before signing |
| Installer does not open | Head unit package installer restriction, invalid FileProvider URI, or staged APK no longer exists |

## Integrity is not independent publisher authentication

A SHA-256 comparison establishes that the downloaded bytes match the expected metadata; it does not independently authenticate a compromised release source. Android's installer applies its own package/signature/shared-UID rules. The project's public platform test keys are not secret publisher credentials or a universal firmware-access guarantee. [Build/signing boundary](Installing-modified-APKs)

OTA UI, storage and hash tests cannot establish that an experimental vehicle build is safe. Keep [issue and report history](Critical-bugs), including resolved reports, and the actual uploaded release state separate from a successful local build.
