---
layout: post
title: Avvio dell’utilizzo del Message Level Status (MLS) nelle transazioni Peppol
lang: it
ref: Avvio-dell’utilizzo-del-Message-Level-Status-(MLS)-nelle-transazioni-Peppol
excerpt_separator: <!--more-->
tags:
categories: news
permalink: /it/news/Avvio-dell’utilizzo-del-Message-Level-Status-(MLS)-nelle-transazioni-Peppol/
---


Avvio dell’utilizzo del Message Level Status (MLS) nelle transazioni Peppol
 <!--more-->

Il Message Level Status (MLS) è un nuovo messaggio Peppol associato a un documento scambiato tra due Access Point, utilizzato dall’AP del destinatario (Corner 3) per comunicarne all’AP del mittente (Corner 2) lo stato di ricezione e l’esito dell’inoltro al destinatario finale (Corner 4). 
I Service Provider sono chiamati a predisporre i propri sistemi per supportare entrambe le funzionalità di invio e ricezione. Nello specifico:
•	i gestori di SMP dovranno registrare e pubblicare la capability MLS di ricezione degli AP censiti sul proprio SMP, mantenendola aggiornata quando un AP viene attivato, modificato o disattivato
•	i gestori di AP dovranno predisporre l'Access Point per inviare e ricevere MLS, applicare per ogni transazione la modalità richiesta dal mittente e verificare il corretto comportamento nei casi previsti.
La documentazione è pubblicata all’interno delle [OpenPeppol eDEC Specifications](https://docs.peppol.eu/edelivery/). 
La roadmap di attivazione indicata da OpenPeppol prevede:
•	**28 febbraio 2027**: termine della prima fase, con attivazione della ricezione degli MLS e registrazione delle relative capacità di ricezione degli AP sugli SMP;
•	**31 marzo 2027**: termine della seconda fase, con attivazione dell’invio degli MLS da parte di tutti gli AP.
 
Si comunica che AgID, in qualità di gestore del SMP Unico della PA, ha avviato le attività di adeguamento necessarie a consentire la registrazione e la pubblicazione delle capacità di ricezione MLS degli AP che utilizzano tale infrastruttura.
Si prevede che l’SMP Unico della PA sarà aggiornato nel mese di gennaio 2027.
Seguirà una fase di attivazione (“phase-in”) durante la quale sarà registrata su SMP Unico la capability di ricezione MLS di ciascun AP su richiesta del Service Provider.
 
Si ricorda che i Service Provider dovranno verificare le funzionalità MLS utilizzando il test bed di OpenPeppol e i relativi casi di prova, la cui disponibilità è prevista a partire da dicembre 2026.
