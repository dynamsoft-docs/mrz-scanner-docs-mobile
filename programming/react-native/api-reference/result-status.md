---
layout: default-layout
title: EnumResultStatus - Dynamsoft MRZ Scanner React Native Edition
description: EnumResultStatus of DynamsoftMRZScanner React Native is an enumeration that defines the result status of the MRZScanResult.
keywords: MRZScanner, MRZScanResult, result status, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: EnumResultStatus
---

# EnumResultStatus

`EnumResultStatus` is an enumeration that defines the status of an [`MRZScanResult`](mrz-scan-result.md).

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
enum EnumResultStatus {
  RS_FINISHED = 0,
  RS_CANCELED = 1,
  RS_EXCEPTION = 2,
}
```

## Members

| Member | Value | Description |
| ------ | ----- | ----------- |
| `RS_FINISHED` | 0 | The scan finished, and the result holds the parsed MRZ data. |
| `RS_CANCELED` | 1 | The user closed the scanner before a scan finished, with the close button or, on Android, the system back gesture. |
| `RS_EXCEPTION` | 2 | The scanner failed to start or failed during the scan. [`errorCode`](mrz-scan-result.md#errorcode) and [`errorString`](mrz-scan-result.md#errorstring) describe the failure. |
