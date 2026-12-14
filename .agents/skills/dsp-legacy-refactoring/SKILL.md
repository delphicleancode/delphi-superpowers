---
name: dsp-legacy-refactoring
description: "Restructure existing Delphi code safely with Delphi Superpowers (/dsp:legacy-refactoring)."
---

# Restructure existing Delphi code safely

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Characterize existing outputs and exceptions first. Extract one responsibility behind an interface. Break circular uses through a shared contract. Preserve published handlers and compare PAS declarations with DFM bindings.

## Example

Move pricing out of btnSaveClick while preserving the event signature.
