# 10 Teams via Core SBC

**Stage 2** (standard design)

The Edge sends all Teams-bound calls to the Core SBC. Core and PSX route them. Core is the Direct Routing peer of Teams.

## Objectives

- List what the Edge needs for Teams traffic (and what it does not)
- Know which device holds the Teams certificate, FQDN and tenant trunk
- Verify the path end to end

## Topology

```mermaid
flowchart LR
    CAR["Carrier<br/>10.0.0.50"] <--> EDGE["Edge<br/>10.0.0.11 / 192.168.1.11"]
    EDGE <-->|"SIP/TLS 5061<br/>SRTP"| CORE["Core<br/>192.168.2.21 / 10.0.1.21"]
    CORE <--> PSX["PSX<br/>192.168.2.31"]
    CORE <-->|"TLS 5061, SRTP<br/>core01.demo.sbc.com"| TEAMS["Teams SIP proxies"]
```

## Division of work

| Item | Edge | Core |
|---|---|---|
| Teams FQDN and public certificate | No | Yes |
| Teams tenant trunk (`New-CsOnlinePSTNGateway`) | No | Points to Core FQDN |
| Teams SIP proxies as peers | No | Yes |
| Firewall rules to Microsoft ranges | No | Yes (Core external interface) |
| Trunk to Core | Yes | Yes |
| Number normalization to E.164 | Yes | Verify |
| Teams-specific SIP manipulation | No | Yes |

The Edge is unaware of Teams. It sees Core as one peer.

## Edge configuration summary

| Object | Setting |
|---|---|
| Logical interface (LAN side) | `192.168.1.11/24`, gateway `192.168.1.1` |
| Static route | `192.168.2.0/24` via `192.168.1.1` |
| SIP server table | `core01.demo.sbc.com` (`192.168.2.21`), TLS 5061, OPTIONS keepalive |
| Signaling group `TO_CORE` | TLS 5061, SRTP, media list per [Module 07](06-codec-media-policy.md) |
| TLS profile | Edge certificate, trust chain of the Core certificate, TLS 1.2 |
| Call routing table | Calls from `FROM_CARRIER` to `TO_CORE`. Calls from `TO_CORE` to `FROM_CARRIER`. |
| Transformation | Called and calling number to E.164 |
| Fallback route | Local PSTN, analog or PRI if `TO_CORE` is down |

Detailed build steps are in [Module 09](09-edge-to-core.md).

## Core configuration summary (reference only, covered in the Core course)

| Object | Setting |
|---|---|
| Zone `EDGE_ZONE` | IP peer `sbc-edge01.demo.sbc.com`, TLS 5061 |
| Zone `TEAMS_ZONE` | IP peers `sip.pstnhub.microsoft.com`, `sip2...`, `sip3...` |
| Certificate | Core FQDN `core01.demo.sbc.com`, public CA |
| Routing | PSX policy: Teams DID range to `TEAMS_ZONE`, others to `EDGE_ZONE` |

## Teams tenant side (summary)

| Item | Value |
|---|---|
| Gateway FQDN | `core01.demo.sbc.com` (public DNS, domain registered in the tenant) |
| Signaling port | 5061 |
| Voice routes | Point to the Core gateway |

Commands and firewall details are in [Module 11](11-teams-direct.md) and apply to the Core in this design.

## Verification

| Step | Check | Expected |
|---|---|---|
| 1 | Edge to Core OPTIONS | 200 OK, signaling group up |
| 2 | Core to Teams OPTIONS | 200 OK on Core |
| 3 | PSTN to Teams test call | Rings, two-way audio |
| 4 | Teams to PSTN test call | Caller ID in E.164, two-way audio |
| 5 | Stop Core (lab) | Local fallback route used |

## Failure points

| Symptom | Likely cause | Check |
|---|---|---|
| Edge signaling group down | Route, firewall, certificate | Ping, TLS handshake, peer FQDN |
| 404 from Core | Number format or PSX policy | Called number at Core ingress |
| 488 from Core | Codec or SRTP mismatch | Media list on both sides |
| Call to Teams fails, Edge ok | Core to Teams issue | Core course, Teams troubleshooting |
| One-way audio | Media path or NAT on Core external side | Packet capture on Core |

## Self-check

<details markdown="1"><summary>A Teams user dials an external number. Which two devices have the carrier address in their configuration?</summary>

Only the Edge. Core sends the call to the Edge trunk, and the Edge sends it to the carrier.

</details>
<details markdown="1"><summary>Why is no Microsoft IP range allowed on the Edge firewall in this design?</summary>

The Edge never talks to Microsoft. All Teams traffic ends at Core.

</details>
Next: [Module 11 Teams direct from Edge](11-teams-direct.md).
