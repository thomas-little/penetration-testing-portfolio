# Project 04 — Normalized event timeline

Times reflect the evidence in the submitted screenshots. CST = UTC−06:00. Kali's Nmap scan displayed UTC−05:00; the HTTP `Date` header and maintenance heartbeat used UTC. An approximate or unavailable timestamp is not presented as second-level precision.

| Event type | Original context | UTC | Source | Classification |
| --- | --- | --- | --- | --- |
| Initial directory request | 26 Nov 18:42:34 CST | 27 Nov 00:42:34 | `15-apache-log-evidence.png` | Laboratory preparation/validation |
| Initial credential request | 26 Nov 18:43:14 CST | 27 Nov 00:43:14 | `15-apache-log-evidence.png` | Laboratory preparation/validation |
| Normal cron heartbeat | 26 Nov 19:08-19:17 CST | 27 Nov 01:08-01:17 | `07-normal-cron-baseline.png` | Baseline validation |
| Service scan | 26 Nov ~20:19 UTC−05:00 | 27 Nov ~01:19 | `08-nmap-discovery.png` | Formal adversary emulation |
| Credential GET | 26 Nov 19:20:59 CST | 27 Nov 01:20:59 | `10-credential-exposure.png`, `15-apache-log-evidence.png` | Formal adversary emulation |
| Successful SSH | 26 Nov 19:22:56 CST | 27 Nov 01:22:56 | `16-ssh-log-evidence.png` | Formal adversary emulation |
| File opened for append by p4user | 26 Nov 19:26:55.471 CST | 27 Nov 01:26:55.471 | `17-audit-file-modification.png` (updated) | Formal adversary emulation |
| Root cron invocation | 26 Nov ~19:27:01 CST | 27 Nov ~01:27:01 | `18-cron-execution-log.png` | Formal adversary emulation |
| Root identity proof present | After cron event | Exact instant unavailable | `14-root-execution-proof.png` | Demonstrated impact |
| Credential file URL returns 404 | 26 Nov 19:49:34 CST | 27 Nov 01:49:34 | `20-initial-access-retest.png` | Remediation verification |
| Backup directory returns 404 | 26 Nov 19:49:47 CST | 27 Nov 01:49:47 | `20-initial-access-retest.png` | Remediation verification |
| Old SSH password rejected | After HTTP retests | Exact instant unavailable | `20-initial-access-retest.png` | Remediation verification |
| Latest visible legitimate heartbeat | 28 Nov 15:06:01 CST | 28 Nov 21:06:01 | `21-privilege-escalation-retest.png` (updated) | Final remediation verification |
| Root proof still absent | After latest heartbeat | Exact instant unavailable | `21-privilege-escalation-retest.png` (updated) | Final remediation verification |

The audit watch was installed during laboratory preparation; the full updated audit event attributes the later script modification to `p4user`. The dates should not be collapsed into one uninterrupted incident. The corrected P4-21 replaces a preliminary check in which an old proof file had not yet been removed.
