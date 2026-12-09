---
layout: default-layout
title: EnumDocumentType - Dynamsoft MRZ Scanner React Native Edition
description: EnumDocumentType of DynamsoftMRZScanner React Native is an enumeration that defines the type of document to scan.
keywords: document type, id cards, passports, React Native
needAutoGenerateSidebar: true
needGenerateH3Content: true
breadcrumbText: EnumDocumentType
---

# EnumDocumentType

`EnumDocumentType` is an enumeration that defines the type of document to scan, such as ID cards or passports. Set it with [`MRZScanConfig.documentType`](mrz-scanner-config.md#documenttype).

## Definition

*Package:* dynamsoft-mrz-scanner-bundle-react-native

```ts
enum EnumDocumentType {
  DT_ALL = 0,
  DT_ID = 1,
  DT_PASSPORT = 2,
}
```

## Members

| Member | Value | Description |
| ------ | ----- | ----------- |
| `DT_ALL` | 0 | Supports both ID cards (TD1 and TD2) and passports (TD3). |
| `DT_ID` | 1 | Only supports ID cards (TD1 and TD2). |
| `DT_PASSPORT` | 2 | Only supports passports (TD3). |
