---
layout: default-layout
title: MRZData Class - Dynamsoft MRZ Scanner React Native Edition
description: MRZData of DynamsoftMRZScanner React Native is a result interface that contains the parsed MRZ information.
keywords: MRZ, scanner, scan result, validation, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: MRZData
---

# MRZData

`MRZData` contains the parsed MRZ information. It's the [`data`](mrz-scan-result.md#data) of a finished [`MRZScanResult`](mrz-scan-result.md).

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
interface MRZData
```

The properties are optional in the type, but in every `MRZData` that [`MRZScanner.launch`](mrz-scanner.md#launch) returns, the string properties are set, as `""` when the MRZ lacks them, and so is `age`. The exceptions are [`personalNumber`](#personalnumber), [`optionalData1`](#optionaldata1) and [`optionalData2`](#optionaldata2), which are `undefined` when the document has none. Both rules are the same on Android and iOS.

## Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| [`firstName`](#firstname) | *string* | The first name of the document holder. |
| [`lastName`](#lastname) | *string* | The last name of the document holder. |
| [`sex`](#sex) | *string* | The sex of the document holder. |
| [`issuingState`](#issuingstate) | *string* | The issuing state of the document. |
| [`issuingStateRaw`](#issuingstateraw) | *string* | The raw ICAO issuing state code as it appears in the MRZ. |
| [`nationality`](#nationality) | *string* | The nationality of the document holder. |
| [`nationalityRaw`](#nationalityraw) | *string* | The raw ICAO nationality code as it appears in the MRZ. |
| [`dateOfBirth`](#dateofbirth) | *string* | The date of birth of the document holder. |
| [`dateOfExpire`](#dateofexpire) | *string* | The expiry date of the document. |
| [`documentType`](#documenttype) | *string* | The type of MRZ document. |
| [`documentNumber`](#documentnumber) | *string* | The document number. |
| [`personalNumber`](#personalnumber) | *string* | The personal number, or `undefined` if absent. |
| [`optionalData1`](#optionaldata1) | *string* | The first optional data field, or `undefined` if absent. |
| [`optionalData2`](#optionaldata2) | *string* | The second optional data field, or `undefined` if absent. |
| [`age`](#age) | *number* | The age of the document holder. |
| [`mrzText`](#mrztext) | *string* | The raw text of the MRZ. |

### firstName

The first name of the document holder.

```ts
firstName?: string
```

### lastName

The last name of the document holder.

```ts
lastName?: string
```

### sex

The sex of the document holder. Can be empty when the MRZ leaves it unspecified.

```ts
sex?: string
```

### issuingState

The issuing state of the document, as the full name of the country or region.

```ts
issuingState?: string
```

### issuingStateRaw

The raw ICAO issuing state code as it appears in the MRZ (e.g. `CAN`, `USA`), before conversion to a full country name.

```ts
issuingStateRaw?: string
```

### nationality

The nationality of the document holder, as the full name of the country or region.

```ts
nationality?: string
```

### nationalityRaw

The raw ICAO nationality code as it appears in the MRZ (e.g. `CAN`, `USA`), before conversion to a full country name.

```ts
nationalityRaw?: string
```

### dateOfBirth

The date of birth of the document holder.

```ts
dateOfBirth?: string
```

### dateOfExpire

The expiry date of the document.

```ts
dateOfExpire?: string
```

### documentType

The type of MRZ document, for example `MRTD_TD3_PASSPORT`.

```ts
documentType?: string
```

### documentNumber

The document number.

```ts
documentNumber?: string
```

### personalNumber

The personal number, typically found on TD3 (passport) documents. `undefined` if the document has none.

```ts
personalNumber?: string
```

### optionalData1

The first optional data field. Its content depends on the document type and issuing authority. `undefined` if the document has none.

```ts
optionalData1?: string
```

### optionalData2

The second optional data field. Its content depends on the document type and issuing authority. `undefined` if the document has none.

```ts
optionalData2?: string
```

### age

The age of the document holder.

```ts
age?: number
```

### mrzText

The raw text of the MRZ.

```ts
mrzText?: string
```

## Methods

| Method | Description |
| ------ | ----------- |
| [`getFieldValidationStatus`](#getfieldvalidationstatus) | Returns the check-digit validation status of a parsed field. |

### getFieldValidationStatus

Returns whether a parsed field matched its check digit. A field that fails is still returned by its property, so you can accept it, re-scan, or ask for a correction.

```ts
getFieldValidationStatus?(fieldName: MRZValidatedField | (string & {})): EnumValidationStatus
```

**Parameter(s)**

`fieldName`: The name of an `MRZData` property. TypeScript suggests the accepted names, which the package exports as the `MRZValidatedField` type:

| `fieldName` | Corresponding property |
| ----------- | ---------------------- |
| `firstName` | [`firstName`](#firstname) |
| `lastName` | [`lastName`](#lastname) |
| `sex` | [`sex`](#sex) |
| `issuingState` | [`issuingState`](#issuingstate) |
| `nationality` | [`nationality`](#nationality) |
| `dateOfBirth` | [`dateOfBirth`](#dateofbirth) |
| `dateOfExpire` | [`dateOfExpire`](#dateofexpire) |
| `documentNumber` | [`documentNumber`](#documentnumber) |
| `mrzText` | [`mrzText`](#mrztext) |
| `optionalData1` | [`optionalData1`](#optionaldata1) |
| `optionalData2` | [`optionalData2`](#optionaldata2) |
| `personalNumber` | [`personalNumber`](#personalnumber) |

**Return Value**

An [`EnumValidationStatus`](validation-status.md): `VS_NONE` (0) if the field has no validation, `VS_SUCCEEDED` (1) or `VS_FAILED` (2). An unrecognized name, including one in the wrong case such as `"DateOfBirth"`, returns `VS_NONE`. The method never throws.

**Remarks**

- `dateOfBirth`, `dateOfExpire` and `mrzText` combine several MRZ fields and return the worst status among them: `VS_FAILED` if any failed, otherwise `VS_SUCCEEDED` if any passed.
- Every `MRZData` that `MRZScanner.launch` returns has this method. It's optional in the type only, so that code building its own `MRZData` objects keeps compiling; call it with `?.` or check for it first.
- The method isn't a data property, so `JSON.stringify` leaves it out, and a copy made with the spread operator or rebuilt from JSON doesn't have it. Keep the original result object, or record the statuses you need, before copying or serializing the data.

**Example**

```ts
import {EnumValidationStatus} from 'dynamsoft-mrz-scanner-bundle-react-native';

const data = result.data;
if (data?.getFieldValidationStatus?.('documentNumber') === EnumValidationStatus.VS_FAILED) {
  // Accept the value, re-scan, or ask for a correction.
}
```
