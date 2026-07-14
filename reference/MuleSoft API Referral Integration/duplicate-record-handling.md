---
title: Duplicate Record Handling
deprecated: false
hidden: false
metadata:
  robots: index
---
# Smart Deduplication Engine

To protect data integrity within our Salesforce instance and prevent disjointed intake logs, the API runs every new intake request through an automated, real-time deduplication screening engine.

## The 4-Point Match Rule

The deduplication engine evaluates incoming demographic profiles against active data inside Litify. A duplicate flag is triggered **only** if there is a 100% exact match across all four of the following data points:

1. **Client First Name** (Case-insensitive match, whitespaces trimmed)
2. **Client Last Name** (Case-insensitive match, whitespaces trimmed)
3. **Litigation / Case Type** (Must strictly match our configured structural taxonomy)
4. **Referral Source ID** (Your unique organization tracking token)

## Resolution Behavior

When a duplicate profile is detected during new record generation:

- **Creation Aborted:** The system systematically blocks the creation of an unnecessary second Party or Intake record.
- **Response Signature:** The API returns a `200 OK` response payload, but dynamically changes the execution footprint to:
  - `Status: "Duplicate Intake Found"`
  - `Message: "Matching intake already exists. No new intake was created."`
- **ID Recovery:** The response explicitly passes back the `IntakeId` of the original matching record. This allows your application to automatically capture the correct target ID and seamlessly pivot to document-only uploading patterns.

<br />
