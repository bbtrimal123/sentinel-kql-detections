# Suspicious Successful Sign-in After Failures: Test Results

**Test date:** <DD Month 2026>
**Environment:** Azure Data Explorer, <help cluster / free cluster>
**Data:** Synthetic Microsoft Entra ID-style sign-in events (`tests/suspicious-signins-test.kql`)
**MITRE ATT&CK:** T1078 Valid Accounts

## Test Objective

Confirm the query returns a row only when a user has 5 or more failed sign-ins from the same IP address within the 30 minutes before a successful sign-in, and that near-miss scenarios are excluded.

## Method

The test data is embedded in the query as a `datatable`, so no external data is needed. The only change from `detections/suspicious-signins.kql` is `Lookback`, widened to 3650 days because the test data uses fixed timestamps (1 December 2026).

## Test Cases

| # | Scenario | Expected | Actual | Status |
|---|---|---|---|---|
| 1 | alice: 6 failures then success, same IP, within 30 min | Detect (6) | <fill in> | <PASS/FAIL> |
| 2 | bob: only 4 failures (below threshold of 5) | No detection | <fill in> | <PASS/FAIL> |
| 3 | carol: success first, failures afterwards | No detection | <fill in> | <PASS/FAIL> |
| 4 | dave: 5 failures, success 52 minutes after the last failure | No detection | <fill in> | <PASS/FAIL> |
| 5 | erin: failures from one IP, success from a different IP | No detection | <fill in> | <PASS/FAIL> |
| 6 | frank: earliest failure exactly 30 minutes before success (boundary) | Detect (5) | <fill in> | <PASS/FAIL> |
| 7 | gina: earliest failure 30m01s before success, leaving 4 in window | No detection | <fill in> | <PASS/FAIL> |

Overall expected output: **2 rows** (alice, frank).

## Observed Results

<Paste the result table or add a screenshot.>

## Findings

<Write 2-3 lines in your own words.>

## Known False Positives and Tuning Ideas

- Users who mistype a password several times then succeed legitimately. Mitigation: raise `MinimumFailures`, or require the success to come from a new IP or location.
- Legacy or misconfigured clients retrying with a stale password, then succeeding after a reset.
- Shared NAT addresses where several people fail from the same IP (the join is per user, so impact is limited).
- Possible enhancement: exclude sign-ins that satisfied MFA from a known compliant device.

## Limitations

- Tested only on synthetic data in Azure Data Explorer.
- Not deployed as a Microsoft Sentinel analytics rule or tested against production sign-in volumes.
- Thresholds (5 failures, 30 minutes) are illustrative and need tuning to a real environment.
