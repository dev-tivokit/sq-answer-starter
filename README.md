# sq-answer-starter

**12 audit-grade answers to the questions every enterprise security reviewer asks first** — as a single CSV your team can edit, lint, and paste into a SIG Lite, CAIQ v4, or custom vendor questionnaire.

Every answer here follows the four-part shape reviewers accept: **objective → current state → evidence → gap/plan**, with a named owner and a review date. They are written for a typical 30–100 person SaaS company on AWS, so they read like real answers instead of marketing copy.

The starter passes `sq-lint` with **0 findings**:

```bash
node sq-lint.mjs answers.csv
# sq-lint: 12 answers, 0 findings. Ready to send.
```

## What is in the box

`answers.csv` — 12 rows, columns `id, domain, soc2_tsc, question, answer`:

| ID | Domain | TSC | Question covered |
|---|---|---|---|
| SQ-01 | data-protection | CC6.1 | Encryption at rest |
| SQ-02 | data-protection | CC6.7 | Encryption in transit |
| SQ-03 | access-control | CC6.1 | MFA on production admin access |
| SQ-04 | access-control | CC6.3 | Least privilege / access reviews |
| SQ-05 | compliance | CC2.3 | SOC 2 Type II / ISO 27001 status |
| SQ-06 | security-testing | CC4.1 | Penetration testing |
| SQ-07 | incident-response | CC7.3 | Incident response + breach notice window |
| SQ-08 | resilience | A1.2 | Backups and restore testing |
| SQ-09 | supply-chain | CC9.2 | Subprocessors and vendor assessment |
| SQ-10 | data-lifecycle | CC6.5 | Deletion at contract termination |
| SQ-11 | resilience | A1.3 | DR plan with RTO / RPO |
| SQ-12 | people | CC1.4 | Background checks and awareness training |

Read it honestly: these are **templates modeled on a real, plausible control set**. Keep only the controls you actually operate, change every date and number, and delete what does not apply. A falsely claimed control is worse than an honest gap.

## Loop it with two other free tools

1. **Lint** — [`sq-lint`](https://github.com/dev-tivokit/sq-lint) flags bare "Yes", vague claims, missing evidence artifacts, undated SOC 2 claims, and copy-paste duplicates before the reviewer does. `node sq-lint.mjs answers.csv`.
2. **Match** — [`sq-match`](https://github.com/dev-tivokit/sq-match) takes an inbound questionnaire CSV, matches rows against your answer sheet, copies confident matches verbatim, and routes the rest to REVIEW / NO_MATCH. No network, no model, no telemetry.

Together that is a complete offline loop: one sheet as the source of truth, one linter on the way out, one matcher on the way in.

## When 12 answers is not enough

Most real questionnaires run 80–300 rows. The 12 here are the ones asked first, and the same format scales.

- **[80-Answer Vendor Security Questionnaire Answer Library — $9 one-time](https://www.tivokit.com/packs/vendor-security-answer-library)** — 80 pre-linted answers mapped to SIG Lite, CAIQ v4, SOC 2 and ISO 27001:2022, plus a playbook and subprocessor template (instant .zip, 14-day refund guarantee).
- **[Free security questionnaire template — 45 questions with sample answers](https://www.tivokit.com/sites/security-questionnaire-template)** — browsable, CSV export, no signup.
- **[Security Questionnaire Responder](https://www.tivokit.com/tools/security-questionnaire-responder)** — paste up to 10 questions (4,000 characters) per batch and get four-part answers back, free tier available.
- **[How to answer a vendor security questionnaire](https://www.tivokit.com/guides/how-to-answer-a-vendor-security-questionnaire)** — the six-step process behind this sheet.

## License

MIT for the CSV structure and README. The answer text is provided as a starting template with no warranty and is not legal or compliance advice.
