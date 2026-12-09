---
layout: default-layout
title: MRZScanner Class - Dynamsoft MRZ Scanner React Native Edition
description: MRZScanner of DynamsoftMRZScanner React Native is the class that implements MRZ scanning features.
keywords: MRZ, scanner, launch, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: MRZScanner
---

# MRZScanner

`MRZScanner` is the class that provides the ready-to-use MRZ scanning component. Its static [`launch`](#launch) method opens the scanner and returns the result.

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
class MRZScanner
```

`MRZScanner` can't be instantiated. Call [`launch`](#launch) on the class itself.

## Methods

| Method | Description |
| ------ | ----------- |
| [`launch`](#launch) | Opens the MRZ scanner and returns the scan result when the scan ends. |

### launch

Opens the MRZ scanner full screen with the provided configuration and returns the result when the scan ends. On Android the scanner is an activity; on iOS it's a view controller presented over the app.

```ts
static launch(config?: MRZScanConfig): Promise<MRZScanResult>
```

**Parameter(s)**

`config`: An [`MRZScanConfig`](mrz-scanner-config.md) object that defines the scanner settings. Every option is optional, and the ones you leave out keep their default. Set [`license`](mrz-scanner-config.md#license): without a valid license the scanner can't scan.

**Return Value**

A promise that resolves with an [`MRZScanResult`](mrz-scan-result.md), never `null`. Check its [`resultStatus`](mrz-scan-result.md#resultstatus) to tell whether the scan finished, was canceled, or failed. Scanning errors are reported through the result rather than by rejecting the promise.

**Remarks**

- Only one scanner is shown at a time. Calling `launch` while a scan is running, for example from a double tap, returns the running scan's promise: every caller gets the same result, and the later call's `config` is ignored.
- The scanner closes itself when the scan ends, before the promise resolves.
- The promise rejects only when the package's native module isn't linked into the app, for example when the app wasn't rebuilt (or, on iOS, `pod install` wasn't run) after the package was installed.
- When the scanner can't open, the result has `RS_EXCEPTION` and an `errorCode` of `0`: on Android when the app has no current activity, and on iOS when there's no screen to present it from or another screen is still opening or closing. See [Errors reported by the React Native layer](error-code.md#errors-reported-by-the-react-native-layer).
- On Android, the system can recreate the app's activity while the scanner is open, which mounts your components again. The promise still resolves, but state held by the old components is gone, so keep the pending result outside them. See [Keeping the Result When Android Recreates the Activity](../user-guide/index.md#keeping-the-result-when-android-recreates-the-activity).

## How to Use

```ts
import {
  EnumResultStatus,
  MRZScanner,
  type MRZScanConfig,
} from 'dynamsoft-mrz-scanner-bundle-react-native';

const config: MRZScanConfig = {
  license: 'YOUR-LICENSE-KEY',
};
const result = await MRZScanner.launch(config);

switch (result.resultStatus) {
  case EnumResultStatus.RS_FINISHED:
    // Use the parsed fields, for example result.data?.documentNumber.
    break;
  case EnumResultStatus.RS_CANCELED:
    // The user closed the scanner.
    break;
  case EnumResultStatus.RS_EXCEPTION:
    // result.errorCode and result.errorString describe the failure.
    break;
}
```

> [!NOTE]
> The [MRZ Scanner User Guide](../user-guide/index.md) builds a complete app around this call.
