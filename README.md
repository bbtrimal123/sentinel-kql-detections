# Microsoft Sentinel KQL Detections

A hands-on portfolio of threat-detection queries written in Kusto Query Language (KQL) for Microsoft Sentinel, mapped to the MITRE ATT&CK framework and tested against synthetic data.

> **Testing status:** queries use Microsoft Entra ID `SigninLogs` field names and are written for Sentinel. They have been validated against synthetic data in Azure Data Explorer (lab only). They have not yet been deployed to a live Sentinel workspace or tuned against production data.

## Tools and Technologies

- Kusto Query Language (KQL)
- Azure Data Explorer (test environment)
- Microsoft Sentinel (target platform)
- Microsoft Entra ID sign-in logs
- MITRE ATT&CK

## Detection Library

| Detection | MITRE ATT&CK | Status |
|---|---|---|
| [Password Spray](detections/password-spray.kql) | T1110.003 Password Spraying | Tested on synthetic data: [results](docs/password-spray-test-results.md) |
| [Suspicious Sign-in Activity](detections/suspicious-signins.kql) | T1078 Valid Accounts | Tested on synthetic data: [results](docs/suspicious-signins-test-results.md) |
| Suspicious MFA Activity | T1556.006 Modify Authentication Process | Planned |
| Suspicious Mailbox Forwarding Rule | T1114.003 Email Forwarding Rule | Planned |
| Privileged Role Activation Outside Hours (PIM) | T1078.004 Cloud Accounts | Planned |
| Suspicious PowerShell Execution | T1059.001 PowerShell | Planned |

## Example: Password Spray

**Objective:** identify one source IP failing sign-in against many different accounts in a short window.

**Data source:** Microsoft Entra ID `SigninLogs`

**Logic:**
- Group failed sign-ins into 15-minute windows per source IP.
- Flag windows with at least 20 failures across at least 10 distinct accounts.

**Investigation steps:**
1. Review the source IP and the targeted accounts.
2. Check for a successful sign-in from the same IP after the failures.
3. Review location, device and authentication details for those sign-ins.
4. Decide: contain (reset credentials, revoke sessions, block IP), tune, or close.

**Known false positives:** shared corporate NAT or VPN egress IPs, misconfigured legacy clients retrying with stale passwords, vulnerability scanners.

**Limitations:** thresholds are illustrative and need tuning against real sign-in volume.

## Example: Suspicious Sign-in After Repeated Failures

**Objective:** identify a successful sign-in that follows repeated failures for the same user from the same IP address, a possible sign of a guessed or compromised password.

**Data source:** Microsoft Entra ID `SigninLogs`

**Logic:**
- Join failed and successful sign-ins on user and IP address.
- Keep failures that occurred in the 30 minutes before the success.
- Flag cases with at least 5 failures.

**Testing:** 7 synthetic scenarios (2 true positives, 5 near-misses including window boundaries), all returning the expected result. See the [test results](docs/suspicious-signins-test-results.md) and the [test data](tests/suspicious-signins-test.kql).

**Known false positives:** users who mistype a password several times then succeed, and legacy clients retrying with a stale password.

## How to test

See [docs/testing-guide.md](docs/testing-guide.md).

## Related lab

- Suricata IDS lab (network detection, Wireshark analysis, tuning): *add link once pushed*

## About

I am an IT professional with five years of experience in systems support and Microsoft 365 administration, building hands-on skills in security operations and detection engineering.

**Certification:** Microsoft Certified: Security Operations Analyst Associate (SC-200), July 2026.

## Disclaimer

This is an independent learning project. It contains no employer information, confidential logs, credentials or production data. All test data is synthetic.
