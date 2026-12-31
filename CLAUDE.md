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
<!-- coderabbit-ai-generated:v1 -->

<!-- coderabbit-ai-generated-section:v1:f28ee0ec417bfacc2c888dd940e2030ca87868e63191b916911df750ba418016 -->

- Concurrent watcher traffic can trigger GitHub secondary rate limits. Stop duplicate watchers and distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
- For a [GitHub secondary rate limit](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2026-03-10), wait for the number of seconds in `Retry-After` if present. Otherwise, wait until `x-ratelimit-reset` only if `x-ratelimit-remaining` is `0`; in all other cases, wait at least 60 seconds. If the secondary limit persists, increase the delay exponentially and stop after a bounded number of retries.

<!-- /coderabbit-ai-generated:v1 -->
