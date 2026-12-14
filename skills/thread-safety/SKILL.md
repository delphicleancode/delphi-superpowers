---
name: thread-safety
description: "Check VCL and FMX thread boundaries using Delphi Superpowers."
---

# Check VCL and FMX thread boundaries

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Trace worker captures and shared writes. Marshal UI work to the main thread or poll synchronized state. Cancel before destruction and ensure joins cannot wait on a blocked UI callback. Exercise close during work.

## Example

Block a fake worker at a progress boundary and request shutdown.

See the [worked prompt](examples.md), [review checklist](checklist.md) and [Delphi reference](references/guide.md).
