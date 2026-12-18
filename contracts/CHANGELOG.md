# Changelog

## bahi v1.0.0-draft.1 (2026-12-18)

First draft for owner review (Job 2). Covers Bahi milestone M1: assets, ledgers with the `in-smb-trading`
template, accounts, entries (post, pending, commit, void, reverse), balances, statements, period close,
and four event types. Reconciliation endpoints arrive with M2 as an additive change.
Implements design §7 and the owner's answers to Q3, Q5-Q8, Q10, Q13 and Q15 (2026-12-18).
Owner review 2026-12-18 (R1-R7): `ledger_id` in the entry body; `close-not-forward` (422),
`duplicate-code` (409) and `close-in-future` (409) added; a void takes the pending entry's date; status adds
`reversed` and `void`; one topic for all tenants with `tenantid`; sub-ledger accounts stay prefix-only.
Provisional: Q14 caps (500 lines, 1,000 accounts), Q4 reversal-limit rule, Q12 `SYSTEM_ONLY`.
