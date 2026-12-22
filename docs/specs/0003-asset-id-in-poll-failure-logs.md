# Spec: Name the failing asset in rate-polling failure logs

- Status: Approved
- Owner: repository owner (issue #26)
- Related ADRs: 0002 (in-memory polled rates, "No leaks" rule). Builds on specs 0001 and 0002 (Approved, not edited).

## Problem
When polling an asset's rate fails, the operator reads a log line such as `Provider request failed
provider=binance-futures status=503` or `Provider returned no price provider=binance`. A provider polls several
assets in one pass, so the line does not say which asset failed. The operator cannot tell whether one asset or
all of them are affected, or which one to look at.

## Scope
**In:**
- Every log line written because the fetch of one asset's rate failed carries `asset=<asset id>`, the same
  key and form `RatesService` already uses ("No rate returned", "Rate discarded"). These are the lines in
  `BinanceRateGateway.fetchOne` for: a response without a usable price, an HTTP error status, and any other
  exception (timeout, I/O, parse).
- Existing fields stay as they are: `provider`, and `status` or the exception class name.

**Out (explicitly not doing):**
- The provider symbol, URL, query string, response body or exception message in any log line (ADR 0002). The
  asset id is the configured id (e.g. `xau-usdt`), not the symbol.
- The asset id as a metric tag or span attribute: the observation keeps `provider`, `uri`, `outcome` (ADR 0002,
  CLAUDE.md, ADR 0014).
- New log lines, changed log levels, retries, or any change to what is fetched, kept or served.
- Lines about a whole poll, not one asset: "Provider is rate limiting, the rest of this poll is skipped" and
  "Rate poll failed" stay without an asset (see Q1).

## Contract
No API, config or payload change. Log format only (key=value, as today):
```
Provider request failed provider=binance-futures asset=xau-usdt status=503
Provider request failed provider=binance asset=btc-usdt error=ReadTimeoutException
Provider returned no price provider=binance asset=eur-usdt
```

## Authorization
Not applicable: no endpoint changes. Logs are operator-only; the asset id is public configuration, not
caller data.

## Acceptance criteria
1. Given the provider answers an HTTP error status for an asset, when polled, then the warning contains the
   provider name, `asset=<that asset's id>` and the status.
2. Given the call for an asset fails with a timeout or other exception, when polled, then the warning contains
   the provider name, `asset=<that asset's id>` and the exception class name.
3. Given the provider returns a body with a missing, non-string, unparsable or non-positive price for an asset,
   when polled, then the warning contains the provider name and `asset=<that asset's id>`.
4. Given two assets of one provider where only the second fails, when polled, then the failure line names the
   second asset's id and no line names the first.
5. Given any failure line, when inspected, then it contains no symbol, URL, query string, response body or
   exception message (ADR 0002 "No leaks"); an asset id never appears as a metric tag or span attribute.
6. Given a failed asset, when polled, then behaviour is unchanged: the previous rate is kept, 429/418 still
   skip the rest of the poll, and the observation tags are still `provider`, `uri`, `outcome`.
7. Given a failed fetch, when `RatesService` later reports "No rate returned" for that asset, then that line is
   unchanged (it already names the asset).

## Failure modes
Logging only; no new failure path. If the asset id were somehow null the line would print `asset=null`; asset
ids are validated at startup (spec 0001), so none is expected. Invalid input, unknown entity, duplicates and
other callers' data: not applicable, no request is involved.

## Rollout
No schema or contract change. Log-parsing rules or alerts that match the exact old message text with
`provider=<x>` directly followed by `status=` would need a look; the message text itself is unchanged and
`asset=` is inserted after `provider=`.

## Non-functional
- Asset id is low-risk text from configuration; no PII, no amounts, no tokens in the line.
- Log volume is unchanged: no line is added.

## Open questions
- Should the two poll-level lines (rate limiting skip, whole-poll "Rate poll failed") also name an asset? No
  Recommended: no. The first applies to the rest of the poll and the second to all assets of the provider, so
  a single asset id would mislead; the per-asset lines already name each asset that failed (criteria 1-3).
