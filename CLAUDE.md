# Accounting Information Platform Development Context

This repository is CWL's accounting system of record. It is downstream of operational and commercial systems and upstream of trial balance, close, consolidation, and financial reporting.

Before changing behavior:

1. Identify whether the source is authoritative, observed, or proposed.
2. Add a failing test for the accounting and idempotency invariant.
3. Keep original source evidence and payload hashes immutable.
4. Resolve legal entity, book, fiscal period, currency, chart account, and policy in this boundary.
5. Correct posted facts with reversal and replacement records.
6. Return a posting receipt without leaking source-system secrets or customer PII into event broadcasts.

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
