# 05 Configuration model

**Stage 1**

## Objectives

- Name every object in the call path and its role
- Follow the build order
- Draw the dependency map from memory

## Build order

| # | Object | WebUI area |
|---|---|---|
| 1 | Ethernet ports, logical interfaces | `Node Interfaces` |
| 2 | Static routes | Routing |
| 3 | SIP profiles | `SIP > SIP Profiles` |
| 4 | Certificates, TLS profile (if TLS) | Security |
| 5 | SIP server tables | `SIP > SIP Server Tables` |
| 6 | Message manipulation (if needed) | `SIP > Message Manipulation` |
| 7 | Media profiles, SDES-SRTP profiles (if SRTP) | `Media` |
| 8 | Media lists | `Media > Media Lists` |
| 9 | Signaling groups (SIP, ISDN, CAS) | `Settings > Signaling Groups` |
| 10 | Transformation tables | `Call Routing` |
| 11 | Call routing tables | `Call Routing` |

Create dependencies first. A signaling group needs the server table, profile and routing table it points to.

## Objects

| Object | Role |
|---|---|
| SIP profile | SIP behavior and timers for a peer type |
| SIP server table | Peer addresses (IP or FQDN), port, transport, health monitoring |
| Media profile | One codec and its settings |
| Media list | Ordered codec set offered or accepted on a leg |
| SDES-SRTP profile | Key exchange and cipher for SRTP |
| TLS profile | Certificate and trust for TLS |
| Signaling group | One leg: interface, listen port, peer table, profile, media list, channel count, call routing table |
| Transformation table | Number and name manipulation, match then change |
| Call routing table | Ordered entries: match, transformation table, destination signaling group(s), media list, transcoding |
| Message manipulation | SIP header rules |

SIP server table monitoring options: **None** (no monitoring) or **SIP Options** (OPTIONS keepalive to the server).

Signaling group types: **SIP**, **ISDN**, **CAS** (analog). A SIP signaling group takes 1 to 960 channels.

## Call route entry

| Field | Meaning |
|---|---|
| Transformation table | Applied to the call on this route |
| Destination signaling groups | One or more egress legs |
| Media list | Codec set for this route |
| Media transcoding | Enabled only when licensed and needed |
| Deny | Reject calls that match, with a cause code |

Media transcoding needs a transcoding license.

## Dependency map

```mermaid
flowchart TD
    IF["Interfaces + routes"] --> SG["Signaling group"]
    SP["SIP profile"] --> SG
    ST["SIP server table"] --> SG
    ML["Media list"] --> SG
    MP["Media profiles"] --> ML
    TLS["TLS profile / SRTP profile"] --> SG
    MM["Message manipulation"] --> SG
    SG --> CRT["Call routing table<br/>(per ingress signaling group)"]
    TT["Transformation table"] --> CRT
    CRT --> SG2["Destination signaling group"]
```

## Call path through the objects

```mermaid
sequenceDiagram
    participant C as Carrier
    participant IN as Ingress signaling group
    participant R as Call routing table
    participant T as Transformation table
    participant OUT as Egress signaling group
    participant P as PBX
    C->>IN: INVITE +12125550123
    IN->>R: Use the table assigned to this group
    R->>T: Matching entry, apply transformation
    T-->>R: Called number 1123
    R->>OUT: Destination signaling group
    OUT->>P: INVITE 1123
```

## Easy Configuration wizard result

The wizard builds a full set of these objects for a scenario. Review them in the WebUI to see a working example. Rule: it adds objects and never edits existing ones.

## Lab

Draw the dependency map for stage 1 (carrier and PBX legs). List the object names you will create.

<details markdown="1"><summary>Answer key</summary>

Interfaces and routes; SIP profiles `CARRIER_PROFILE`, `PBX_PROFILE`; server tables `CARRIER_SRV`, `PBX_SRV`; media profiles and list `G711_LIST`; signaling groups `SG_CARRIER`, `SG_PBX`; transformation tables `TT_CARRIER_TO_PBX`, `TT_PBX_TO_CARRIER`; call routing tables `CRT_FROM_CARRIER`, `CRT_FROM_PBX`.

</details>
## Self-check

<details markdown="1"><summary>Which object decides the destination leg for a call?</summary>

The call routing table assigned to the ingress signaling group.

</details>
<details markdown="1"><summary>Where do you change a called number?</summary>

In a transformation table referenced by the call routing entry.

</details>