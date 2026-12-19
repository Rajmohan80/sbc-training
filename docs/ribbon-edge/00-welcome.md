# 00 Welcome and lab guide

## Objectives

- Know the four stages and what each adds
- Identify every device, network and number in the lab

## Stages

| Stage | Adds | Edge legs (signaling groups) |
|---|---|---|
| 1 | PSTN trunk and local IP PBX | Carrier, PBX |
| 2 | Core SBC and Teams via Core | Carrier, PBX, Core |
| 3 | Teams direct from Edge | Carrier, PBX, Teams |
| 4 | Core + PSX centralization | Covered in the Core + PSX course |

## Lab topology (all stages)

```mermaid
flowchart LR
    subgraph BR["Branch site"]
        PH["IP phones<br/>192.168.1.0/24"]
        PBX["IP PBX<br/>192.168.1.50"]
        EDGE["sbc-edge01<br/>LAN 192.168.1.11<br/>WAN 10.0.0.11<br/>MGMT 192.168.100.11"]
    end
    subgraph HQ["HQ site (stage 2 and 4)"]
        CORE["core01<br/>INT 192.168.2.21<br/>EXT 10.0.1.21"]
        PSX["psx01<br/>192.168.2.31"]
    end
    CAR["carrier.demo.sbc.com<br/>10.0.0.50"]
    TEAMS["Microsoft Teams"]
    PH --- PBX --- EDGE
    EDGE <-->|"SIP trunk"| CAR
    EDGE <-->|"stage 2: TLS 5061"| CORE
    CORE --- PSX
    CORE <-->|"stage 2: TLS 5061"| TEAMS
    EDGE <-.->|"stage 3: TLS 5061 via firewall"| TEAMS
```

Addressing is in [Labs](../labs/index.md).

## Conventions

| Item | Rule |
|---|---|
| Addresses | Internal `192.168.x.x`, external `10.0.x.x`, domain `demo.sbc.com` |
| Numbers | E.164 on carrier, Core and Teams legs. Local PBX uses 4-digit extensions. |
| Menu paths | `Settings > SIP > SIP Server Tables` style. Verify per release. |
| Self-check | Collapsible answers at the end of each module |

## Lab

Draw the stage 1 topology from memory. For each link write: protocol, port, and which side initiates.

<details markdown="1"><summary>Answer key</summary>

| Link | Protocol | Port | Initiator |
|---|---|---|---|
| Edge to carrier | SIP/UDP | 5060 (per carrier) | Both |
| Edge to PBX | SIP/UDP or TCP | 5060 | Both |
| Admin to Edge | HTTPS | 443 | Admin |

</details>