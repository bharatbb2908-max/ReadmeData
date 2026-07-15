---
title: Referrals
excerpt: >-
  Submit new referrals, create new intakes, or upload files to an existing
  intake.
hidden: false
---
# Referrals Overview

This section covers the primary API interaction point for all partner firm referrals. You will use the `/v1/referralsTEST` endpoint to manage the full lifecycle of a case intake, from initial data submission to supplemental document uploads.

## Core Interaction Patterns

Our integration engine is designed to support three distinct workflows through a single `multipart/form-data` request. Depending on the `masterdata` JSON payload and file parts you provide, the API will route your request as follows:

- **New Intake (Data + Documents):** Submits a brand-new referral along with associated physical documentation. The system asynchronously creates the intake and queues your files for processing.
- **New Intake (Data Only):** Submits essential referral data without any accompanying files. The system performs synchronous validation and returns an `IntakeId` for future use.
- **Existing Intake (Documents Only):** Uploads supplemental documents to a referral that has already been created in our system. The system validates the existing `IntakeId` and links the new files directly to that case.

## Case Types & System Picklists

When constructing your `masterdata` JSON payload, please note that **certain specific fields** are bound to strict database picklists.

These specific fields must be addressed with an exact set of permitted values. If you provide an unrecognized string—including incorrect casing or character spacing—the system will reject the payload and return an immediate error response.

To ensure successful API requests and avoid errors, please go through the documentation sections below to see all the restricted fields and their exact allowed values:

- [**Supported Case Types**](doc:supported-case-types) — A complete, comprehensive list of all valid case types for the intake engine.
- [**Demographics & States**](doc:demographics-states) — Valid values for Gender, Marital Status, Relationship to Client, and State.

## Next Steps

To begin your integration, navigate to the **[Submit Referrals or Upload Documents](doc:submit-referrals-or-upload-documents)** endpoint in the sidebar. We recommend reviewing the **[Document Categorization](doc:document-categorization)** guide before your first submission to ensure you are using the correct numeric keys (e.g., `101`, `115`, `999`) to route your attachments correctly to our Salesforce objects.
