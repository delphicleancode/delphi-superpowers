---
name: systematic-debugging
description: "Reproduce and diagnose a Delphi fault using Delphi Superpowers."
---

# Reproduce and diagnose a Delphi fault

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Capture build, stack, thread and minimal trigger. Trace object lifetime from allocation to the first invalid access. Predict one observable effect and test it before patching. Add a regression and repeat the trigger.

## Example

Delay completion until after form close and check whether a callback retains a freed control.

See the [worked prompt](examples.md), [review checklist](checklist.md) and [Delphi reference](references/guide.md).
