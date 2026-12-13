# Detection Testing Guide

## Overview

This document describes how the KQL detection queries in this repository are tested and validated. Tests use synthetic Microsoft Entra ID-style sign-in data in Azure Data Explorer (lab only). Test results are recorded in the `docs/` folder, and the test data is in `tests/`.

## 1. Password Spray Detection

**MITRE ATT&CK:** T1110.003 – Password Spraying

**Objective:** Detect multiple failed sign-in attempts against different user accounts from a single source IP address.

### Expected behaviour

The query should identify:

- At least 20 failed sign-in attempts.
- At least 10 distinct targeted user accounts.
- Activity occurring within a 15-minute window.

### Testing approach

1. Prepare synthetic Microsoft Entra ID sign-in records.
2. Include failed sign-ins across multiple test accounts.
3. Run the detection query against the test data.
4. Check whether the expected IP address is identified.
5. Adjust the detection thresholds if necessary.

### False positives

- Legitimate authentication failures caused by shared network addresses.
- Misconfigured applications or automated sign-in processes.
- Multiple users experiencing authentication problems behind the same NAT address.

**Results:** [password-spray-test-results.md](password-spray-test-results.md)

## 2. Suspicious Successful Sign-in Detection

**MITRE ATT&CK:** T1078 – Valid Accounts

**Objective:** Identify successful sign-ins following repeated authentication failures for the same user and source IP address.

### Expected behaviour

The query should identify:

- Five or more failed sign-in attempts.
- A subsequent successful sign-in.
- Activity involving the same user account and IP address.
- Failures occurring within 30 minutes before the successful sign-in.

### Testing approach

1. Prepare synthetic failed and successful sign-in events.
2. Run the KQL query against the test data.
3. Verify that failures occurring after a successful sign-in are excluded.
4. Check the returned user, IP address and timestamps.
5. Review possible false positives.

**Test data:** [tests/suspicious-signins-test.kql](../tests/suspicious-signins-test.kql)
**Results:** [suspicious-signins-test-results.md](suspicious-signins-test-results.md)

## 3. Validation Checklist

- [x] Query executes without syntax errors.
- [x] Test data contains the required `SigninLogs` columns.
- [x] Expected test events are detected.
- [x] Benign test events are excluded where appropriate.
- [x] False positives are documented.
- [x] Results and limitations are recorded.
- [ ] Deployed and validated in a live Microsoft Sentinel workspace.
- [ ] Tuned against real sign-in volumes.

## 4. Current Status

**Status:** Tested on synthetic data in Azure Data Explorer (password spray and suspicious sign-in).

Results: see [password-spray-test-results.md](password-spray-test-results.md) and [suspicious-signins-test-results.md](suspicious-signins-test-results.md).

Not yet deployed to a live Microsoft Sentinel workspace or tuned against production data.

## 5. Security and Privacy

All testing uses authorised lab environments and synthetic or appropriately sanitised data. No employer logs, credentials, customer details, or confidential information are uploaded to this repository.
