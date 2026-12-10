---
layout: default-layout
title: Customizing the MRZ Scanner - Dynamsoft MRZ Scanner React Native Edition
description: Customize the MRZ scan settings via the MRZScanConfig interface when using MRZ Scanner React Native Edition
keywords: Configure, config, MRZScanConfig, React Native, customize
breadcrumbText: Customize MRZ Scanner
noTitleIndex: true
needGenerateH3Content: true
needAutoGenerateSidebar: true
---

# Customizing the MRZ Scanner

This page shows how to configure the MRZ Scanner through the `MRZScanConfig` interface.

## MRZScanConfig Overview

[**`MRZScanConfig`**](../api-reference/mrz-scanner-config.md) carries almost every option the MRZ Scanner exposes. Create one, set the properties you need, and pass it to `MRZScanner.launch(config)`. The scanner reads it when it starts, so a change takes effect on the next scan.

Every property of `MRZScanConfig` is optional:

1. **`license`** - the **only property you must set**; every other property has a working default. An empty or blank string counts as not set. If the license is missing, invalid, or expired, the scanner shows an error telling the user to contact the app administrator.
2. **`documentType`** (default `EnumDocumentType.DT_ALL`) - the type of document to recognize: `DT_ALL`, `DT_ID`, or `DT_PASSPORT`. See [Supported Document Types](index.md#supported-document-types).
3. **`templateFile`** (default not set) - a custom Capture Vision template, as a JSON string or a file path on the device. Contact the [Dynamsoft Technical Support Team](https://www.dynamsoft.com/contact/){:target="_blank"} for help with templates.
4. **`templateNodeRequire`** (default not set) - a custom template bundled with the app, as the object `require('./MyTemplate.json')` returns. Used only when `templateFile` isn't set.
5. **`isBeepEnabled`** (default `false`) - plays a beep on a successful scan.
6. **`isVibrateEnabled`** (default `false`) - vibrates the device on a successful scan.
7. **`isCloseButtonVisible`** (default `true`) - shows the button that closes the scanner.
8. **`isTorchButtonVisible`** (default `true`) - shows the flashlight toggle.
9. **`isCameraToggleButtonVisible`** (default `true`) - shows the front/rear camera toggle.
10. **`isBeepButtonVisible`** (default `true`) - shows the toggle that turns the beep on or off.
11. **`isVibrateButtonVisible`** (default `true`) - shows the toggle that turns vibration on or off.
12. **`isFormatSelectorVisible`** (default `true`) - shows the selector for ID cards, passports, or both.
13. **`isGuideFrameVisible`** (default `true`) - shows the guide frame. Hiding it also changes what is scanned; see [Hiding the guide frame](#hiding-the-guide-frame).
14. **`returnDocumentImage`** (default `true`) - includes the cropped document images in the result.
15. **`returnPortraitImage`** (default `true`) - includes the portrait in the result. It also drives two-sided scanning; see [Scanning Two-Sided Documents](index.md#scanning-two-sided-documents).
16. **`returnOriginalImage`** (default `false`) - includes the full camera frames in the result.
17. **`isCameraPermissionPromptEnabled`** (default `true`) - shows the scanner's own prompt when camera access is unavailable; see [Handling Camera Permission](#handling-camera-permission).

The defaults are the same on Android and iOS. The sections below show these properties in use.

## Setting the MRZ Document Type

### Using the API

Restricting the document type improves processing speed and accuracy:

```ts
const config: MRZScanConfig = {
  license: 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9',
  documentType: EnumDocumentType.DT_PASSPORT,
};
```

### Using a customized template file

A template is a JSON file of algorithm settings for specialized scenarios. It replaces the built-in templates, so `documentType` has no effect, and on iOS the format selector is hidden. [Contact us](https://www.dynamsoft.com/contact/){:target="_blank"} to get a customized template.

1. Add the template to your project, for example as `CustomizedTemplate.json` next to `App.tsx`.
2. Pass it with `require`, so Metro bundles it with the app:

   ```ts
   const config: MRZScanConfig = {
     license: 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9',
     templateNodeRequire: require('./CustomizedTemplate.json'),
   };
   ```

> [!NOTE]
> `templateFile` also accepts the template's JSON as a string, or a file path on the device. If both are set, `templateFile` wins. If the template can't be loaded, the scan ends with `RS_EXCEPTION` and a Capture Vision error code.

**Related APIs**

- [`documentType`](../api-reference/mrz-scanner-config.md#documenttype)
- [`templateFile`](../api-reference/mrz-scanner-config.md#templatefile)
- [`templateNodeRequire`](../api-reference/mrz-scanner-config.md#templatenoderequire)

## Configure the UI Elements

<div align="center">
    <p><img src="../../assets/mrz-scanner-ui-ios-362000.png" width="90%" alt="The MRZ Scanner UI with each configurable element labeled"></p>
    <p>MRZ Scanner UI</p>
</div>

The MRZ Scanner UI includes the following configurable elements:

- **Close button**: closes the scanner and returns to the previous screen.
- **Torch button**: turns the flashlight on or off for low light.
- **Camera toggle button**: switches between the front and rear cameras.
- **Beep button**: turns the success beep on or off.
- **Vibrate button**: turns the success vibration on or off.
- **Prompt text**: guides the user through each step of the scan.
- **Guide frame**: shows where to place the document.
- **Format selector**: chooses ID card, passport, or both.

The scanning spinner isn't configurable; see [The Scanner Screen](index.md#the-scanner-screen) for what it means.

All UI elements are visible by default. Hide the ones you don't need:

```ts
const config: MRZScanConfig = {
  license: 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9',
  isCloseButtonVisible: false,
  isTorchButtonVisible: false,
  isCameraToggleButtonVisible: false,
  isBeepButtonVisible: false,
  isVibrateButtonVisible: false,
  isFormatSelectorVisible: false,
  isGuideFrameVisible: false,
};
```

### Hiding the guide frame

The guide frame defines the area the scanner reads, so hiding it changes behavior as well as appearance. With `isGuideFrameVisible: false`:

- **The whole camera preview is scanned**, so a document elsewhere in the shot can be picked up.
- **Each frame costs more to process**, which raises CPU load and battery use.
- **The prompt text is hidden too**, since it's a label on the frame.
- **The spinner and the flip prompt remain**, because the user still needs them.

**Related APIs**

- [`isCloseButtonVisible`](../api-reference/mrz-scanner-config.md#isclosebuttonvisible)
- [`isTorchButtonVisible`](../api-reference/mrz-scanner-config.md#istorchbuttonvisible)
- [`isCameraToggleButtonVisible`](../api-reference/mrz-scanner-config.md#iscameratogglebuttonvisible)
- [`isBeepButtonVisible`](../api-reference/mrz-scanner-config.md#isbeepbuttonvisible)
- [`isVibrateButtonVisible`](../api-reference/mrz-scanner-config.md#isvibratebuttonvisible)
- [`isFormatSelectorVisible`](../api-reference/mrz-scanner-config.md#isformatselectorvisible)
- [`isGuideFrameVisible`](../api-reference/mrz-scanner-config.md#isguideframevisible)

## Enabling Haptic and Audio Feedback

The scanner can beep or vibrate on a successful scan. Both are off by default:

```ts
const config: MRZScanConfig = {
  license: 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9',
  isBeepEnabled: true,    // beep on a successful scan
  isVibrateEnabled: true, // vibrate on a successful scan
};
```

> [!NOTE]
> These set the starting behavior; users can still change it with the beep and vibrate buttons unless you hide them. On iOS the beep is a system sound, so the ringer's silent mode mutes it.

**Related APIs**

- [`isBeepEnabled`](../api-reference/mrz-scanner-config.md#isbeepenabled)
- [`isVibrateEnabled`](../api-reference/mrz-scanner-config.md#isvibrateenabled)
- [`isBeepButtonVisible`](../api-reference/mrz-scanner-config.md#isbeepbuttonvisible)
- [`isVibrateButtonVisible`](../api-reference/mrz-scanner-config.md#isvibratebuttonvisible)

## Configure Scan Result Images

By default the result includes the cropped document images and the portrait. Turn off what you don't need to save memory and processing:

```ts
const config: MRZScanConfig = {
  license: 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9',
  returnDocumentImage: true,  // cropped document images (default: true)
  returnPortraitImage: true,  // portrait image (default: true)
  returnOriginalImage: false, // full camera frames (default: false)
};
```

Read the images from the `MRZScanResult`. Each one is an `ImageSourcePropType` that you can pass straight to an `<Image>`'s `source` prop, or `undefined` if it wasn't requested or captured:

- `mrzSideDocumentImage` and `oppositeSideDocumentImage` - the cropped document images.
- `mrzSideOriginalImage` and `oppositeSideOriginalImage` - the full camera frames.
- `portraitImage` - the portrait.

See [Results and Image Lifetime](index.md#results-and-image-lifetime) for how much memory they take.

**Related APIs**

- [`returnDocumentImage`](../api-reference/mrz-scanner-config.md#returndocumentimage)
- [`returnPortraitImage`](../api-reference/mrz-scanner-config.md#returnportraitimage)
- [`returnOriginalImage`](../api-reference/mrz-scanner-config.md#returnoriginalimage)
- [`mrzSideDocumentImage`](../api-reference/mrz-scan-result.md#mrzsidedocumentimage)
- [`oppositeSideDocumentImage`](../api-reference/mrz-scan-result.md#oppositesidedocumentimage)
- [`mrzSideOriginalImage`](../api-reference/mrz-scan-result.md#mrzsideoriginalimage)
- [`oppositeSideOriginalImage`](../api-reference/mrz-scan-result.md#oppositesideoriginalimage)
- [`portraitImage`](../api-reference/mrz-scan-result.md#portraitimage)

## Handling Camera Permission

The scanner manages the camera permission for you and never opens the camera without access. Android needs no setup: the package declares the `CAMERA` permission. On iOS, the only setup is the [camera usage description](index.md#step-3-configure-the-ios-project).

If access is unavailable, the scanner explains the situation and offers what can resolve it:

| State | Scanner's prompt |
| ----- | ---------------- |
| The user denied camera access | iOS: **Open Settings**. Android: **Allow camera access** while it can still be requested, otherwise **Open Settings** |
| Device policy restricts the camera | An explanation only; the user can't change it |

If the scan ends without access, the outcome is reported as `EnumResultStatus.RS_EXCEPTION` with an `errorCode` of `EC_CAMERA_PERMISSION_DENIED` (1001) or `EC_CAMERA_PERMISSION_RESTRICTED` (1002). On Android, the scan continues if the user grants access from the prompt, and only **Cancel** reports the denial.

> [!IMPORTANT]
> On iOS, the system asks for camera access only **once per install**, and changing the permission in Settings **terminates the app**. A screen that shows a denial should keep its own route into Settings, such as a button that calls [`Linking.openSettings()`](https://reactnative.dev/docs/linking#opensettings){:target="_blank"}. The [ScanMRZ sample](../samples/index.md) shows this.

### Presenting your own permission UI

To replace the scanner's prompt with your own, turn it off and read the error code:

```ts
const config: MRZScanConfig = {
  license: 'DLS2eyJvcmdhbml6YXRpb25JRCI6IjIwMDAwMSJ9',
  isCameraPermissionPromptEnabled: false,
};
const result = await MRZScanner.launch(config);
switch (result.errorCode) {
  case EnumErrorCode.EC_CAMERA_PERMISSION_DENIED:
    // Explain, and offer a button that calls Linking.openSettings().
    break;
  case EnumErrorCode.EC_CAMERA_PERMISSION_RESTRICTED:
    // Explain that the camera is restricted; Settings can't change it.
    break;
}
```

The denial is still reported, and the camera still never starts without access.

**Related APIs**

- [`isCameraPermissionPromptEnabled`](../api-reference/mrz-scanner-config.md#iscamerapermissionpromptenabled)
- [`EnumErrorCode`](../api-reference/error-code.md)
- [`errorCode`](../api-reference/mrz-scan-result.md#errorcode)

## Further Customization

If you have other customization requirements for the `MRZScanner` component, contact the [Dynamsoft Support Team](https://www.dynamsoft.com/contact/){:target="_blank"}.
