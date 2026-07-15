---
title: Main Page
deprecated: false
hidden: false
metadata:
  robots: index
---
# Picklist Schemas & Strict Field Validation

To preserve system alignment, specific fields inside the `masterdata` JSON block are bound to strict database picklists. The values provided must exactly align with our allowed system strings, including precise case management and character spacing. Mismatched values will trigger an immediate error response.

For specific API implementation details and valid string values, please refer to the following documentation pages:

- [**Client Demographics & Geographic States**](./demographics-and-states.md) — Valid values for Gender, Marital Status, Relationship to Client, and State.
- [**System Active Litigation Names (Case Types)**](./litigation-case-types.md) — Valid values for general litigation, mass torts, environmental cases, and digital harm.

<br />
