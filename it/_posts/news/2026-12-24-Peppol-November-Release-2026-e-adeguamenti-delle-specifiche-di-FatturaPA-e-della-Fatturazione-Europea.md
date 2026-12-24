---
layout: post
title: Peppol November Release 2026 e adeguamenti delle specifiche di FatturaPA e della Fatturazione Europea
lang: it
ref: Peppol-November-Release-2026-e-adeguamenti-delle-specifiche-di-FatturaPA-e-della-Fatturazione-Europea
excerpt_separator: <!--more-->
tags:
categories: news
permalink: /it/news/Peppol-November-Release-2026-e-adeguamenti-delle-specifiche-di-FatturaPA-e-della-Fatturazione-Europea/
---
Si comunica che sono stati pubblicati gli aggiornamenti relativi alla November Release 2026 di OpenPeppol per i processi di Fatturazione e Altri processi.

Tali aggiornamenti avranno efficacia in via obbligatoria dal giorno **22 febbraio 2027**.

Contestualmente sono stati pubblicati per il processo di Fatturazione gli adeguamenti relativi alla nuova versione delle Specifiche Tecniche del formato FatturaPA e FatturaPR (Specifiche tecniche FPA_v1.5, Specifiche tecniche FPR_v1.10 e dei controlli SDI_v2.1) e delle Regole Tecniche per la fattura europea (Regole tecniche dell’Agenzia delle Entrate relative alla gestione delle fatture europee versione 2.7). 

Tali aggiornamenti avranno efficacia in via obbligatoria dal giorno **11 gennaio 2027**.

Le release notes complete sono disponibili agli indirizzi::

 - [Fatturazione](https://peppol-docs.agid.gov.it/docs-next-release/docs/ITA/invoice/guide/release-notes-it/main.html).
 - [Ordinazione Semplice](https://peppol-docs.agid.gov.it/docs-next-release/docs/ITA/others/guides/release-notes-it/3-order-only/main.html);
 - [Ordinazione Completa](https://peppol-docs.agid.gov.it/docs-next-release/docs/ITA/others/guides/release-notes-it/28-ordering/main.html);
 - [Ordinazione Pre-concordata](https://peppol-docs.agid.gov.it/docs-next-release/docs/ITA/others/guides/release-notes-it/42-orderagreement/main.html);
 - [Documento di Trasporto](https://peppol-docs.agid.gov.it/docs-next-release/docs/ITA/others/guides/release-notes-it/30-despatchadvice/main.html);
  
**Si consiglia di recepire per tempo tali modifiche e di scaricare gli schematron per la validazione dei documenti aggiornati..**
<!--more-->

Le specifiche tecniche che rimarranno in vigore fino al giorno 21 febbraio 2027 sono disponibili ai seguenti indirizzi:

 - [Fatturazione](https://peppol-docs.agid.gov.it/docs/my_index_fatt.jsp); 
 - [Altri processi (Ordinazione semplice, Ordinazione completa, Ordinazione pre-concordata, Documento di trasporto)](https://peppol-docs.agid.gov.it/docs/my_index.jsp).


Di seguito si riportano i cambiamenti apportati:

**Cambiamenti alla sintassi, code lists e artefatti di validazione - [Altri processi (ordinazione semplice, ordinazione completa, ordinazione pre-concordata e documento di trasporto)](https://peppol-docs.agid.gov.it/docs-next-release/)**

**Cambiamenti alla sintassi**

 - Ordine:
    - Modifica da obbligatoria a opzionale la cardinalità della struttura Order line requested delivery period - Periodo di esecuzione della linea d’ordine.

**Cambiamenti alle code lists e artefatti di validazione**

- ISO 6523 ICD list
    - Aggiunti: 0249,0250,0251, 0245
    - Modificati: 0208
- UNCL1001
    - Aggiunti: 
   752,753,754,755,756,757,758,759,762,767,768,769,771,772,773,774,776,777,778,779,813,814,815,816,817,818,819,826,827,828,829,831,832,834,835,836,837,838,839,842,843,844,845,846,847,848,849,854,857,858,859,866,867,868,869,871,872,873,874,875,876,877,878,879,891,892,893,894
    - Rimossi: 1999 
- Modifica da “warning” a “fatal” della severità delle regole PEPPOL-COMMON-R054 (Paesi Bassi), PEPPOL-COMMON-R055 (Paesi Bassi), PEPPOL-COMMON-R056-1 (Paesi Bassi), PEPPOL-COMMON-R056-2 (Paesi Bassi), PEPPOL-COMMON-R057 (Paesi Bassi).
- Aggiornamento testuale delle regole PEPPOL-COMMON-R040 (Internazionale), PEPPOL-COMMON-R044 (Italia), PEPPOL-COMMON-R045 (Italia), PEPPOL-COMMON-R046 (Italia), PEPPOL-COMMON-R047 (Italia).
- Inserimento delle nuove regole PEPPOL-COMMON-R058 (Lussemburgo), PEPPOL-COMMON-R059 (Lussemburgo), PEPPOL-COMMON-R062 (Belgio) con severità “warning”.
- Rimozione regola PEPPOL-T01-R002.

**Aggiornamento schematron**

- Aggiornamento schematron 


**Cambiamenti alla documentazione, alle code lists e artefatti di validazione** - [Fatturazione](https://peppol-docs.agid.gov.it/docs-next-release/my_index_fatt.jsp)

**Cambiamenti alla documentazione**

- Aggiornamento dei domini nazionali di utilizzo dei codici 384 e 389 nel campo InvoiceTypeCode, utilizzabili solo per Germania e Slovacchia.
- Aggiornamento testuale dei riferimenti al precedente DPR 633/1972 e introduzione dei nuovi riferimenti normativi relativi al D.Lgs 10/2026, in vigore dal 1° gennaio 2027.

**Cambiamenti alle code lists e artefatti di validazione**

- ISO 6523 ICD list
    - Aggiunti: 0245,0249,0250,0251
- VATEX code list
    - Aggiunti: VATEX-ES-N1, VATEX-ES-N2, VATEX-ES-IVA20, VATEX-ES-IVA21, VATEX-ES-IVA22, VATEX-ES-IVA23/24, VATEX-ES-IVA25, VATEX-ES-IVA140BIS, VATEX-ES-OTROS, VATEX-ES-IGIC1TR, VATEX-ES-IGIC11, VATEX-ES-IGIC12, VATEX-ES-IGIC13, VATEX-ES-IGIC25, VATEX-ES-IGIC47, VATEX-ES-IGIC90, VATEX-ES-IPSI7, VATEX-ES-IPSI8
- Rimossa regola GR-R-001-5 (Grecia).
- Inserimento delle nuove regole SK-R-001 (Slovacchia), SK-R-002 (Slovacchia), SK-R-003 (Slovacchia), SK-R-004 (Slovacchia), SK-R-005 (Slovacchia), SK-R-006 (Slovacchia), SK-R-007 (Slovacchia) PEPPOL-COMMON-R058 (Lussemburgo), PEPPOL-COMMON-R059 (Lussemburgo), PEPPOL-COMMON-R062 (Belgio) con severità “warning”.
- Inserimento della nuova regola DE-R-T02 (Germania) e delle nuove regole sintattiche da PEPPOL-EN16931-R141 a PEPPOL-EN16931-R276 con severità “fatal”.
- Aggiornamento testuale delle regole DE-R-017 (Germania), PEPPOL-COMMON-R040 (International), PEPPOL-COMMON-R043 (Belgio) PEPPOL-COMMON-R044 (Italia), PEPPOL-COMMON-R045 (Italia), PEPPOL-COMMON-R046 (Italia), PEPPOL-COMMON-R047 (Italia), PEPPOL-EN16931-P0112 (Germania e Slovacchia).
- Aggiornamento testuale e modifica da “warning” a “fatal” della severità della regola SE-R-006 (Svezia).
- Modifica da “warning” a “fatal” della severità delle regole PEPPOL-COMMON-R054 (Paesi Bassi), PEPPOL-COMMON-R055 (Paesi Bassi), PEPPOL-COMMON-R056-1 (Paesi Bassi), PEPPOL-COMMON-R056-2 (Paesi Bassi), PEPPOL-COMMON-R057 (Paesi Bassi).
- Codifica Regime Fiscale (IT): Aggiunto nuovo regime fiscale RF21 Regime forfetario di cui all’art. 86 del D.Lgs 117/2017, aggiornamento testuale dei riferimenti normativi al D.Lgs 10/2026;
- Codifica Tipo Documento (IT): Aggiornamento testuale dei riferimenti normativi al D.Lgs 10/2026;
- Codifica Natura, VAT Category e VATEX (IT): Aggiornamento testuale delle descrizioni di alcuni codici e dei nuovi riferimenti normativi al D.Lgs 10/2026;

**Aggiornamento schematron EN 16931**

 - Aggiornamento schematron EN 16931.

