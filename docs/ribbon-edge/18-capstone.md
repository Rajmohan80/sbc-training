# 18 Capstone

**Applies to:** Stages 1 to 3

> [!WARNING]
> **Status: draft, not validated on hardware.** Run it once on a lab unit and correct any step that differs on your release.

## Objective

Build the Edge for all three stages from a blank unit, then repair five faults. Pass criteria are in the checklists.

## Lab

Addressing and numbers: [Labs](../labs/index.md). Objects and values: [Module 19](19-example-config.md).

```mermaid
flowchart LR
    CAR["Carrier 10.0.0.50"] <--> EDGE["Edge"]
    PBX["PBX 192.168.1.50"] <--> EDGE
    EDGE <-->|"Part 2"| CORE["Core 192.168.2.21"]
    EDGE <-->|"Part 3"| TEAMS["Teams via firewall"]
```

## Part 1: Stage 1 build

| # | Task | Done when |
|---|---|---|
| 1 | Initial Setup: name, Admin IP, NTP, syslog | WebUI reachable, time synced, one syslog message received |
| 2 | Install the licence | Licence visible |
| 3 | Interfaces, routes, DNS | Gateway and `carrier.demo.sbc.com` reachable |
| 4 | Media profiles and list, A-law first | List shows PCMA, PCMU, G.729 in order |
| 5 | Server tables, SIP profiles | Carrier and PBX status Up |
| 6 | Transformation tables | Trace shows `+12125550123` to `1123` and `912125550199` to `+12125550199` |
| 7 | Signaling groups and routing tables | Four test calls pass (module 07) |
| 8 | Back up the configuration, restore on the same unit | Restore completes, calls still pass |

## Part 2: Stage 2 add-on

| # | Task | Done when |
|---|---|---|
| 9 | Static route, TLS profile, SDES-SRTP profile | Core reachable, TLS handshake succeeds |
| 10 | Core server table, `SG_CORE`, routing tables | `SG_CORE` Up |
| 11 | Call to a Teams DID `+12125550160` | Core receives `+12125550160` in E.164, SRTP on the Core leg |
| 12 | Core stopped | PBX calls still pass |

## Part 3: Stage 3 add-on

| # | Task | Done when |
|---|---|---|
| 13 | DMZ interface, NAT address, Teams certificate | TLS handshake from outside shows the correct certificate |
| 14 | Teams server table (3 proxies), `SG_TEAMS`, routing tables | Proxies Up, Microsoft OPTIONS answered |
| 15 | Tenant: gateway, usage, route, policy, number | Gateway status active in the tenant |
| 16 | PSTN to Teams and Teams to PSTN calls | Both pass, E.164 on the Teams leg |
| 17 | PSTN to PBX call at the same time | Unchanged from Part 1 |

## Part 4: Break and fix

Your instructor introduces one fault at a time. Find it from the symptom.

| # | Symptom | Cause | Where to look | Fix |
|---|---|---|---|---|
| F1 | Carrier server table Down | Carrier allow-list lacks the Edge address | Server table status, capture | Correct the address on the carrier side |
| F2 | Inbound call gets 404 | Called-number rule does not match | Call trace, called number in and out | Correct the transformation rule |
| F3 | Call setup returns 488 | No common codec or SRTP on one side only | Media lists, SDP on both legs | Align media lists and SRTP profile |
| F4 | Core leg down after a certificate renewal | Name mismatch or missing chain | TLS error in the log | Install the right certificate and chain |
| F5 | Teams call rings, no audio | Firewall blocks Microsoft media ranges, or wrong public address in SDP | Firewall log, SDP `c=` line | Open the ranges, set the NAT address |

Write the fix and the evidence (log or trace line) for each.

## Marking

| Area | Check |
|---|---|
| Build | All 17 tasks done |
| Evidence | A trace or log line for tasks 6, 11 and 16 |
| Operations | Backup file and passphrase handled as the runbook says |
| Faults | Five faults fixed with evidence |
| Documentation | Final object list and number plan written up |

## Self-check

<details markdown="1"><summary>Why does the capstone start with backup and restore?</summary>

A tested restore is the only rollback you can trust. Every later change depends on it.

</details>
