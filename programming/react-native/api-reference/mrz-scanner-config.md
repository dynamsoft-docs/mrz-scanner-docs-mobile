---
layout: default-layout
title: MRZScanConfig Class - Dynamsoft MRZ Scanner React Native Edition
description: MRZScanConfig of DynamsoftMRZScanner React Native is the interface that defines the configurations for MRZ scanning.
keywords: MRZ, scanner, config, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: MRZScanConfig
---

# MRZScanConfig

`MRZScanConfig` defines the configurations for MRZ scanning. Pass it to [`MRZScanner.launch`](mrz-scanner.md#launch).

> [!NOTE]
> [Customizing the MRZ Scanner](../user-guide/customize-mrz-scanner.md) shows these options in context.

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
interface MRZScanConfig
```

Every property is optional. A property you leave out keeps the default given below, which is the same on Android and iOS.

## Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| [`license`](#license) | *string* | The license string. |
| [`templateFile`](#templatefile) | *string* | The template as a file path or a JSON string. |
| [`templateNodeRequire`](#templatenoderequire) | *object* | The template as a JSON object, for example from `require('./MyTemplate.json')`. |
| [`documentType`](#documenttype) | [*EnumDocumentType*](document-type.md) | The document type to scan, such as ID cards or passports. |
| [`isTorchButtonVisible`](#istorchbuttonvisible) | *boolean* | The visibility of the torch button. |
| [`isBeepEnabled`](#isbeepenabled) | *boolean* | Whether a beep plays when an MRZ is scanned. |
| [`isVibrateEnabled`](#isvibrateenabled) | *boolean* | Whether the device vibrates when an MRZ is scanned. |
| [`isCloseButtonVisible`](#isclosebuttonvisible) | *boolean* | The visibility of the close button. |
| [`isGuideFrameVisible`](#isguideframevisible) | *boolean* | The visibility of the guide frame. |
| [`isCameraToggleButtonVisible`](#iscameratogglebuttonvisible) | *boolean* | The visibility of the camera toggle button. |
| [`isBeepButtonVisible`](#isbeepbuttonvisible) | *boolean* | The visibility of the beep toggle button. |
| [`isVibrateButtonVisible`](#isvibratebuttonvisible) | *boolean* | The visibility of the vibrate toggle button. |
| [`isFormatSelectorVisible`](#isformatselectorvisible) | *boolean* | The visibility of the document format selector. |
| [`returnDocumentImage`](#returndocumentimage) | *boolean* | Whether the scan result includes the cropped document images. |
| [`returnPortraitImage`](#returnportraitimage) | *boolean* | Whether the scan result includes the portrait image. |
| [`returnOriginalImage`](#returnoriginalimage) | *boolean* | Whether the scan result includes the original full-frame images. |
| [`isCameraPermissionPromptEnabled`](#iscamerapermissionpromptenabled) | *boolean* | Whether the scanner shows its own prompt when camera access is unavailable. |

### license

The license string. A valid license is required to scan.

```ts
license?: string
```

**Remarks**

An empty or blank string counts as not set. If the license is missing, invalid or expired, the scan ends with `RS_EXCEPTION`, and [`errorString`](mrz-scan-result.md#errorstring) gives the reason. See [License Initialization](../user-guide/license-activation.md).

### templateFile

The template as a file path or a JSON string. Not set by default, which uses the built-in template.

```ts
templateFile?: string
```

**Remarks**

- A value starting with `{` or `[` is read as inline JSON. Whitespace around it is ignored.
- Any other value is passed to the scanner as a file path on the device.
- An empty or blank string, or an empty JSON object (`{}`), counts as not set.

If the template can't be loaded, the scan ends with `RS_EXCEPTION` and a Capture Vision error code.

A custom template replaces the built-in ones, so [`documentType`](#documenttype) has no effect, and on iOS the format selector is hidden.

We recommend contacting the [Dynamsoft Technical Support Team](https://www.dynamsoft.com/company/contact/){:target="_blank"} for help with template customization.

### templateNodeRequire

The template as a JSON object. This is how you bundle a template with the app: Metro resolves `require('./MyTemplate.json')` to the parsed object at build time, and the scanner receives it as inline JSON. Not set by default.

```ts
templateNodeRequire?: object
```

**Remarks**

- Used only when [`templateFile`](#templatefile) is not set. If both are set, `templateFile` wins.
- Typed `object` since 3.6.2000; it was `NodeRequire`. The change only widens the type, so code that compiled before still compiles.

### documentType

The document type to scan, such as ID cards or passports. `EnumDocumentType.DT_ALL` by default.

```ts
documentType?: EnumDocumentType
```

**Remarks**

See [Supported Document Types](../user-guide/index.md#supported-document-types). Ignored when a custom template is set.

### isTorchButtonVisible

The visibility of the torch button, which turns the flashlight on or off. Visible by default.

```ts
isTorchButtonVisible?: boolean
```

### isBeepEnabled

Whether a beep plays when an MRZ is scanned. Disabled by default.

```ts
isBeepEnabled?: boolean
```

### isVibrateEnabled

Whether the device vibrates when an MRZ is scanned. Disabled by default.

```ts
isVibrateEnabled?: boolean
```

### isCloseButtonVisible

The visibility of the close button. Visible by default.

```ts
isCloseButtonVisible?: boolean
```

**Remarks**

Closing the scanner ends the scan with `RS_CANCELED`. On Android, the system back gesture does the same.

### isGuideFrameVisible

The visibility of the guide frame. Visible by default. Only the area inside the frame is scanned; when the frame is hidden, the whole camera preview is scanned.

```ts
isGuideFrameVisible?: boolean
```

### isCameraToggleButtonVisible

The visibility of the camera toggle button, which switches between the rear and front cameras. Visible by default.

```ts
isCameraToggleButtonVisible?: boolean
```

### isBeepButtonVisible

The visibility of the beep toggle button, which lets the user turn the beep on or off while scanning. Visible by default.

```ts
isBeepButtonVisible?: boolean
```

### isVibrateButtonVisible

The visibility of the vibrate toggle button, which lets the user turn vibration on or off while scanning. Visible by default.

```ts
isVibrateButtonVisible?: boolean
```

### isFormatSelectorVisible

The visibility of the document format selector, which switches between ID cards, passports, or both. Visible by default.

```ts
isFormatSelectorVisible?: boolean
```

### returnDocumentImage

Whether the scan result includes the cropped, perspective-corrected document images, [`mrzSideDocumentImage`](mrz-scan-result.md#mrzsidedocumentimage) and [`oppositeSideDocumentImage`](mrz-scan-result.md#oppositesidedocumentimage). Enabled by default.

```ts
returnDocumentImage?: boolean
```

### returnPortraitImage

Whether the scan result includes the portrait image, [`portraitImage`](mrz-scan-result.md#portraitimage). Enabled by default.

```ts
returnPortraitImage?: boolean
```

### returnOriginalImage

Whether the scan result includes the original full-frame images, [`mrzSideOriginalImage`](mrz-scan-result.md#mrzsideoriginalimage) and [`oppositeSideOriginalImage`](mrz-scan-result.md#oppositesideoriginalimage). Disabled by default.

```ts
returnOriginalImage?: boolean
```

**Remarks**

Each image is returned as a base64 JPEG string, and full frames are large. Enable this only if you need them.

### isCameraPermissionPromptEnabled

Whether the scanner shows its own alert or dialog when camera access is unavailable. Enabled by default.

```ts
isCameraPermissionPromptEnabled?: boolean
```

**Remarks**

When enabled, the scanner explains the problem and offers a way to grant access: **Open Settings** on iOS; on Android, **Allow camera access** while the permission can still be requested, otherwise **Open Settings**. Set it to `false` to present your own UI instead. If the scan ends without access, the denial is reported either way, as an `RS_EXCEPTION` result with [`EnumErrorCode`](error-code.md) `EC_CAMERA_PERMISSION_DENIED` (1001) or `EC_CAMERA_PERMISSION_RESTRICTED` (1002).

> [!IMPORTANT]
> The camera never starts without access, whatever this setting.
