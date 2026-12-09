---
layout: default-layout
title: EnumErrorCode - Dynamsoft MRZ Scanner React Native Edition
description: EnumErrorCode of DynamsoftMRZScanner React Native is an enumeration that defines the error codes owned by the MRZ Scanner.
keywords: MRZScanner, MRZScanResult, error code, camera permission, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: EnumErrorCode
---

# EnumErrorCode

`EnumErrorCode` is an enumeration that defines the error codes owned by the MRZ Scanner. These are reported through [`errorCode`](mrz-scan-result.md#errorcode) alongside a result status of `EnumResultStatus.RS_EXCEPTION`.

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
enum EnumErrorCode {
  EC_CAMERA_PERMISSION_DENIED = 1001,
  EC_CAMERA_PERMISSION_RESTRICTED = 1002,
}
```

## Members

| Member | Value | Description |
| ------ | ----- | ----------- |
| `EC_CAMERA_PERMISSION_DENIED` | 1001 | The user denied camera access but can grant it in Settings (on Android, also through a new in-app request). |
| `EC_CAMERA_PERMISSION_RESTRICTED` | 1002 | Device policy withholds camera access (for example Screen Time, parental controls or MDM), and the user can't grant it. |

```ts
import {EnumErrorCode} from 'dynamsoft-mrz-scanner-bundle-react-native';

if (result.errorCode === EnumErrorCode.EC_CAMERA_PERMISSION_DENIED) {
  // Offer a route into the app's settings page.
}
```

## Remarks

- **Not an exhaustive list.** Capture Vision errors use the same property with codes less than `0`. The MRZ Scanner's own codes are `1000`–`1999`.
- **The codes differ by remedy.** For `EC_CAMERA_PERMISSION_DENIED`, offer a route into the app's settings. For `EC_CAMERA_PERMISSION_RESTRICTED`, explain the restriction instead: Settings has no camera toggle in that state.
- **Handling them is optional.** By default the scanner shows its own alert or dialog first. Set [`isCameraPermissionPromptEnabled`](mrz-scanner-config.md#iscamerapermissionpromptenabled) to `false` only to present your own UI; the denial is reported either way.

> [!NOTE]
> The codes are the same on Android and iOS. The [`errorString`](mrz-scan-result.md#errorstring) wording comes from each platform's scanner and can differ.

### Errors reported by the React Native layer

Failures in the React Native layer have no native code. They're reported as `EnumResultStatus.RS_EXCEPTION` with an `errorCode` of `0`, and [`errorString`](mrz-scan-result.md#errorstring) gives the reason. They occur when:

- **Android:** the app has no current activity to launch the scanner from, the scanner activity can't be started, or the scanner closes with a result that can't be read.
- **iOS:** the app has no screen to present the scanner from, or another screen is still opening or closing. Wait until a modal or navigation transition has finished before calling [`MRZScanner.launch`](mrz-scanner.md#launch).

## Recovering from a denial

- **iOS** asks for camera access only once per install. After a denial, the scanner's alert offers **Open Settings**, and changing the permission there **terminates the app**. The next scan after relaunch picks up the new setting, so keep your own route into Settings on the screen that shows the denial, for example with [`Linking.openSettings()`](https://reactnative.dev/docs/linking#opensettings){:target="_blank"}.
- **Android** recovers in place: the app keeps running after the permission is granted in Settings, and the next scan uses it.

The [ScanMRZ sample](../samples/index.md) shows an **Open Settings** button only for `EC_CAMERA_PERMISSION_DENIED`.
