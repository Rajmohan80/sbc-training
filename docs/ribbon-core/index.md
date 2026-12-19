# Ribbon Core SBC and PSX

**Stage 4:** Core SBC with PSX, centralized PSTN termination and Teams routing.

> [!NOTE]
> Status: planned. Written after Edge stages 1 to 3 are reviewed.

```mermaid
flowchart LR
    CAR["PSTN carriers<br/>HQ trunks"] <--> CORE["Core SBC"]
    CORE <-->|"routing query"| PSX["PSX"]
    CORE <-->|"Direct Routing"| TEAMS["Teams"]
    EDGE["Edge sites"] <-->|"SIP/TLS"| CORE
    BR["Branches without a local SBC"] -->|"WAN"| CORE
```

## Planned modules

1. Platform and ports: SBC 5000 series, 7000, SWe Core; management, packet, HA
2. Address context, zones, SIP signaling ports, IP peers, trunk groups
3. Routing labels and routes
4. PSX: role, policy objects, Core to PSX integration
5. Centralized PSTN termination at HQ (branch Model B)
6. Teams Direct Routing on Core: certificate, FQDN, zones, tenant
7. Edge hand-off from the Core side
8. CLI: modes, set, commit, show
9. Security and troubleshooting
