# Delphi Superpowers

This is the **Delphi Superpowers**, the development guide for Delphi (Object Pascal) development in this repository.

## Project Stack
- **Language:** Object Pascal (Delphi)
- **Native IDE:** RAD Studio / Delphi
- **Main Frameworks:** VCL, FMX, FireDAC
- **Tests:** DUnitX
- **Build / Tooling:** MSBuild, dcc32/dcc64, Boss (Package Manager)

## Crucial Directives (Memory Management)
- **Watched Blocks (Required):** Each temporary object you instantiate with `.Create` (if it is `TObject` and does not have `Owner`) **MUST** have a `try..finally` on the IMMEDIATELY subsequent line.
  ```pascal
  Obj := TMyClass.Create;
  try
    Obj.DoSomething;
  finally
    Obj.Free; //or FreeAndNil(Obj)
  end;
  ```
- **DO NOT use** `with`.
- **DO NOT create** God Classes. Use SOLID Principles.
- Isolate visual components (FMX/VCL) from strict business rules. Do not access DBGrid or form edits in pure logical units.
- For dependency injection, pass abstractions in the constructor.

## File Organization & Naming (PascalCase)
- Classes: Start with `T` (ex: `TCustomer`).
- Interfaces: Start with `I` (ex: `ICustomer`).
- Exceptions: Start with `E` (ex: `EValidationError`).
- Private attributes or fields: Start with `F` (ex: `FName`).
- Local variables: Start with `L` (ex: `LCustomer`).
- Parameters: Start with `A` (ex: `ACustomer`).
- Unit nomenclature: `Project.Layer.Domain.Feature.pas`

*(See the `AGENTS.md` global file for guidelines specific to frameworks such as FireDAC, Rest, Horse and Database).*

## Optional Delphi workflow

Delphi Superpowers — A complete software development methodology for Delphi AI coding agents, powered by composable skills.

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Use these aliases as prompt labels when requested. Follow the corresponding instructions below. Write project artifacts in English.

### /dsp:using-delphi-superpowers

Route defects to systematic-debugging, new behavior to brainstorming then writing-plans, and behavior-preserving edits to legacy-refactoring. Add memory, thread or database review as indicated. Finish with verification-before-completion.

**Example** — For a crash on form close, investigate first, then review thread ownership.

### /dsp:brainstorming

Inspect current form events and service contracts. Compare two designs against the requested behavior, compiler constraints and ownership. Resolve significant unknowns and save the selected behavior with an acceptance example.

**Example** — Compare polling a worker snapshot with queuing progress callbacks to a VCL form.

### /dsp:writing-plans

Identify the smallest observable change. List unit paths, contracts, prerequisites, intended failing test and validation command per step. Separate UI checks from service tests.

**Example** — Test cancellation in a fake copier before adding the Cancel button.

### /dsp:executing-plans

Read the next unfinished step and verify prerequisites. Apply test-driven-development to that step. Compare the diff to its scope and record actual results. Stop dependent steps if the contract fails.

**Example** — Run the cancellation fixture before wiring the button.

### /dsp:test-driven-development

Write Action_Condition_ExpectedResult using a local TFake dependency. Observe the expected assertion failure, excluding compiler failures. Make the smallest passing change. Refactor and rerun the whole suite.

**Example** — Cancel_BeforeSecondFile_SkipsRemainingFiles checks the fake write count.

### /dsp:systematic-debugging

Capture build, stack, thread and minimal trigger. Trace object lifetime from allocation to the first invalid access. Predict one observable effect and test it before patching. Add a regression and repeat the trigger.

**Example** — Delay completion until after form close and check whether a callback retains a freed control.

### /dsp:memory-management

Record owner and release site for each allocation. Follow exception paths and closure captures. Use immediate try/finally for unowned objects, respect component owners and break interface cycles. Run repeated construction and failure cases.

**Example** — Check whether an anonymous method stored by a service retains its own interface.

### /dsp:thread-safety

Trace worker captures and shared writes. Marshal UI work to the main thread or poll synchronized state. Cancel before destruction and ensure joins cannot wait on a blocked UI callback. Exercise close during work.

**Example** — Block a fake worker at a progress boundary and request shutdown.

### /dsp:database-development

Bind parameters and check the selected driver dialect. Give each worker its own connection. Place related writes in one transaction and force a failure between them. Use fakes in unit tests and an isolated database for integration.

**Example** — For Firebird use Open for INSERT RETURNING and check rollback after a failed stock update.

### /dsp:legacy-refactoring

Characterize existing outputs and exceptions first. Extract one responsibility behind an interface. Break circular uses through a shared contract. Preserve published handlers and compare PAS declarations with DFM bindings.

**Example** — Move pricing out of btnSaveClick while preserving the event signature.

### /dsp:requesting-code-review

Provide the diff scope, expected behaviors and build evidence. Ask for reproducible defects ordered by severity with unit, method, trigger and impact. Include ownership and rollback paths.

**Example** — Review whether a failed write leaves the transaction active.

### /dsp:receiving-code-review

Reproduce each finding against the current revision. Add a failing case for confirmed issues. Apply one fix at a time and explain disputed findings with a counterexample.

**Example** — Check whether a claimed leak is already covered by a component owner.

### /dsp:verification-before-completion

Clean-build every affected target and run fresh tests. Inspect XML for missing or ignored cases. Exercise UI-only behaviors manually. Record commands, target and evidence and leave unrun checks pending.

**Example** — A green console exit with zero executed tests leaves the feature pending.

### /dsp:finishing-development

Review the final diff, compare public interfaces and scan for IDE output or secrets. List remaining risks, rollback and verification evidence. Leave publication to an explicit request.

**Example** — Exclude generated DCUs and document the supported compiler target.
