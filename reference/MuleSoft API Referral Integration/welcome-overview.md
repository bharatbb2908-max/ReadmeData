---
title: Welcome & Overview
deprecated: false
hidden: false
metadata:
  robots: index
---
# Welcome to the Referral API Documentation

The Weitz & Luxenberg Partner Referral API provides an automated, high-performance gateway for partner firms to securely transmit legal case intakes and associated physical documentation directly into our Salesforce engine (powered by Litify).

By migrating to this system-to-system integration, partner firms can automate data exchange, reduce administrative overhead, and drastically accelerate the document classification timeline.

## Supported Integration Patterns

The API operates over a single, highly flexible multipart framework. Depending on the keys and files provided in your request payload, the backend engine intelligently routes the transaction through one of three distinct processing flows:

### 1. New Intake Processing (Data + Documents)

- **Trigger Condition:** The `SalesforceIntakeId` field inside your metadata JSON is submitted as a blank string (`""`), and one or more physical document streams are attached to the request.
- **System Actions:** The intake engine dynamically creates a new client Party record, establishes a corresponding Intake record, logs the referral tracking metrics, and hands off the attached files to our background processing queues.
- **API Behavior:** You will receive a synchronous `200 OK` response with `Status = Accepted`. File classification, tagging, and validation execute asynchronously to guarantee sub-second HTTP response times.

### 2. Micro-Intake Processing (Data Only)

- **Trigger Condition:** The `SalesforceIntakeId` is submitted as a blank string (`""`), and absolutely no file parts are attached to the multipart payload.
- **System Actions:** The engine performs immediate data validation and record creation for the client Party and core Intake details.
- **API Behavior:** The engine returns a synchronous `200 OK` response with `Status = Success`. The payload returns the newly generated `IntakeId`, which you should store in your system for future document updates.

### 3. Asynchronous Document Upload (Existing Intake Only)

- **Trigger Condition:** A valid, 18-character Salesforce record ID is populated inside the `SalesforceIntakeId` field, and physical document streams are attached.
- **System Actions:** The engine bypasses new record creation, performs an immediate validation check to ensure the target Intake exists, and immediately offloads the files to our background intake pipeline.
- **API Behavior:** Returns a synchronous `200 OK` response with `Status = Accepted`. Files are linked automatically to the specified record.

<br />
