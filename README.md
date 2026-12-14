# AI Governance Toolkit
**A practical starting point for managing AI systems across the enterprise.**

Version 0.1.0 | Mahmoud Salem | [Professional portfolio](https://moudsalem.com/)

Independent, original work samples organized around NIST AI RMF's Govern, Map, Measure and Manage functions. Designed for risk, compliance, technology and product teams. Not legal advice, certification or a claim of EU AI Act conformity.

## Use in 30 minutes
1. Copy `templates/ai_inventory.csv` into your private working environment. Record each use case separately, including third-party AI.
2. Use `templates/impact_assessment.md` and `templates/risk_register.csv` to record harms, controls, owners and evidence.
3. Review suppliers using `templates/vendor_due_diligence.csv`.
4. Set release criteria and record the decision in `templates/release_decision.md`. Do not deploy if a mandatory control fails, a prohibited use is suspected or ownership is missing.
5. Track operational incidents and reassess at material changes. See `examples/worked_case.md`.

## Contents
- AI inventory, risk register and vendor due-diligence workbook-ready CSVs
- AI impact assessment, acceptable-use policy, incident response, release approval
- 16-control library with evidence and functional mappings
- One synthetic customer-service example with worked risk scoring

## Method
Likelihood and severity each range from 1 (low) to 5 (very high). Score = likelihood × severity. 1–4 low; 5–9 medium; 10–15 high; 16–25 critical. These are proposed internal bands, not legal risk categories. Record inherent and residual scores separately; control effectiveness requires evidence. Escalate high risks and block critical or unresolved mandatory controls. See `docs/method.md`.

## Sources
See `docs/sources.md`. Original templates; external standards not reproduced. Release candidate, not independent assurance.
