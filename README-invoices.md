# Sample invoice processing

This is an illustrative, local-only process: it makes no payments, sends no messages, and connects to no business system. Thresholds and validations are examples, not an authorization policy.

## Layout and contracts

- `Main.xaml` reads `sample-invoices.txt`, invokes validation and decision workflows for each nonempty line, and writes a uniquely named `invoice-report-<guid>.txt` in the working directory.
- `ValidateInvoice.xaml`: `in_Invoice` is a pipe-delimited record, `out_Reason` is empty on success or contains a rejection reason.
- `DecideApproval.xaml`: accepts a validated record in `in_Invoice`, returns `out_Decision`. It assumes validation succeeded.
- `sample-invoices.txt` is sample input without a header. Each line has `InvoiceId|Supplier|Amount|Currency`. Do not include pipe characters or newlines in field values.

## Example rules

Exactly four fields; ID and supplier must not be blank; amount must contain 1–9 digits, optionally followed by a decimal point and 1–2 digits, and be greater than zero; currency must be `USD`. The parser uses invariant decimal formatting. A valid amount up to and including 1000 is `Auto-approved`; above 1000 is `Manual review`. Invalid records are `Rejected` with a reason. This does not implement actual human approval, duplicate detection, vendor verification, tax checks, invoice date checks, posting, or payment.

Expected sample decisions: INV-1001 and INV-1002 auto-approved; INV-1003 manual review; INV-1004 through INV-1007 rejected. These are expected results, not evidence of a run. A malformed field-count record is included verbatim in the report and therefore may not align with the report's six-column header.

## Execution and constraints

Open this project in Studio; save any unsaved designer changes and close and reopen edited workflows to refresh them. Set the working directory to the project root so the input file can be found, and run `Main.xaml` only when permitted. Each run writes a new report; it does not overwrite prior reports. File/permission errors stop the workflow; no automatic retries or recovery are implemented. The entire input and report are held in memory, so this design targets small example batches. Outputs, including sample data, are not suitable for confidential or production invoice data without additional controls.

## Evaluation

- **Version management:** A separate local Git repository was initialized for this project; no files are staged or committed. `.gitignore` excludes generated `.local/`, `.tmh/`, Studio backups and generated reports while preserving project source, `.objects/`, and `.settings/`. There is no history until the owner reviews and commits; the surrounding home-directory repository is separate.
- **Reusability:** Validation and approval decisions have explicit input/output contracts and can be invoked by other XAML workflows. Their pipe-delimited input and fixed USD threshold couple them to this sample format; they are not a published reusable library.
- **Maintainability:** Small, purpose-specific workflows isolate changes, and this document records the rules and expected outcomes. The threshold and validation expression are embedded in XAML; production work should externalize approved policy, add automated tests and structured error handling.
- **Scalability:** Sequential processing and in-memory report assembly suit small demonstrations only. For larger workloads consider bounded batches, transaction queues, durable state, idempotency and independently scalable workers; none are implemented here.
- **Collaboration:** Separate workflow files reduce, but do not eliminate, merge conflicts. Collaborators can use short-lived branches, small commits and peer review, and validate/build after merging. XAML designer metadata can still conflict; agree file ownership for concurrent edits. No shared remote, CI pipeline or branch-protection policy has been configured.

## Verification and next steps

Per-file validation and a project build are required after workflow changes. Build output reported success, but warned that the dotnet CLI is unavailable, so workflow compiler functionality and package signing are unavailable; it also reported missing helper-workflow logs and an Automation Hub URL warning. Runtime behavior and report content have not been verified. Run only with explicit permission, inspect the expected sample decisions, and then expand tests for malformed records and boundary values. Never use sample auto-approval for actual financial decisions.
