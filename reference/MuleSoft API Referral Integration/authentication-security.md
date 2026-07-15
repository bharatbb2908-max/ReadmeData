---
title: Authentication & Security
deprecated: false
hidden: false
metadata:
  robots: index
---
# API Authentication & Security Guidelines

All integration endpoints exposed by the Weitz & Luxenberg referral engine are strictly protected and require encryption protocols both in transit and during session handshakes.

## Protocol Standards

- **Transport Security:** Our gateway supports and recommends TLS 1.3 for optimal data privacy. However, to accommodate various partner system environments, the endpoint is fully backward-compatible and actively supports lower TLS versions.
- **Authentication Method:** The gateway relies on standard **HTTP Basic Authentication**.

## Credential Structure

Your engineering team will be provisioned unique, environment-specific credentials during onboarding. These must be supplied within the standard `Authorization` header of every API call:

- **Username:** Your assigned OAuth Client ID
- **Password:** Your assigned OAuth Client Secret

## Constructing the Authorization Header

If you are building the raw HTTP request programmatically, you must construct the header manually. The API gateway expects the credentials to be formatted as a Base64-encoded string.

Follow these exact steps to construct the header value:

1. **Concatenate:** Join your Client ID and Client Secret together separated by a single colon (`:`).
   - _Format:_ `ClientID:ClientSecret`
2. **Encode:** Encode the entire concatenated string using standard Base64 encoding.
3. **Format the Header:** Prepend the word `Basic` followed by a space to your newly encoded string, and inject it into the `Authorization` header key.

**Raw Header Example:**

```http
Authorization: Basic NENpNE9DaTRPa1FvdUFvdUs...
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
```

<br />
