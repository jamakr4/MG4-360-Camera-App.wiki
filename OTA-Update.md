## Overview

The app can:

- check GitHub for the latest release
- compare the installed app version with the latest release version
- show OTA status in the Settings footer
- download the release APK into the vehicle's `Downloads` folder
- verify the downloaded APK via `SHA-256`
- launch the Android package installer so the user can confirm the update

The OTA flow is intentionally user-confirmed for installation. The app does not perform a silent install.

## User Flow

1. Open Settings.
2. The app checks GitHub `releases/latest`.
3. The footer shows one of these states:
   - `You are up to date`
   - `Update available: <version>`
   - `Tap to retry update check`
4. If an update is available and a valid hash asset exists, tapping the OTA tag starts the download flow.
5. If the car is currently on mobile data, the app shows a warning before downloading.
6. After the APK download completes, the app verifies the file hash.
7. Only after a successful integrity check does the `Install update` button appear.
8. Tapping `Install update` opens the Android package installer.

## Release Asset Requirements

Each OTA-capable GitHub release **must** publish both of these assets:

- `MG4-360-Camera-App-vX.Y-release.apk`
- `MG4-360-Camera-App-vX.Y-release.apk.sha256`

The `.sha256` file must belong to the exact signed APK that is uploaded as the release asset.
> There is an automation script as well that creates the hash (see below)

Example:

```text
MG4-360-Camera-App-v0.8-release.apk
MG4-360-Camera-App-v0.8-release.apk.sha256
```

The `.sha256` file content must be either:

```text
<sha256>
```

or:

```text
<sha256>  MG4-360-Camera-App-v0.8-release.apk
```

The second form is preferred.

## Important Rule

The SHA-256 hash must be generated **after signing** the APK.

If the hash is generated before signing, it will not match the final release file and OTA installation will be blocked.

## Release Build Automation

The repo includes a helper script:

- [[tools/build_sign_release.sh](https://claude.ai/Users/jan/Projekts/MG4-360-Camera-App/tools/build_sign_release.sh:1)](/Users/jan/Projekts/MG4-360-Camera-App/tools/build_sign_release.sh:1)

It does the following:

1. builds the release APK
2. signs it with the configured platform key
3. renames the output to a versioned release filename
4. generates the matching `.sha256` file

Run it from the project root:

```bash
./tools/build_sign_release.sh
```

Output files are written to:

```text
app/build/outputs/apk/release/
```

Example output:

```text
MG4-360-Camera-App-v0.8-release.apk
MG4-360-Camera-App-v0.8-release.apk.sha256
```
> These are the files that should be uploaded as GitHub release assets.

## Integrity Verification

The OTA flow uses `SHA-256` to validate the downloaded APK before offering installation.

### Check logic

- the app fetches the latest GitHub release metadata
- it finds the best matching `.apk` asset
- it looks for the matching hash asset
- after download, the app computes the local SHA-256 of the APK
- the local hash must exactly match the expected hash from the release asset

If the integrity check fails:

- installation is blocked
- the app shows an integrity failure message

## Behavior When Hash Asset Is Missing

If a release has a newer APK but no matching `.sha256` asset:

- the app still shows `Update available`
- tapping the OTA entry will not start the download
- the app instead explains that the hash asset is missing

This is intentional, so broken or incomplete releases are visible but cannot be installed through OTA.

## GitHub API Fallback — GitLab Mirror

The GitHub repository is mirrored to GitLab in near real-time. All commits and releases — including the `.apk` and `.apk.sha256` assets — are replicated automatically.

If the app cannot reach the GitHub API, it retries against the GitLab mirror before giving up. The fallback is transparent: the integrity check and install flow behave identically regardless of which source served the release.

### Fallback trigger conditions

The app falls back to GitLab if the GitHub request results in any of the following:

- non-2xx HTTP response (e.g. rate limit, server error)
- connection timeout
- network error or no connectivity to GitHub

### Source priority

```
1. GitHub  →  releases/latest  (primary)
2. GitLab  →  mirrored release  (fallback)
```

If both sources are unreachable, the footer shows `Tap to retry update check`.

### Mirror pipeline

The GitLab mirror is kept in sync via a pipeline that replicates commits and releases as they are pushed. No manual action is required — publishing a release on GitHub is sufficient.

> The release assets on GitLab are identical to those on GitHub. The SHA-256 hash is therefore valid regardless of which source is used for the download.

<img width="196" height="150" alt="ota_github_gitlab_mirror_pipeline" src="https://github.com/user-attachments/assets/6e88741f-c0bc-4f6a-b68e-57a6465b3612" />

> Image is AI generated


## Mobile Data Warning

Before starting an OTA download, the app checks the current network transport:

- Wi-Fi
- cellular
- ethernet
- offline/unknown

If the car is connected via cellular, the app shows a warning dialog before downloading, because the MG4 usually has a very limited included data plan of only 1gb per month.

## Installer Flow

After a verified download, the app uses:

- `FileProvider`
- `Intent.ACTION_INSTALL_PACKAGE`

to open the Android installer UI.

This means:

- the user still confirms installation manually
- the update stays compatible with normal Android package install behavior
- the app does not require silent-install behavior

## Troubleshooting

### OTA footer stays neutral

Possible causes:

- no internet connection
- GitHub API request failed and GitLab mirror also unreachable
- release has no APK asset
- release metadata is malformed

### OTA says update is available but does not start download

Possible cause:

- missing or invalid `.sha256` asset in the release

### Download finishes but `Install update` never appears

Possible causes:

- SHA-256 verification failed
- downloaded file path could not be resolved
- release hash does not match the final signed APK

### Installer does not open

Possible causes:

- head unit package installer restrictions
- invalid file provider URI
- downloaded APK no longer exists in `Downloads`