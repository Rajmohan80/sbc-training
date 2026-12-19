# 09 Edge to Core trunk

**Stage 2**

## Objectives

- Build the Edge leg to Core with TLS and SRTP
- Keep carrier calls working when Core is down
- Verify the leg before Teams is added

## Design

```mermaid
flowchart LR
    CAR["Carrier<br/>10.0.0.50"] <-->|"SG_CARRIER"| EDGE["Edge<br/>192.168.1.11"]
    EDGE <-->|"SG_CORE<br/>TLS 5061 + SRTP"| CORE["Core<br/>core01 192.168.2.21"]
    PBX["IP PBX"] <-->|"SG_PBX"| EDGE
```

## Parameters

| Item | Value |
|---|---|
| Peer | `core01.demo.sbc.com`, `192.168.2.21` |
| Transport | SIP/TLS 5061 (confirm with the Core design: UDP, TCP or TLS) |
| Media | SRTP, SDES |
| Numbers | E.164 both directions |
| Monitoring | SIP Options |
| Route to Core | Static route `192.168.2.0/24` via `192.168.1.1` |

## Build

Follow the order in [Module 05](05-config-model.md). Objects added to Stage 1:

| # | Object | Name | Settings |
|---|---|---|---|
| 1 | Static route | | `192.168.2.0/24` via `192.168.1.1` |
| 2 | Certificate and TLS profile | `TLS_CORE` | Edge certificate. Trust the CA that signed the Core certificate. |
| 3 | SDES-SRTP profile | `SRTP_CORE` | Cipher `AES_CM_128_HMAC_SHA1_80` |
| 4 | SIP profile | `CORE_PROFILE` | Per peer |
| 5 | SIP server table | `CORE_SRV` | `core01.demo.sbc.com`, TLS 5061, SIP Options |
| 6 | Media list | `G711_SRTP_LIST` | PCMA, PCMU with `SRTP_CORE` |
| 7 | Signaling group | `SG_CORE` | Edge LAN address, TLS, `CORE_SRV`, `CORE_PROFILE`, channels 60, routing table `CRT_FROM_CORE` |
| 8 | Transformation table | `TT_TO_E164` | Called and calling to E.164 |
| 9 | Call routing tables | see below | |

## Routing tables

`CRT_FROM_CARRIER`:

| Order | Match | Destination |
|---|---|---|
| 1 | PBX DIDs `+12125550100` to `0149` | `SG_PBX` with `TT_CARRIER_TO_PBX` |
| 2 | Teams DIDs `+12125550150` to `0199` | `SG_CORE` |
| 3 | Any | Deny |

`CRT_FROM_CORE`:

| Order | Match | Destination |
|---|---|---|
| 1 | PBX DIDs | `SG_PBX` with `TT_CARRIER_TO_PBX` |
| 2 | Any other E.164 | `SG_CARRIER` |

## Fallback when Core is down

| Item | Setting |
|---|---|
| Detection | `CORE_SRV` OPTIONS fail, `SG_CORE` down |
| Calls to PBX DIDs | Unaffected (route 1 does not use Core) |
| Calls to Teams DIDs | Fail. Add an alternate route only if a local destination exists (voicemail number, PBX hunt group). |
| Outbound from PBX | Direct to `SG_CARRIER` |

## Verification

| Step | Check | Expected |
|---|---|---|
| 1 | Ping `192.168.2.21` from the Edge | Reply |
| 2 | `SG_CORE` / `CORE_SRV` status | Up |
| 3 | TLS handshake | Succeeds, certificate names match |
| 4 | Inbound call to a Teams DID | Reaches Core with `+1212555015x` |
| 5 | Call in WebUI monitoring | Shows carrier leg and Core leg, SRTP on the Core leg |
| 6 | Stop Core (lab) | PBX calls still work. `SG_CORE` shows down. |

## Failure points

| Symptom | Likely cause | Check |
|---|---|---|
| Server table down | Route, firewall, TLS | Ping, capture on port 5061 |
| TLS fails | CN/SAN mismatch, chain, time | Certificate details, NTP |
| 488 | SRTP on one side only | Media list and SRTP profile on both sides |
| 404 at Core | Number not E.164 | Trace the called number leaving the Edge |
| Audio missing | RTP blocked between Edge and Core | Firewall, capture |

## Lab

1. Build the objects above.
2. Run the six checks.
3. Break TLS: change the trusted CA. Read the failure in the log and fix it.

## Self-check

<details markdown="1"><summary>Why keep PBX DIDs routed without Core?</summary>

Local calls then survive a Core or WAN outage.

</details>
<details markdown="1"><summary>Why E.164 on the Core leg?</summary>

Core, PSX and Teams all use E.164. One format avoids per-hop rewrites.

</details>
Next: [Module 10 Teams via Core](10-teams-via-core.md).
