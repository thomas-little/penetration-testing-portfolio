# Detection coverage and investigation notes

## Scope of conclusion

The record demonstrates **telemetry collection and retrospective correlation**, not automated detection, a SOC investigation, or an alerting SLA. ``Recorded`` means an artifact captured relevant information, while ``identified`` means it was recognized during manual review.

| Stage | Recorded | Manually identified | Automatic alert | Evidence |
| --- | --- | --- | --- | --- |
| Nmap service scan | Scan output only | Yes, as executed test | Not evaluated | P4-08 |
| Backup directory/file retrieval | Apache request log (HTTP 200) | Yes | Not evaluated | P4-09, P4-10, P4-15 |
| Valid SSH authentication | sshd authentication record | Yes | Not evaluated | P4-11, P4-16 |
| Unauthorized script modification | auditd path and syscall event | Yes; `auid=p4user`, successful append-oriented `openat` | Not evaluated | P4-13, updated P4-17 |
| Privileged scheduled execution | crond log | Yes | Not evaluated | P4-18 |
| Root-context effect | `root:root` proof with `uid=0(root)` | Yes | Not evaluated | P4-14 |

## Proposed detection hypotheses (not deployed)

1. Flag successful HTTP GET requests to well-defined sensitive backup locations, while excluding approved health checks or laboratory validations.
2. Alert on unexpected writes to root-executed scheduled scripts when `auid` is not an approved maintenance identity. Investigate process ancestry and approved deployment windows.
3. Correlate credential-path retrieval and subsequent SSH login from the same source within a short time window. Shared source NAT or proxies can complicate identity attribution.
4. Correlate audit-recorded modification of a root cron dependency with a later cron execution of that dependency. Legitimate software deployment is a likely source of benign matching events.

## Important limits

- Nmap output is not equivalent to detection of a scan by the target.
- Apache and SSH logs support a temporal/source-address relationship, not automatic proof that a specific password value was used.
- Auditd recorded the script write but was not shown generating an automatic alert.
- Cron logs show root invocation; the protected proof file provides the independent execution result.
- Kali had a NAT interface (`192.168.125.130`) and a separately confirmed LAN source (`192.168.1.79`). Do not characterize the network as host-only without evidence.
- Preparation-stage HTTP requests predate the formal Nmap-led attack and should be clearly labeled as setup validation.
