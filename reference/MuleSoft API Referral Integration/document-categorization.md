---
title: Document Categorization
deprecated: false
hidden: false
metadata:
  robots: index
---
# Document Category Mapping

Physical document payloads transmitted via the multipart array are automatically ingested by an AI-assisted classification engine. Rather than forcing developers to manage complex file metadata blocks, our API maps file categories directly using **strict numeric part keys**.

## Key-to-Category Directory

When attaching files, name the form-data key row with the exact number representing the legal document type.

| Key     | Core Document Target Category | Operational Rules & Routing                                                                                                                                |
| :------ | :---------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **101** | Audit Trail                   | System logs, digital signature certificates, and tracking manifests.                                                                                       |
| **102** | Correspondence                | Letter history, official email notices, and external firm communications.                                                                                  |
| **103** | Death Certificate             | Verified state/county certificates; automatically flags estate tracks.                                                                                     |
| **104** | Form DD 214                   | Military discharge/separation paperwork required for federal litigation.                                                                                   |
| **105** | Form DD 2870                  | Authorization for disclosure of military medical/health records.                                                                                           |
| **106** | HIPAA - Plaintiff             | Standardized medical disclosure authorizations signed by the plaintiff.                                                                                    |
| **107** | HIPAA - VA                    | Department of Veterans Affairs-specific medical record disclosure forms.                                                                                   |
| **108** | HITECH HIPAA                  | Electronic medical records request authorization sheets.                                                                                                   |
| **109** | Medical Records: Client       | Clinical logs, hospital charts, diagnostic sheets, and prescriptions.                                                                                      |
| **110** | Referral HIPAA                | Forwarding partner firm medical release authorization files.                                                                                               |
| **111** | Referral Questionnaire        | In-depth intake interview answers, case summaries, and screening data.                                                                                     |
| **112** | Retainer                      | Executed standard representation contracts and formal sign-offs.                                                                                           |
| **113** | Retainer Addendum             | Modified contract terms, local counsel agreements, or fee split terms.                                                                                     |
| **114** | SF-180 Form                   | Request for Military Records forms used to pull historic service data.                                                                                     |
| **999** | Uncategorized / Archives      | Reserved for raw ZIP archives or mixed file bundles. Files hit an AI Intelligent Document Processing (IDP) loop to extract and map contents automatically. |

## Engineering Specifications

- **Allowed Extensions:** `.pdf`, `.jpg`, `.png`, `.tiff`. Uncategorized bundles (`999`) accept standard `.zip` compressions.

<br />
