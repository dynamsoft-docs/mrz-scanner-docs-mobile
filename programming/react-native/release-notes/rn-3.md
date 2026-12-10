---
layout: default-layout
title: React Native Release Notes v3.x - Dynamsoft MRZ Scanner
description: This is the release notes page of Dynamsoft MRZ Scanner for React Native SDK v3.x.
keywords: release notes, React Native, version 3.x,
needAutoGenerateSidebar: true
needGenerateH3Content: false
noTitleIndex: true
---

# Release Notes for React Native SDK - 3.x

## 3.6.2000 (TBD)

The version jumps from 3.4.1310 to 3.6.2000 to align with the native MRZ Scanner and Dynamsoft Capture Vision.

> [!IMPORTANT]
> - **The minimum iOS version is now 16.0** (was 13.0), as required by the scanner's Core ML models.
> - **`dynamsoft-capture-vision-react-native` must be exactly 3.6.2000.**
>
> On iOS, existing apps also need a one-time `pod update`. See the [Upgrade Guide](../user-guide/upgrade.md).

### New

- **Per-field MRZ validation**: `MRZData.getFieldValidationStatus(fieldName)` returns `VS_NONE`, `VS_SUCCEEDED` or `VS_FAILED` for a field's check digit. The package exports `EnumValidationStatus` and the `MRZValidatedField` type of accepted names.
  - **Behavior change**: scans that fail check-digit validation are now returned with their status instead of discarded.
- **Camera permission handling**: the scanner never opens the camera without access, and offers a way to grant it when it's unavailable.
  - New `EnumErrorCode`: `EC_CAMERA_PERMISSION_DENIED` (1001) and `EC_CAMERA_PERMISSION_RESTRICTED` (1002).
  - New `MRZScanConfig.isCameraPermissionPromptEnabled` (default: `true`) turns off the scanner's own prompt.
- **Scanning progress indicator**: prompts the user to hold the device steady while frames are processed.
- **Flip document prompt**: asks the user to flip TD1 and TD2 IDs whose portrait is on the other side.
- **New Architecture**: the native module is now a TurboModule, as in Capture Vision React Native 3.6.2000. Apps on the old architecture keep working.

### Fixes & Improvements

- Upgraded the native MRZ Scanner and Capture Vision to 3.6.2000, including a CVE fix and crash fixes.
- The scan region is now the guide frame; with the frame hidden, the whole preview is scanned.
- Fixed small documents going undetected.
- Supports React Native 0.87 and later: iOS builds no longer fail with "'RCTEventEmitter.h' file not found".
- `MRZScanner.launch`:
  - always resolves with a result, never `null`;
  - no longer opens a second scanner on a repeated call, and returns the running scan instead;
  - returns an `RS_EXCEPTION` result instead of never settling when the scanner can't open.
- `templateFile` accepts inline JSON with leading whitespace, and an empty `license` is treated as not set.
- `templateNodeRequire` is typed `object`, matching what `require('./template.json')` returns.
- `MRZData` values match across platforms: absent `personalNumber`, `optionalData1` and `optionalData2` are `undefined` instead of `null`, and the other string fields are never `null` on Android.
- iOS: the scanner closes itself from its own result, so it no longer dismisses a screen the app opened on top; results arrive sooner because each image is encoded once.
- Android: each result's native image buffers are released as soon as the result is converted.

> [!NOTE]
> Apps built with Xcode 27 must adopt the iOS UIScene lifecycle. See the [MRZ Scanner User Guide](../user-guide/index.md).

## 3.4.1310 (05/20/2026)

### Fixes & Improvements

- Improved compatibility with devices running kernels that use a 16 KB memory page size.
- Addressed intermittent crash and hang conditions encountered in certain runtime scenarios.

## 3.4.1300 (04/28/2026)

### New

- **Image results**: `MRZScanResult` now returns captured images alongside the parsed MRZ data. Five new properties are exposed on the result, each typed as `ImageSourcePropType` so it can be passed directly to a React Native `<Image>` element via its `source` prop:
  - `mrzSideDocumentImage` — a cropped and perspective-corrected image of the side containing the MRZ. Returned by default.
  - `oppositeSideDocumentImage` — a cropped and perspective-corrected image of the reverse side, relevant for two-sided documents such as TD1 ID cards. Returned by default.
  - `mrzSideOriginalImage` — the raw full-frame camera image captured for the MRZ side. Disabled by default.
  - `oppositeSideOriginalImage` — the raw full-frame camera image captured for the opposite side. Disabled by default.
  - `portraitImage` — the detected portrait extracted from the document. Returned by default.

- **Image return configuration**: Added three new `MRZScanConfig` properties to control which images are included in the scan result:
  - `returnDocumentImage` (default: `true`)
  - `returnOriginalImage` (default: `false`)
  - `returnPortraitImage` (default: `true`)

- **Additional MRZ data fields**: `MRZData` now exposes the following additional parsed fields:
  - `issuingStateRaw` — the raw ICAO issuing state code as encoded in the MRZ, before standardization.
  - `nationalityRaw` — the raw ICAO nationality code as encoded in the MRZ, before standardization.
  - `optionalData1` — the first optional data field on the MRZ document.
  - `optionalData2` — the second optional data field on the MRZ document.
  - `personalNumber` — the personal number field, typically present on TD1 and TD3 documents.

- **New UI button visibility controls**: Added three new `MRZScanConfig` properties to control the visibility of toggle buttons in the scanning UI:
  - `isBeepButtonVisible` — shows or hides the beep sound toggle button (default: `true`).
  - `isVibrateButtonVisible` — shows or hides the vibration toggle button (default: `true`).
  - `isFormatSelectorVisible` — shows or hides the document format selector at the bottom of the scanning UI (default: `true`).

## 3.2.5000 (12/18/2025)

### Fixes & Improvements

- Resolved a libPNG CVE issue by updating the C++ dependencies to use the latest libPNG CVE.

## 3.2.3000 (11/06/2025)

### Highlighted Features

- Updated the underlying Capture Vision bundle to 3.2.3000 for major improvements in reading accuracy and speed.
- Neural MRZ Localization – The new MRZLocalization model improves region detection accuracy and delivers up to **42.7% faster processing** for MRZ-based document workflows.
- Configurable Localization Control – The new LocalizationModes parameter allows configuration for text line detection.

## 3.0.5200 (08/28/2025)

This is the introductory version of the MRZ Scanner (React Native Edition) to include the newly designed and developed ready-to-use `MRZScanner` component.

### Highlighted Features

- Automatic detection and parsing of MRZs in passports and IDs
- Support for the following MRTD formats: TD3 (Passport), TD2 (ID), and TD1 (ID)
- Ready-to-use UI to simplify the development process
- Modular, view-based design for easy maintenance and customization
- Added support for 16kb page sizes for Android.

### Fixes & Improvements

- **License Validation Behavior**: Instead of stopping execution immediately on an invalid license module, the library now continues processing and returns results from modules with valid licenses. An error is still reported to indicate the license issue.
