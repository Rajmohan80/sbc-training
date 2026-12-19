# 07 PSTN trunk setup

**Stage 1** (final module of the stage)

## Objectives

- Build the SIP trunk to the carrier and the leg to the IP PBX
- Verify with test calls
- Know the TDM and analog alternatives

## Design

```mermaid
flowchart LR
    CAR["Carrier SBC<br/>10.0.0.50:5060"] <-->|"SG_CARRIER<br/>Ethernet 2, 10.0.0.11"| EDGE["Edge"]
    EDGE <-->|"SG_PBX<br/>Ethernet 1, 192.168.1.11"| PBX["IP PBX<br/>192.168.1.50:5060"]
```

## SIP trunk checklist (from the carrier)

| Item | Lab value |
|---|---|
| Carrier peer | `10.0.0.50`, UDP 5060 |
| DID range | `+1 212 555 0100` to `0199` |
| Channels | 30 |
| Codecs | G.711 A-law, µ-law |
| DTMF | RFC 2833 |
| Authentication | IP-based (carrier allows `10.0.0.11`) |
| Number format | E.164 |

## Build

Follow the order in [Module 05](05-config-model.md).

| # | Object | Name | Settings |
|---|---|---|---|
| 1 | Interfaces and routes | | Per [Module 04](04-ip-fqdn-dns.md) |
| 2 | SIP profile | `CARRIER_PROFILE`, `PBX_PROFILE` | Defaults, adjust per peer |
| 3 | SIP server table | `CARRIER_SRV` | `10.0.0.50`, UDP 5060, monitoring: SIP Options |
| 4 | SIP server table | `PBX_SRV` | `192.168.1.50`, 5060, monitoring: SIP Options |
| 5 | Media list | `G711_LIST` | PCMA, PCMU |
| 6 | Signaling group | `SG_CARRIER` | Listen on Ethernet 2 address, UDP 5060, server table `CARRIER_SRV`, profile `CARRIER_PROFILE`, media list `G711_LIST`, channels 30, routing table `CRT_FROM_CARRIER` |
| 7 | Signaling group | `SG_PBX` | Listen on Ethernet 1 address, 5060, server table `PBX_SRV`, profile `PBX_PROFILE`, media list `G711_LIST`, channels 30, routing table `CRT_FROM_PBX` |
| 8 | Transformation tables | `TT_CARRIER_TO_PBX`, `TT_PBX_TO_CARRIER` | Per [Module 06](06-codec-media-policy.md) |
| 9 | Call routing table | `CRT_FROM_CARRIER` | Entry 1: called `+12125550` + 3 digits to `SG_PBX` with `TT_CARRIER_TO_PBX`. Last entry: Deny. |
| 10 | Call routing table | `CRT_FROM_PBX` | Entry 1: called `9` + 10 digits to `SG_CARRIER` with `TT_PBX_TO_CARRIER`. Entry 2: emergency number to `SG_CARRIER`, no transformation. Last entry: Deny. |

Carrier side: allow the Edge WAN address `10.0.0.11`.
Firewall: allow SIP 5060 and the RTP range (lab: UDP 16384-32767) between the carrier and `10.0.0.11` only.

## Call flows

### Inbound: PSTN to PBX phone

```mermaid
sequenceDiagram
    participant C as Carrier
    participant E as Edge
    participant P as PBX
    C->>E: INVITE +12125550123
    E->>E: CRT_FROM_CARRIER, TT_CARRIER_TO_PBX
    E->>P: INVITE 1123
    P-->>E: 180 Ringing
    E-->>C: 180 Ringing
    P-->>E: 200 OK
    E-->>C: 200 OK
    C<<->>P: RTP (anchored on Edge)
```

### Outbound: PBX phone to PSTN

```mermaid
sequenceDiagram
    participant P as PBX
    participant E as Edge
    participant C as Carrier
    P->>E: INVITE 912125550199 (from 1123)
    E->>E: CRT_FROM_PBX, TT_PBX_TO_CARRIER
    E->>C: INVITE +12125550199 (from +12125550123)
    C-->>E: 200 OK
    E-->>P: 200 OK
```

## Alternatives to a SIP trunk

| Interface | Signaling group | Note |
|---|---|---|
| PRI (T1/E1) | ISDN | Hardware models with line cards. Use the same routing tables. |
| Analog line (FXO) | CAS | Backup or emergency line |
| Analog phone or fax (FXS) | CAS | Ribbon recommends no more than 24 FXS ports per analog CAS signaling group on the SBC 2000. A CAS signaling profile must exist first. |

Easy Configuration scenarios exist for SIP Trunk to IP PBX and ISDN PSTN to IP PBX.

## Verification

| Step | Check | Expected |
|---|---|---|
| 1 | Server table `CARRIER_SRV` status | Up (OPTIONS answered) |
| 2 | Server table `PBX_SRV` status | Up |
| 3 | Inbound test call to `+12125550123` | Phone `1123` rings, two-way audio |
| 4 | Outbound call to `912125550199` | Carrier receives `+12125550199`, caller ID `+12125550123` |
| 5 | Call in WebUI monitoring | Shows both legs and codec |
| 6 | Call limit test | Call 31 is rejected |

## Failure points

| Symptom | Likely cause | Check |
|---|---|---|
| Server table down | Route, firewall, carrier does not answer OPTIONS | Ping, packet capture |
| 403 from carrier | Edge address not allowed | Carrier allow-list |
| 404 on inbound | Transformation or routing entry mismatch | Trace: called number in and out |
| 488 | No common codec | Media lists on both legs |
| One-way audio | RTP range blocked, wrong media address | Firewall, SDP `c=` |
| Caller ID wrong | Calling transformation | `TT_PBX_TO_CARRIER` |

## Lab

1. Build the objects in the table.
2. Place the four test calls.
3. Break something on purpose: remove the PCMA codec from the PBX leg. Read the 488 in the trace and fix it.

## Self-check

<details markdown="1"><summary>What does the Edge change on the outbound INVITE to the carrier?</summary>

New Call-ID, Via, Contact and SDP address (its own WAN address). Called and calling numbers in E.164.

</details>
<details markdown="1"><summary>How does the Edge know the carrier is unreachable?</summary>

SIP Options monitoring on the server table. Missed OPTIONS mark the peer down.

</details>
## Stage 1 complete

You have a standalone Edge: PSTN trunk to local PBX. Stage 2 adds the Core SBC: [Module 08](08-design-edge-core.md).
