---
title: Document Categorization
deprecated: false
hidden: false
metadata:
  robots: index
---
# Document Category Mapping

Physical document payloads transmitted via the multipart array are automatically ingested by our background classification engine. Rather than forcing developers to manage complex JSON file metadata blocks, our API maps file categories directly using **strict numeric part keys**.

## Why These Keys Are Critical

The keys you assign to your file parts dictate exactly how our system routes the binary data.

- **When to use keys 101-115:** We highly recommend classifying your documents before transmission. Using a specific key (e.g., `101`) ensures your document bypasses external processing and is **directly mapped and saved into Salesforce (Litify)** under that exact category.
- **When to use key 999:** If you have a bulk ZIP archive or a file that does not neatly fit into one of the designated categories, use `999`. The system sends these files to an Intelligent Document Processing (IDP) engine to be AI-reviewed and categorized after ingestion.
- **⚠️ CRITICAL WARNING:** You must strictly use the keys listed below. **If you pass a file using any key outside of&#x20;**`101`**&#x20;through&#x20;**`115`**, or&#x20;**`999`**, the file will not be saved and will be permanently dropped from the request,** and it will need to be sent again under a suitable category. Therefore, you must send files under the defined categories only.

## Key-to-Category Directory

When attaching files, name the form-data key row with the exact number representing the legal document type.

| Key     | Core Document Target Category    | Operational Rules & Routing                                                                                                                                                     |
| :------ | :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **101** | Audit Trail                      | Directly mapped to SF: Audit Trail                                                                                                                                              |
| **102** | Correspondence                   | Directly mapped to SF: Correspondence                                                                                                                                           |
| **103** | Death Certificate                | Directly mapped to SF: Death Certificate                                                                                                                                        |
| **104** | Form DD 214                      | Directly mapped to SF: Form DD 214                                                                                                                                              |
| **105** | Form DD 2870                     | Directly mapped to SF: Form DD 2870                                                                                                                                             |
| **106** | HIPAA - Plaintiff                | Directly mapped to SF: HIPAA - Plaintiff                                                                                                                                        |
| **107** | HIPAA - VA                       | Directly mapped to SF: HIPAA - VA                                                                                                                                               |
| **108** | HITECH HIPAA                     | Directly mapped to SF: HITECH HIPAA                                                                                                                                             |
| **109** | Medical Records: Client          | Directly mapped to SF: Medical Records: Client                                                                                                                                  |
| **110** | Referral HIPAA                   | Directly mapped to SF: Referral HIPAA                                                                                                                                           |
| **111** | Referral Questionnaire           | Directly mapped to SF: Referral Questionnaire                                                                                                                                   |
| **112** | Retainer                         | Directly mapped to SF: Retainer                                                                                                                                                 |
| **113** | Retainer Addendum                | Directly mapped to SF: Retainer Addendum                                                                                                                                        |
| **114** | SF-180 Form                      | Directly mapped to SF: SF-180 Form                                                                                                                                              |
| **115** | Plaintiff FactSheet              | Directly mapped to SF: Plaintiff FactSheet                                                                                                                                      |
| **999** | Other (Uncategorized / Archives) | Sent to IDP: Reserved for raw ZIP archives or mixed/uncategorized files. Files sent in `999` **must** use `.pdf`, `.jpg`, `.png`, or `.tiff` extensions for AI categorization.  |

## Engineering Specifications

- **Standard Uploads (Keys 101-115):** Support all standard file extensions.
- **Uncategorized Uploads (Key 999):** Supports  `.pdf`, `.jpg`, `.png`, `.tiff`, and standard `.zip` compressions for AI categorization.

<br />
