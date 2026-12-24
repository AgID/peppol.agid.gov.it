---
layout: post
title: Peppol November Release 2026 and updates to the FatturaPA and European Invoicing specifications
lang: en
ref: peppol-november-release-2026-and-updates-to-the-FatturaPA-and-European-Invoicing-specifications
excerpt_separator: <!--more-->
tags:
categories: news
permalink: /en/news/peppol-november-release-2026-and-updates-to-the-FatturaPA-and-European-Invoicing-specifications/
---
It is hereby announced that the updates relating to the OpenPeppol November Release 2026 for the Billing and Other Processes have been published.

These updates will become mandatory starting from **22nd February 2027**.

At the same time, the following updates for the Billing process have also been published: the new versions of the FatturaPA and FatturaPR format Technical Specifications (FPA_v1.5 Technical Specifications, FPR_v1.10 Technical Specifications and SDI_v2.1 controls) and the Technical Rules for European invoices (Italian Revenue Agency Technical Rules for the management of European invoices, version 2.7).

These updates will become mandatory starting from **11th January 2027**.

We inform you that the updates related to the November Release 2026 of OpenPeppol have been published. The entire release notes are available at the following addresses:

 - [Billing](https://peppol-docs.agid.gov.it/docs-next-release/docs/ENG/invoice/guide/release-notes-it/main.html). 
 - [Order only](https://peppol-docs.agid.gov.it/docs-next-release/docs/ENG/others/guides/release-notes-it/3-order-only/main.html); 
 - [Ordering](https://peppol-docs.agid.gov.it/docs-next-release/docs/ENG/others/guides/release-notes-it/28-ordering/main.html); 
 - [Order Agreement](https://peppol-docs.agid.gov.it/docs-next-release/docs/ENG/others/guides/release-notes-it/42-orderagreement/main.html); 
 - [Despatch Advice](https://peppol-docs.agid.gov.it/docs-next-release/docs/ENG/others/guides/release-notes-it/30-despatchadvice/main.html); 
  
**We advise implementing these changes in time and downloading the schematron for the validation of the updated documents.**
<!--more-->

The current documentation, accessible until 21st of February 2027, is available at the following addresses:

 - [Billing](https://peppol-docs.agid.gov.it/docs/my_index_fatt-ENG.jsp); 
 - [Other Processes (Order only, Ordering, Order Agreement, Despatch Advice)](https://peppol-docs.agid.gov.it/docs/my_index-ENG.jsp).

The changes introduced are set out below:

**Changes to the syntax, code lists and validation artifacts - [Other processes (Order Only, Ordering, Order Agreement, Despatch Advice)](https://peppol-docs.agid.gov.it/docs/my_index-ENG.jsp)**                

**Changes to the syntax**

 - Order:
    - Changed cardinality to Orderline RequestedDeliveryPeriod - Periodo di esecuzione della linea d’ordine from “mandatory” to “optional”. 

**Changes to code lists and validation artifacts**

- ISO 6523 ICD list
    - Added: 0249,0250,0251, 0245
    - Modified: 0208
- UNCL1001
    - Added: 
   752,753,754,755,756,757,758,759,762,767,768,769,771,772,773,774,776,777,778,779,813,814,815,816,817,818,819,826,827,828,829,831,832,834,835,836,837,838,839,842,843,844,845,846,847,848,849,854,857,858,859,866,867,868,869,871,872,873,874,875,876,877,878,879,891,892,893,894
    - Removed: 1999 
- Change from “warning” to “fatal” of the severity of rules PEPPOL-COMMON-R054 (Netherlands), PEPPOL-COMMON-R055 (Netherlands), PEPPOL-COMMON-R056-1 (Netherlands), PEPPOL-COMMON-R056-2 (Netherlands), PEPPOL-COMMON-R057 (Netherlands). 
- Changed text of rules PEPPOL-COMMON-R040 (International), PEPPOL-COMMON-R044 (Italy), PEPPOL-COMMON-R045 (Italy), PEPPOL-COMMON-R046 (Italy), PEPPOL-COMMON-R047 (Italy).
- Introduction of new rules PEPPOL-COMMON-R058 (Luxemburg), PEPPOL-COMMON-R059 (Luxemburg), PEPPOL-COMMON-R062 (Belgium).
- Removed rule PEPPOL-T01-R002.

**Schematron update**

- Update of schematron 


**Changes to the specification, code lists and validation artifacts** - [Billing](https://peppol-docs.agid.gov.it/docs-next-release/my_index_fatt-ENG.jsp)

**Changes to the documentation**

- Update of the national usage domains for codes 384 and 389 in the InvoiceTypeCode field, which may only be used in Germany and Slovakia.
- Textual update of the references to the previous DPR No. 633/1972 and introduction of the new regulatory references relating to Legislative Decree No. 10/2026, effective from 1st January 2027.


**Changes to code lists and validation artifacts**

- ISO 6523 ICD list
    - Added: 0245,0249,0250,0251
- VATEX code list
    - Added: VATEX-ES-N1, VATEX-ES-N2, VATEX-ES-IVA20, VATEX-ES-IVA21, VATEX-ES-IVA22, VATEX-ES-IVA23/24, VATEX-ES-IVA25, VATEX-ES-IVA140BIS, VATEX-ES-OTROS, VATEX-ES-IGIC1TR, VATEX-ES-IGIC11, VATEX-ES-IGIC12, VATEX-ES-IGIC13, VATEX-ES-IGIC25, VATEX-ES-IGIC47, VATEX-ES-IGIC90, VATEX-ES-IPSI7, VATEX-ES-IPSI8
- Removed rule GR-R-001-5 (Greece).
- Introduction of new rules SK-R-001 (Slovakia), SK-R-002 (Slovakia), SK-R-003 (Slovakia), SK-R-004 (Slovakia), SK-R-005 (Slovakia), SK-R-006 (Slovakia), SK-R-007 (Slovakia), PEPPOL-COMMON-R058 (Luxemburg), PEPPOL-COMMON-R059 (Luxemburg), PEPPOL-COMMON-R062 (Belgium) with severity “warning”.
- Introduction of new rule DE-R-T02 (Germany) and the new rules from PEPPOL-EN16931-R141 to PEPPOL-EN16931-R276 with severity “fatal”.
- Changes in description of rules DE-R-017 (Germany), PEPPOL-COMMON-R040 (International), PEPPOL-COMMON-R043 (Belgium) PEPPOL-COMMON-R044 (Italy), PEPPOL-COMMON-R045 (Italy), PEPPOL-COMMON-R046 (Italy), PEPPOL-COMMON-R047 (Italy), PEPPOL-EN16931-P0112 (Germany and Slovakia).
- Changes in description and severity from “warning” to “fatal” for rule SE-R-006 (Sweden).
- Change from “warning” to “fatal” of the severity of rules PEPPOL-COMMON-R054 (Netherlands), PEPPOL-COMMON-R055 (Netherlands), PEPPOL-COMMON-R056-1 (Netherlands), PEPPOL-COMMON-R056-2 (Netherlands), and PEPPOL-COMMON-R057 (Netherlands).
- Tax Regime Code (IT): added the new regime fiscale RF21 Regime forfetario pursuant to Article 86 of Legislative Decree No. 117/2017; textual update of the regulatory references to Legislative Decree No. 10/2026.
- Document Type Code (IT): textual update of the regulatory references to Legislative Decree No. 10/2026.
- Nature, VAT Category and VATEX Codes (IT): textual update of the descriptions of certain codes and of the new regulatory references to Legislative Decree No. 10/2026.

**Schematron update EN 16931**

 - Update of schematron EN 16931.

