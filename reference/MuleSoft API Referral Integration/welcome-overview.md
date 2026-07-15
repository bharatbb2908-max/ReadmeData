---
title: Welcome & Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
# Welcome to the Referral API Integration Guide

The Weitz & Luxenberg Partner Referral API provides an automated, high-performance gateway for partner firms to securely transmit legal case intakes and associated physical documentation directly into our Salesforce (Litify) engine.

By migrating to this system-to-system integration, your firm can automate data exchange, reduce administrative overhead, and drastically accelerate the document classification timeline.

## Endpoint Navigation & Architecture

To interact with this API, you will construct a `multipart/form-data` request and send it to the endpoint URL provided in the **Referrals** section of this documentation (see **Submit Referrals or Upload Documents** in the left sidebar).

The endpoint is highly dynamic. Depending on the keys and files provided in your payload, the backend engine intelligently routes your request through one of three distinct processing flows:

### 1. Complete Intake (Data + Documents)

- **Integration Scenario:** Use this pattern to transmit a brand-new case referral alongside its supporting physical documents in a single transaction.
- **Payload Construction:** Create a request to the endpoint URL. Inside your `masterdata` JSON block, you must pass an empty string (`""`) for the `SalesforceIntakeId`. Simultaneously, append your physical file streams to the multipart array using their corresponding numeric category keys (e.g., `101`, `115`).
- **System Execution & Response:** The API asynchronously provisions the new client Party and Intake records, then triggers the background file categorization queue. You will receive a synchronous `200 OK` response with `Status = Accepted`.

### 2. Data-Only Intake (No Documents)

- **Integration Scenario:** Use this pattern when you need to provision a new case referral but do not yet have the physical documents to attach.
- **Payload Construction:** Route a request to the endpoint containing your complete `masterdata` JSON block, ensuring the `SalesforceIntakeId` is set to `""`. Do not append any file parts to the multipart array.
- **System Execution & Response:** The system performs immediate, synchronous data validation to generate the records. You will receive a `200 OK` response with `Status = Success`. This response payload will return your newly generated `IntakeId`, which you must store in your system to route future document uploads.

### 3. Document Uploads (Existing Intake Only)

- **Integration Scenario:** Use this pattern to attach supplemental or trailing documents to a case referral that already exists in our system.
- **Payload Construction:** Within the `masterdata` block of your request, populate the `SalesforceIntakeId` field with the target 18-character Salesforce record ID. Append the new physical file streams to the multipart request.
- **System Execution & Response:** The engine bypasses new account creation workflows, validates the existing record, and links the inbound files directly to the designated case. You will receive a `200 OK` response with `Status = Accepted`.

***

## Exploring the Documentation

To ensure a seamless integration, please review the dedicated configuration guides in the sidebar before building your first request payload:

- [**Authentication & Security**](doc:authentication-security)**:** Detailed protocols for formatting your HTTP Basic Authentication client credentials.
- [**Duplicate Record Handling**](doc:duplicate-record-handling)**:** Structural rules regarding the automated 4-point deduplication matching logic to prevent redundant case creation.
- [**Document Categorization**](doc:document-categorization)**:** The complete mapping index for the numeric file keys (e.g., `101` through `115`, and `999`) required to properly route your attachments.
- [**Case Types & System Picklists**](doc:case-types-system-picklists)**:** Strict system picklist options for fields such as genders, marital statuses, relationships, states, and supported case types.
- [**Referrals**](doc:referrals)**:&#x20;**&#x41;n overview of the referral workflow, including the three core interaction patterns for submitting data and documents. This section is your central hub for managing case intake operations. Use this guide to understand how to structure your API requests for transmitting referral data and physical documentation directly into our Salesforce (Litify) engine. Test

<br />
