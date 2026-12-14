---
name: database-development
description: "Design safe FireDAC changes using Delphi Superpowers."
---

# Design safe FireDAC changes

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Bind parameters and check the selected driver dialect. Give each worker its own connection. Place related writes in one transaction and force a failure between them. Use fakes in unit tests and an isolated database for integration.

## Example

For Firebird use Open for INSERT RETURNING and check rollback after a failed stock update.

See the [worked prompt](examples.md), [review checklist](checklist.md) and [Delphi reference](references/guide.md).
