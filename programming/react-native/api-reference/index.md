---
layout: default-layout
title: MRZScanner API reference - Dynamsoft MRZ Scanner React Native Edition
description: This is the main page of MRZScanner API Reference for React Native.
keywords: MRZScanner, api reference, React Native
---

# MRZScanner API References

`MRZScanner` is a ready-to-use component for scanning the MRZ on passports and ID cards. A single call to [`MRZScanner.launch`](mrz-scanner.md#launch) opens the built-in scanner UI on Android and iOS and resolves with the result when the scan ends.

New to the SDK? The [MRZ Scanner User Guide](../user-guide/index.md) builds a working scanner from an empty project, and [Customizing the MRZ Scanner](../user-guide/customize-mrz-scanner.md) covers the configuration options in context.

Everything below is imported from `dynamsoft-mrz-scanner-bundle-react-native`.

## Classes and Interfaces

| Name | Description |
| ---- | ----------- |
| [`MRZScanner`](mrz-scanner.md) | The main class of the `MRZScanner` component. Its `launch` method opens the scanner and returns the result. |
| [`MRZScanConfig`](mrz-scanner-config.md) | The MRZ scanning configurations. |
| [`MRZScanResult`](mrz-scan-result.md) | The MRZ scan result, with the captured images. |
| [`MRZData`](mrz-data.md) | The parsed MRZ information. |

## Enumerations

| Name | Description |
| ---- | ----------- |
| [`EnumResultStatus`](result-status.md) | The result status: finished, canceled or exception. |
| [`EnumDocumentType`](document-type.md) | The type of document to scan, such as ID cards or passports. |
| [`EnumErrorCode`](error-code.md) | The error codes owned by the MRZ Scanner. |
| [`EnumValidationStatus`](validation-status.md) | The check-digit validation status of a parsed field. |
