# Perfect Sort — iOS IPA build

This repository contains the GitHub Actions workflow for building a signed iOS IPA from the original project archive.

## 1. Add the source archive

Upload the original `Perfect-Sort-iOS.zip` file to the repository root. Keep the filename exactly as shown. The ZIP must contain:

```
iOS/PerfectSort.xcodeproj
iOS/PerfectSort.xcodeproj/xcshareddata/xcschemes/PerfectSort.xcscheme
iOS/PerfectSort/...
```

The archive is not committed automatically by the workflow because it is a binary project upload.

## 2. Configure the Bundle ID

In Settings → Secrets and variables → Actions → Variables, create:

- `IOS_BUNDLE_ID`: the exact Bundle ID registered in the Apple Developer account and matching the provisioning profile.

The source project currently contains the placeholder `com.example.perfectsort`. The workflow overrides this at build time with `IOS_BUNDLE_ID`.

## 3. Add signing secrets

In Settings → Secrets and variables → Actions → Secrets, add:

- `APPLE_CERTIFICATE_P12_BASE64`: base64-encoded Apple Distribution certificate (.p12).
- `APPLE_CERTIFICATE_PASSWORD`: password used when exporting the .p12.
- `APPLE_PROVISIONING_PROFILE_BASE64`: base64-encoded App Store provisioning profile (.mobileprovision).
- `APPLE_TEAM_ID`: Apple Developer Team ID.

The provisioning profile must match the Bundle ID and include the app capabilities used by the project (including Game Center if enabled). Never commit certificates, profiles, passwords, API keys, or private keys to the repository.

## 4. Run the build

Open Actions → Build Perfect Sort IPA → Run workflow.

When successful, download the `PerfectSort-IPA` artifact from the workflow run. It contains the signed `.ipa`.

## Notes

- A signed App Store IPA requires an active Apple Developer Program membership and valid Apple signing assets.
- GitHub Actions uses a hosted macOS runner with Xcode; no local Mac is required for this workflow.
- This workflow builds and exports the IPA. It does not submit the app to App Store Connect.
