# Delphi Superpowers architecture

Keep the design, red and green test outcomes, review findings and verification in a feature note. Use the skills that match the requested work.

Use Presentation → Application → Domain ← Infrastructure. Declare repository contracts in Domain. Inject implementations at the composition root. Keep FireDAC and form dependencies outside Domain. Model UI lifetime separately from worker lifetime.

[Workflow decisions](workflows.md)
