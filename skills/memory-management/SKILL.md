---
name: memory-management
description: "Audit Delphi object ownership using Delphi Superpowers."
---

# Audit Delphi object ownership

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Record owner and release site for each allocation. Follow exception paths and closure captures. Use immediate try/finally for unowned objects, respect component owners and break interface cycles. Run repeated construction and failure cases.

## Example

Check whether an anonymous method stored by a service retains its own interface.

See the [worked prompt](examples.md), [review checklist](checklist.md) and [Delphi reference](references/guide.md).
