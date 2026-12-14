# Skill selection for the discount example

Use brainstorming to settle the unit of the input. An integer percentage prevents ambiguous fractions. Keep tax outside the example. Use writing-plans and test-driven-development to drive the calculation before writing to persistence.

1. Red. Begin with a calculator that returns its input. Calculate_Maximum_ReturnsDiscountedTotal must fail with 100 instead of 90.
2. Green. Implement percentage subtraction. Keep Calculate_Zero_ReturnsSubtotal passing.
3. Red. Add Save_AboveLimit_DoesNotWrite using a local TFakeWriter. An unchecked method will call Save and fail to raise EInvalidDiscount.
4. Green. Validate first, call the writer once and rerun.
5. Refactor. Give the limit a name and recheck all cases.

These are reproduction steps for an isolated exercise. The included implementation already contains the guards.
