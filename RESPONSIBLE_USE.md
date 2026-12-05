# Responsible Use and Limitations

LoanShield is a demonstration of multi-agent lending workflow orchestration using mock datasets. It is not a validated underwriting system and must not be used to make real credit decisions.

## Data and privacy

- Use synthetic or appropriately authorized test data only. Do not upload real applicant records, credentials, or government identifiers to the demo.
- PII redaction reduces exposure but is not a guarantee of anonymity. The documented notifier workflow restores raw data, so notification outputs and logs require separate access and retention controls.
- Keep API credentials in environment variables and out of source control.

## Decision quality and human oversight

- The deterministic scoring thresholds and fraud heuristics are demonstration rules, not calibrated estimates of default probability or proof of fraud.
- Review false positives, missing data, and inconsistent source records. A human review path does not by itself establish fairness or compliance.
- Generated decision explanations require verification against the actual decision factors. Do not treat generated notices as legally approved templates.
- Age-related rules and other eligibility criteria require jurisdiction-specific legal and fairness review before any real-world use.

## Before production use

A real deployment would require independent model validation, fair-lending and legal review, security and privacy assessments, access controls, auditability, monitoring, and a process for applicant disputes and corrections. These are prerequisites, not claims of existing certification or compliance.

See the [README](README.md) for the demonstration architecture and workflow.
