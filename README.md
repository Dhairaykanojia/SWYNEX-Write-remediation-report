# Task 4 — Write remediation report

## Project
Simulated authorized practice lab audit (synthetic data, fictional practice case — not a real client engagement).

## Inputs
- `practice-data.csv` — supplied practice input, 24 records, 6 fields: event_id, asset, service, severity, event_type, decision
- `data-dictionary.csv` — field definitions
- All inputs are synthetic / practice values; no credentials or real records included.

## Tools
- Python 3 standard library only (csv, collections). No external packages.

## Steps
1. Loaded `practice-data.csv` into memory; preserved field names exactly per data-dictionary.
2. Grouped all events by `asset` (LAB-01, LAB-02, LAB-03).
3. Identified false positives: `event_type = access_denied` with `decision = allow`.
4. Prioritized remediation: P1 for medium/high severity false positives, P2 for low severity.
5. Wrote `remediation-memo.md` (required deliverable) and `working-output.csv` (original-to-output workflow).
6. Ran three validation cases (normal input, empty input, constraint violation) recorded in `validation-filled.csv`.

## Assumptions
- `decision = allow` means the access was permitted; `decision = deny` means blocked.
- False positive = alert raised for an action that was actually allowed (access_denied + allow).
- Prioritization is by severity (medium/high = P1, low = P2) for this practice dataset.
- Missing values are not silently replaced; rows are kept as-is and flagged during validation.
- Data is fictional practice data; no production systems or real accounts were accessed.

## Limitations
- Small synthetic sample (24 events); findings do not generalize to real traffic.
- False-positive rule is heuristic and documented above; tune per environment.
- External lookups (threat intel, asset ownership) not performed — not part of supplied inputs.

## Deliverables
- `remediation-memo.md` — remediation memo with prioritized actions and retest evidence
- `working-output.csv` — prioritized remediation table and per-asset summary
- `validation-filled.csv` — 3 validation cases with expected vs observed results and evidence
- `analyze_remediation.py` — reproducible script (original-to-output workflow)

## False positives found
- EVENT-0001 (LAB-02, low): access_denied alert, but decision=allow
- EVENT-0024 (LAB-01, medium): access_denied alert, but decision=allow

## Reproducibility
Run: `python analyze_remediation.py` (place `practice-data.csv` in the same directory).
Outputs: `remediation-memo.md`, `working-output.csv`, `validation-filled.csv`.
