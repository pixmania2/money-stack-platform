# Changelog

## bahi v1.0.0-draft.4 (2026-12-24)

`SYSTEM_ONLY` is enforced (design Q12, bahi spec M2-13). Posting, reserving, committing, voiding or reversing
an entry with a line on such an account needs the scope `ledger:system` as well as `ledger:write`. The answer
without it is `403 forbidden` with `account_id` and `line_no`. Still a draft, so not a breaking-change event.

## bahi v1.0.0-draft.3 (2026-12-24)

Aligned with what Bahi does. `403 forbidden` is listed on every operation
(only `POST /entries` had it), with the scope each one needs. `503 retry-exhausted` is
listed on every operation too: on period close because Bahi answers it today, on asset, ledger and account
creation for when Bahi replays them by key, and on the five `GET`s for when Bahi limits the wait for a
database connection (M2-12). Its description now fits reads as well.
Voids are exempt from the close watermark (owner decision T6, invariant 7). `403` and `404` are named among
the answers that are not stored under an `Idempotency-Key`. Still a draft, so not a breaking-change event.

## bahi v1.0.0-draft.2 (2026-12-18)

ADR-0003 option B (owner decision): business outcomes (`409`, `422`) are stored and replayed with the
same key, not only successes; new problem type `idempotency-key-in-progress` (409) for a duplicate that
arrives while the first attempt is running. Still a draft, so not a breaking-change event.

## bahi v1.0.0-draft.1 (2026-12-18)

First draft for owner review (Job 2). Covers Bahi milestone M1: assets, ledgers with the `in-smb-trading`
template, accounts, entries (post, pending, commit, void, reverse), balances, statements, period close,
and four event types. Reconciliation endpoints arrive with M2 as an additive change.
Implements design §7 and the owner's answers to Q3, Q5-Q8, Q10, Q13 and Q15 (2026-12-18).
Owner review 2026-12-18 (R1-R7): `ledger_id` in the entry body; `close-not-forward` (422),
`duplicate-code` (409) and `close-in-future` (409) added; a void takes the pending entry's date; status adds
`reversed` and `void`; one topic for all tenants with `tenantid`; sub-ledger accounts stay prefix-only.
Provisional: Q14 caps (500 lines, 1,000 accounts), Q4 reversal-limit rule, Q12 `SYSTEM_ONLY`.
