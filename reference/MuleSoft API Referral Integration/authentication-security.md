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

- **Transport Security:** Every request must execute over TLS 1.3. Unencrypted HTTP requests or lower TLS versions will be systematically dropped at the load balancer level to enforce strict data privacy.
- **Authentication Method:** The gateway relies on standard **HTTP Basic Authentication**.

## Credential Structure

Your engineering team will be provisioned unique, environment-specific credentials during onboarding. These must be supplied within the standard `Authorization` header of every API call:

- **Username:** Your assigned OAuth Client ID
- **Password:** Your assigned OAuth Client Secret

## Header Example

When constructing your raw HTTP request, base64-encode your `ClientID:ClientSecret` string and inject it as shown below:

```http
Authorization: Basic NENpNE9DaTRPa1FvdUFvdUs...
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
```

<br />
