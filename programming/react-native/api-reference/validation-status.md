---
layout: default-layout
title: EnumValidationStatus - Dynamsoft MRZ Scanner React Native Edition
description: EnumValidationStatus defines the check-digit validation status that MRZData.getFieldValidationStatus returns in Dynamsoft MRZ Scanner React Native.
keywords: MRZData, validation, check digit, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: EnumValidationStatus
---

# EnumValidationStatus

`EnumValidationStatus` is an enumeration that defines the check-digit validation status of a parsed field. [`MRZData.getFieldValidationStatus`](mrz-data.md#getfieldvalidationstatus) returns it.

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native (re-exported from dynamsoft-capture-vision-react-native)

```ts
enum EnumValidationStatus {
  VS_NONE = 0,
  VS_SUCCEEDED = 1,
  VS_FAILED = 2,
}
```

## Members

| Member | Value | Description |
| ------ | ----- | ----------- |
| `VS_NONE` | 0 | The field has no check digit, wasn't captured, or the field name isn't recognized. |
| `VS_SUCCEEDED` | 1 | The field matched its check digit. |
| `VS_FAILED` | 2 | The field didn't match its check digit. Its value is still returned. |

## Remarks

The MRZ Scanner package re-exports Capture Vision's enum, so import it from either package; the values are identical:

```ts
import {EnumValidationStatus} from 'dynamsoft-mrz-scanner-bundle-react-native';
```
