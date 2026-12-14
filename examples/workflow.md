# Delphi Superpowers walkthrough

> /dsp:using-delphi-superpowers Add an order discount with a maximum of 10%. Reject 11% before writing to FireDAC. Preserve the total for zero discount.

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

| Input | Expected result | DUnitX case |
|---|---|---|
| 0% on 100 | 100 | Calculate_Zero_ReturnsSubtotal |
| 10% on 100 | 90 | Calculate_Maximum_ReturnsDiscountedTotal |
| 11% | Reject before saving | Save_AboveLimit_DoesNotWrite |

| Command alias | Natural language request | Example |
|---|---|---|
| `/dsp:using-delphi-superpowers` | Choose skills for a Delphi development request | For a crash on form close, investigate first, then review thread ownership. |
| `/dsp:brainstorming` | Explore Delphi design alternatives | Compare polling a worker snapshot with queuing progress callbacks to a VCL form. |
| `/dsp:writing-plans` | Break a Delphi design into tested steps | Test cancellation in a fake copier before adding the Cancel button. |
| `/dsp:executing-plans` | Execute an approved Delphi plan | Run the cancellation fixture before wiring the button. |
| `/dsp:test-driven-development` | Drive a behavior with DUnitX | Cancel_BeforeSecondFile_SkipsRemainingFiles checks the fake write count. |
| `/dsp:systematic-debugging` | Reproduce and diagnose a Delphi fault | Delay completion until after form close and check whether a callback retains a freed control. |
| `/dsp:memory-management` | Audit Delphi object ownership | Check whether an anonymous method stored by a service retains its own interface. |
| `/dsp:thread-safety` | Check VCL and FMX thread boundaries | Block a fake worker at a progress boundary and request shutdown. |
| `/dsp:database-development` | Design safe FireDAC changes | For Firebird use Open for INSERT RETURNING and check rollback after a failed stock update. |
| `/dsp:legacy-refactoring` | Restructure existing Delphi code safely | Move pricing out of btnSaveClick while preserving the event signature. |
| `/dsp:requesting-code-review` | Prepare a focused Delphi review | Review whether a failed write leaves the transaction active. |
| `/dsp:receiving-code-review` | Validate Delphi review findings | Check whether a claimed leak is already covered by a component owner. |
| `/dsp:verification-before-completion` | Verify Delphi delivery claims | A green console exit with zero executed tests leaves the feature pending. |
| `/dsp:finishing-development` | Prepare a Delphi change for delivery | Exclude generated DCUs and document the supported compiler target. |

## Example artifacts

[Plan](discount/plan.md) · [Review](discount/review.md)

## Run the discount example

From a RAD Studio PowerShell session, run [Test-Example.ps1](../scripts/Test-Example.ps1) from the repository root. It compiles the [DUnitX runner](../examples/discount/DiscountTests.dpr) in a temporary directory and checks three acceptance IDs against a fresh NUnit XML report. The [test fixture](../examples/discount/Discount.Tests.Orders.Service.pas) verifies the zero and maximum discounts and proves an invalid discount never reaches persistence.
