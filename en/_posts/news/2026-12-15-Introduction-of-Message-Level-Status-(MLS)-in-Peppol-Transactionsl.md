---
layout: post
title: Introduction of Message Level Status (MLS) in Peppol Transactions
lang: en
ref: Introduction-of-Message-Level-Status-(MLS)-in-Peppol-Transactions
excerpt_separator: <!--more-->
tags:
categories: news
permalink: /en/news/Introduction-of-Message-Level-Status-(MLS)-in-Peppol-Transactions/
---

The Message Level Status (MLS) is a new Peppol message associated with a document exchanged between two Access Points. It is used by the recipient’s Access Point (Corner 3) to notify the sender’s Access Point (Corner 2) of the document’s receipt status and the outcome of its delivery to the final recipient (Corner 4).
<!--more-->

Service Providers are required to prepare their systems to support both sending and receiving MLS messages. Specifically:
•	SMP providers must register and publish the MLS receiving capabilities of the Access Points registered in their SMP and keep this information up to date whenever an Access Point is activated, modified or deactivated.
•	AP providers must configure their Access Points to send and receive MLS messages, use the MLS mode requested by the sender for each transaction, and verify that their systems behave correctly in the relevant scenarios.
The documentation is available as part of the [OpenPeppol eDEC Specifications](https://docs.peppol.eu/edelivery/).
The implementation roadmap set out by OpenPeppol includes the following milestones:
•	**28 February 2027**: completion of the first phase, including enabling MLS reception and registering the relevant Access Point receiving capabilities in SMPs;
•	**31 March 2027**: completion of the second phase, including enabling all Access Points to send MLS messages.
AgID, as the operator of the SMP Unico della PA, has begun the necessary adaptation activities to enable the registration and publication of the MLS receiving capabilities of the Access Points using this infrastructure.
The SMP Unico della PA is expected to be updated in January 2027.
This will be followed by a phase-in period during which each Access Point’s MLS receiving capability will be registered in the SMP Unico della PA at the request of the relevant Service Provider.
 
Service Providers are reminded that they will be required to test their MLS functionalities using the OpenPeppol test bed and the associated test cases, which are expected to be available from December 2026.
