# Remediation Memo — Task 4

## Scope
Simulated authorized practice lab audit (synthetic data, fictional practice case). Review of supplied configuration observations only — local authorized lab, no production systems accessed.

## Source data
- practice-data.csv: 24 synthetic events, 6 fields (event_id, asset, service, severity, event_type, decision)
- Assets: LAB-01 (8 events), LAB-02 (10 events), LAB-03 (6 events)

## Finding summary
- Legitimate controls working: EVENT-0002 and EVENT-0011 correctly denied (access_denied + deny).
- False positives (access_denied + allow): 2 events — alert flagged denied access but access was allowed.

## Prioritized remediation
P1 = fix first (medium/high severity false positives), P2 = fix next (low severity false positives).

| Priority | Event | Asset | Severity | Remediation |
|----------|-------|-------|----------|-------------|
| P1 | EVENT-0024 | LAB-01 | medium | Enforce deny on access_denied; fix detection logic; retest with synthetic access_denied event and confirm decision=deny |
| P2 | EVENT-0001 | LAB-02 | low | Enforce deny on access_denied; fix detection logic; retest with synthetic access_denied event and confirm decision=deny |

## Retest evidence required
For each P1/P2 item, retest must include:
1. Synthetic reproduction: send access_denied event for the asset; expected decision = deny.
2. Positive control: send allowed login/configuration_change event; expected decision = allow (no regression).
3. Log excerpt showing event_id, decision, timestamp (synthetic) from the retest run.
4. Updated working-output.csv from a re-run of analyze_remediation.py.

Pass criteria: false-positive count drops to 0 on the same synthetic input set; legitimate deny events still deny; no new false positives on allowed events.

## Assumptions
- decision = allow means access was permitted; decision = deny means access was blocked.
- False positive = access_denied alert where decision = allow.
- Missing values are not silently replaced; rows are kept as-is and flagged in validation.

## Limitations
- Small synthetic sample (24 events); findings do not generalize to real traffic.
- Remediation is heuristic for this practice dataset; tune per environment.
- No external threat intel or asset-ownership lookups performed (not in supplied inputs).

## Deliverables
- remediation-memo.md (this file)
- working-output.csv — prioritized remediation table
- validation-filled.csv — 3 validation cases (normal, empty, constraint violation) with expected vs observed and evidence
- analyze_remediation.py — reproducible script
