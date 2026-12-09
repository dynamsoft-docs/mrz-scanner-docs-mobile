---
layout: default-layout
title: MRZScanResult Class - Dynamsoft MRZ Scanner React Native Edition
description: MRZScanResult of DynamsoftMRZScanner React Native is a result interface that contains the parsed MRZ information from one scan and the additional information.
keywords: MRZ, scanner, scan result, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: MRZScanResult
---

# MRZScanResult

`MRZScanResult` contains the parsed MRZ information, the captured images and the result status. [`MRZScanner.launch`](mrz-scanner.md#launch) resolves with one for every scan.

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
interface MRZScanResult
```

## Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| [`resultStatus`](#resultstatus) | [*EnumResultStatus*](result-status.md) | The status of the result: finished, canceled or exception. |
| [`data`](#data) | [*MRZData*](mrz-data.md) | The parsed MRZ data. |
| [`errorCode`](#errorcode) | *number* | The error code when the scan fails. |
| [`errorString`](#errorstring) | *string* | The error message when the scan fails. |
| [`portraitImage`](#portraitimage) | *ImageSourcePropType* | The portrait detected on the document. |
| [`mrzSideDocumentImage`](#mrzsidedocumentimage) | *ImageSourcePropType* | The cropped image of the side that carries the MRZ. |
| [`oppositeSideDocumentImage`](#oppositesidedocumentimage) | *ImageSourcePropType* | The cropped image of the other side. |
| [`mrzSideOriginalImage`](#mrzsideoriginalimage) | *ImageSourcePropType* | The full camera frame captured for the MRZ side. |
| [`oppositeSideOriginalImage`](#oppositesideoriginalimage) | *ImageSourcePropType* | The full camera frame captured for the other side. |

### resultStatus

The status of the result as an [`EnumResultStatus`](result-status.md).

```ts
resultStatus: EnumResultStatus
```

- `RS_FINISHED`: The scan finished.
- `RS_CANCELED`: The user closed the scanner before a scan finished.
- `RS_EXCEPTION`: The scanner failed to start or failed during the scan.

### data

The parsed MRZ information as an [`MRZData`](mrz-data.md) object. Set only when `resultStatus` is `RS_FINISHED`; check it before use.

```ts
data?: MRZData
```

### errorCode

The error code when `resultStatus` is `RS_EXCEPTION`, and `0` otherwise.

```ts
errorCode?: number
```

**Remarks**

- **Greater than `0`:** an [`EnumErrorCode`](error-code.md) value (range `1000`–`1999`), such as a denied camera permission.
- **Less than `0`:** an error from Dynamsoft Capture Vision, such as an invalid license or template.
- **`0`** with `RS_EXCEPTION`: an error from the React Native layer, which has no native code. See [Errors reported by the React Native layer](error-code.md#errors-reported-by-the-react-native-layer).

### errorString

The error message when `resultStatus` is `RS_EXCEPTION`. Not set otherwise.

```ts
errorString?: string
```

## Images

The images are React Native image sources: each holds a `data:image/jpeg;base64,…` URI, so you can pass it straight to the `source` prop of an `<Image>`:

```tsx
{result.portraitImage && (
  <Image source={result.portraitImage} style={{width: 120, height: 150}} resizeMode="contain" />
)}
```

An image that wasn't requested or wasn't captured is `undefined`.

> [!NOTE]
> The result also carries five properties whose names start with `_` and end in `Base64String`. They're internal and may change; use the image properties below.

### portraitImage

The portrait detected on the document.

```ts
portraitImage?: ImageSourcePropType
```

`undefined` if [`returnPortraitImage`](mrz-scanner-config.md#returnportraitimage) is `false` or no portrait was detected.

### mrzSideDocumentImage

The cropped, perspective-corrected image of the side that carries the MRZ.

```ts
mrzSideDocumentImage?: ImageSourcePropType
```

`undefined` if [`returnDocumentImage`](mrz-scanner-config.md#returndocumentimage) is `false`.

### oppositeSideDocumentImage

The cropped, perspective-corrected image of the other side of the document.

```ts
oppositeSideDocumentImage?: ImageSourcePropType
```

`undefined` in the following cases:

- [`returnDocumentImage`](mrz-scanner-config.md#returndocumentimage) is `false`.
- The document is single-sided (e.g. passports).
- The other side wasn't captured, for example because the user finished before flipping the document.

### mrzSideOriginalImage

The full camera frame captured for the side that carries the MRZ.

```ts
mrzSideOriginalImage?: ImageSourcePropType
```

`undefined` if [`returnOriginalImage`](mrz-scanner-config.md#returnoriginalimage) is `false` (the default).

### oppositeSideOriginalImage

The full camera frame captured for the other side of the document.

```ts
oppositeSideOriginalImage?: ImageSourcePropType
```

`undefined` in the following cases:

- [`returnOriginalImage`](mrz-scanner-config.md#returnoriginalimage) is `false` (the default).
- The document is single-sided (e.g. passports).
- The other side wasn't captured.
