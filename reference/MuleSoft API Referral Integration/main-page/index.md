---
title: Case Types & System Picklists
deprecated: false
hidden: false
metadata:
  robots: index
---
# Case Types & System Picklists

When constructing your `masterdata` JSON payload, please note that **certain specific fields** are bound to strict database picklists.

These specific fields must be addressed with an exact set of permitted values. If you provide an unrecognized string—including incorrect casing or character spacing—the system will reject the payload and return an immediate error response.

To ensure successful API requests and avoid errors, please go through the documentation sections below to see all the restricted fields and their exact allowed values:

- [**Supported Case Types**](./supported-case-types.md) — A complete, comprehensive list of all valid case types for the intake engine.
- [**Demographics & States**](./demographics-and-states.md) — Valid values for Gender, Marital Status, Relationship to Client, and State.

<br />
