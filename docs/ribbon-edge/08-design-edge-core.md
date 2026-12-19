# 08 Design: Edge and Core

**Stage 2**

## Objectives

- Describe the reference setup and the role of each leg
- Show PSTN connectivity and the hand-off to Core
- Choose between a branch with a local Edge and a centralized PSTN
- Trace a Teams-bound PSTN call hop by hop

## Reference setup

| Component | Role |
|---|---|
| Ribbon SBC Edge | PSTN-facing SBC at the site |
| Ribbon SBC Core | Central SBC. Teams Direct Routing peer. |
| PSX | Routing and policy server for Core |
| Carrier SBC | PSTN provider SIP trunk peer |
| Phones / PBX | Site users (and legacy devices) |
| Microsoft Teams | Cloud voice, reached through Core (module 10) or Edge (module 11) |

```mermaid
flowchart LR
    CAR["Carrier SBC<br/>10.0.0.50"] <-->|"Leg 1<br/>SIP trunk"| EDGE["Edge<br/>sbc-edge01"]
    EDGE <-->|"Leg 2<br/>SIP/TLS 5061 + SRTP"| CORE["Core<br/>core01"]
    CORE <-->|"routing query"| PSX["PSX"]
    CORE <-->|"Leg 3<br/>TLS 5061 + SRTP"| TEAMS["Teams"]
    PBX["Local phones / PBX"] <-->|"Leg 4 (optional)"| EDGE
```

## Legs on the Edge

Each leg is one signaling group on the Edge.

| Leg | Peer | Transport | Auth | Media |
|---|---|---|---|---|
| 1 Carrier | `carrier.demo.sbc.com` `10.0.0.50` | SIP/UDP 5060 (per carrier) | IP or register | RTP, G.711 |
| 2 Core | `core01.demo.sbc.com` `192.168.2.21` | SIP/TLS 5061 | Mutual TLS | SRTP |
| 3 Teams direct (module 11) | `sip.pstnhub.microsoft.com` | SIP/TLS 5061 | Mutual TLS | SRTP |
| 4 Local PBX / analog (optional) | `192.168.1.x`, FXS/FXO/PRI | SIP or TDM | per device | RTP |

## Edge to Core hand-off

| Item | Edge sends to Core |
|---|---|
| Called number | E.164 (`+1212...`) |
| Calling number | E.164 |
| Source identification | Edge trunk name or tag in the SIP message, if Core policy needs it |
| Transport | SIP/TLS 5061 |
| Media | SRTP |

Core/PSX uses called number, calling number and source trunk to choose the destination (Teams, PBX, other).

## Call flows

### Inbound: PSTN to Teams user (via Core)

```mermaid
sequenceDiagram
    participant C as Carrier
    participant E as Edge
    participant K as Core
    participant P as PSX
    participant T as Teams
    C->>E: INVITE +12125550123
    E->>E: Transform, route to Core
    E->>K: INVITE +12125550123 (TLS)
    K->>P: Routing query
    P-->>K: Destination = Teams trunk
    K->>T: INVITE +12125550123 (TLS)
    T-->>K: 200 OK
    K-->>E: 200 OK
    E-->>C: 200 OK
    C<<->>T: Media (anchored on Edge and Core)
```

### Outbound: Teams user to PSTN

```mermaid
sequenceDiagram
    participant T as Teams
    participant K as Core
    participant P as PSX
    participant E as Edge
    participant C as Carrier
    T->>K: INVITE +14155550111
    K->>P: Routing query
    P-->>K: Destination = Edge trunk
    K->>E: INVITE +14155550111
    E->>E: Transform, route to carrier
    E->>C: INVITE +14155550111
    C-->>E: 200 OK
    E-->>K: 200 OK
    K-->>T: 200 OK
```

## Branch models

### Model A: Branch has its own Edge (local PSTN)

```mermaid
flowchart LR
    LP["Local PSTN<br/>branch DID range"] --- E["Edge 1000/2000<br/>branch SBC, local breakout"]
    E <-->|"SIP/TLS over WAN"| C["SBC Core HQ<br/>central cluster + PSX routing"]
    E --- PH["Branch phones<br/>Teams / UC endpoints"]
```

- Local survivability: Edge keeps local PSTN calls alive if WAN to Core is down.
- PSX controls routing while WAN is up. Edge falls back to its local call routing table when WAN is down.

### Model B: Branch has no local SBC (PSTN centralized at HQ)

```mermaid
flowchart LR
    BE["Branch endpoints<br/>Teams / UC<br/>no local PSTN"] --- WAN["WAN / MPLS"] --- C["SBC Core HQ cluster<br/>all PSTN trunks terminate here"]
    C --- HP["PSTN<br/>HQ trunks"]
```

- No local breakout. WAN outage means no PSTN calls and no local emergency calls.

| | Model A | Model B |
|---|---|---|
| Local SBC | Yes (Edge) | No |
| PSTN at branch | Local trunk | Central trunks at HQ |
| WAN outage | Local PSTN calls continue | PSTN calls fail |
| Emergency calls | Local breakout | Needs location-aware routing |
| Cost | Hardware + trunk per site | Lower hardware, higher WAN dependence |
| Use when | Local numbers, survivability, analog/PRI devices | Small sites, strong WAN |

This course covers **Model A**.

## Responsibility matrix

| Function | Edge | Core | PSX |
|---|---|---|---|
| Carrier trunk termination | X | | |
| Analog / PRI interfaces | X | | |
| Number normalization to E.164 | X | | |
| Local fallback routing | X | | |
| Central routing decision | | X (executes) | X (decides) |
| Teams Direct Routing peer (module 10) | | X | |
| Teams certificate and tenant FQDN (module 10) | | X | |
| Aggregation of many sites | | X | |

## Teams connectivity options

| Section | Design | When |
|---|---|---|
| [Module 10: Teams via Core](10-teams-via-core.md) | Edge sends all Teams calls to Core. Core connects to Teams. | Standard design |
| [Module 11: Teams direct from Edge](11-teams-direct.md) | Edge connects to Teams through the local internet firewall. | Site without a reachable Core, local internet breakout, pilot |

## Lab

Trace a call from the carrier to a Teams user in the lab. For each hop write: source, destination, protocol, port, what the device changes.

<details markdown="1"><summary>Answer key</summary>

| Hop | From | To | Protocol | Change |
|---|---|---|---|---|
| 1 | Carrier `10.0.0.50` | Edge `10.0.0.11` | SIP/UDP 5060 | None |
| 2 | Edge `192.168.1.11` | Core `192.168.2.21` | SIP/TLS 5061 | New Call-ID, Via, Contact, SDP; numbers to E.164 |
| 3 | Core `192.168.2.21` | PSX | Routing query | None on the call |
| 4 | Core `10.0.1.21` | Teams proxy | SIP/TLS 5061 | New Call-ID, Via, Contact, SDP |

</details>
## Self-check

<details markdown="1"><summary>Which device holds the Teams certificate in module 10?</summary>

Core SBC. The Edge needs a certificate only for its TLS trunk to Core.

</details>
<details markdown="1"><summary>What does the Edge do when Core is unreachable?</summary>

The Core signaling group goes down. Calls use the next entry in the local call routing table (for example local PSTN, analog or PRI paths).

</details>
Next: [Module 09 Edge to Core trunk](09-edge-to-core.md).
