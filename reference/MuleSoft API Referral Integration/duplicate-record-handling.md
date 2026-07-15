---
title: Duplicate Record Handling
deprecated: false
hidden: false
metadata:
  robots: index
---
# Smart Deduplication Engine

To protect data integrity within our Salesforce instance and prevent disjointed case logs, the API runs every new intake request through an automated, real-time deduplication screening engine.

## The Validation Flow

When you submit a new referral, the engine immediately parses your `masterdata` JSON payload and extracts four specific demographic fields. It then queries our active Litify database to evaluate if a profile with those exact details already exists.

- **If no matching record is found:** The API proceeds with standard processing, creates a brand-new Party and Intake record, and queues any attached documents.
- **If a matching record is found:** The API triggers the duplicate flag and follows the resolution behavior outlined below.

## The 4-Point Match Rule

A duplicate flag is triggered **only** if there is a 100% exact match across all four of these `masterdata` fields:

1. **ClientFirstName** (Case-insensitive match, whitespaces trimmed)
2. **ClientLastName** (Case-insensitive match, whitespaces trimmed)
3. **Litigation** (Must strictly match our configured case types)
4. **ReferralSourceID** (Your unique organization tracking token)

## Resolution Behavior

When a duplicate profile is detected during new record generation, the API gracefully handles the collision without throwing a fatal error:

- **Creation Aborted:** The system systematically blocks the creation of an unnecessary second Party or Intake record.
- **Response Signature:** The API returns a `200 OK` response, but dynamically changes the payload to indicate the duplicate status:
  - `Status: "Duplicate Intake Found"`
  - `Message: "Matching intake already exists. No new intake was created."`
- **ID Recovery:** The response explicitly passes back the existing `IntakeId` of the original matching record. This allows your application to automatically capture the correct target ID and seamlessly pivot to Use Case 3 (Existing Intake - Documents Only) for any current or future file uploads.

> **Example API Response (Duplicate Found)**
>
> ```json
> {
>   "TransactionId": "7be9XXXX-XXXX-XXXX-XXXX-8a4b4bdXXXXXX",
>   "Status": "Duplicate Intake Found",
>   "Message": "Matching intake already exists. No new intake was created.",
>   "IntakeId": "a2pXXXXXXXXXXXXXXX"
> }
> ```

<br />
