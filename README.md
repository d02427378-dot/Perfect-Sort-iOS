# Perfect Sort — unsigned iOS IPA

This repository builds an **unsigned iOS IPA** from the original Xcode project archive. No paid Apple Developer Program membership, certificate, provisioning profile, or App Store Connect key is needed to compile the IPA.

## Source archive

The source archive is stored at the repository root as `Perfect-Sort-iOS.zip`. It must contain:

```
iOS/PerfectSort.xcodeproj
iOS/PerfectSort.xcodeproj/xcshareddata/xcschemes/PerfectSort.xcscheme
iOS/PerfectSort/...
```

## Build

1. Open the **Actions** tab.
2. Select **Build Perfect Sort IPA**.
3. Open the latest workflow run.
4. When it succeeds, download the **PerfectSort-unsigned-IPA** artifact.
5. The artifact contains `PerfectSort-unsigned.ipa`.

The workflow uses a hosted macOS runner and Xcode. It compiles for the physical iOS device SDK with code signing disabled, then packages the built app in the standard `Payload/PerfectSort.app` IPA structure.

## Important: installation and App Store distribution

This artifact is **unsigned**. It is not installable directly on an iPhone and cannot be submitted to TestFlight or the App Store as-is. Installing on a personal device requires signing the app with a development provisioning profile. Apple documents a free Personal Team option in Xcode for testing on personal devices; those provisioning profiles expire after 7 days and need to be renewed.

Publishing through the App Store or TestFlight requires Apple Developer Program membership and valid distribution signing assets.

## Project

- Xcode project: `iOS/PerfectSort.xcodeproj`
- Scheme: `PerfectSort`
- Workflow: `.github/workflows/build-ios-ipa.yml`
