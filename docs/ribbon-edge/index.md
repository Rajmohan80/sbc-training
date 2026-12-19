# Ribbon Edge SBC (SBC 1000 / SBC 2000)

**Audience:** engineers with networking and voice experience, new to SBCs.
**Prerequisite:** [Foundations](../foundations/index.md).

The course is built in four stages. Each stage adds one connection to the previous design.

| Stage | Design | Modules | Status |
|---|---|---|---|
| 1 | Edge SBC with PSTN and a local IP PBX | 00-07 | ✅ Ready |
| 2 | Edge to Core SBC to Teams | 08-10 | ✅ Ready |
| 3 | Edge with PSTN and Teams together (Teams direct from Edge) | 11 | ✅ Ready |
| 4 | Core SBC with PSX: centralized PSTN termination and Teams routing | [Core + PSX course](../ribbon-core/index.md) | ⏳ Planned |

## Stage 1: Edge SBC with PSTN

```mermaid
flowchart LR
    CAR["PSTN carrier<br/>10.0.0.50"] <-->|"SIP trunk"| EDGE["Ribbon SBC Edge"]
    EDGE <-->|"SIP"| PBX["IP PBX + phones<br/>192.168.1.0/24"]
```

## Stage 2: Edge to Core to Teams

```mermaid
flowchart LR
    CAR["PSTN carrier"] <--> EDGE["Ribbon SBC Edge"]
    EDGE <-->|"SIP/TLS + SRTP"| CORE["Core SBC + PSX"]
    CORE <-->|"Direct Routing"| TEAMS["Teams"]
```

## Stage 3: Edge with PSTN and Teams together

```mermaid
flowchart LR
    CAR["PSTN carrier"] <--> EDGE["Ribbon SBC Edge"]
    EDGE <-->|"TLS 5061 via<br/>internet firewall"| TEAMS["Teams"]
    EDGE <--> PBX["IP PBX (optional)"]
```

## Stage 4: Core SBC with PSX

```mermaid
flowchart LR
    CAR["PSTN carriers"] <--> CORE["Core SBC"]
    CORE <--> PSX["PSX"]
    CORE <--> TEAMS["Teams"]
    EDGE["Edge sites"] <--> CORE
```

## Modules

| # | Module | Stage | Status |
|---|---|---|---|
| 00 | [Welcome and lab guide](00-welcome.md) | 1 | ✅ |
| 01 | [Ribbon portfolio and roles](01-portfolio.md) | 1 | ✅ |
| 02 | [Hardware and ports](02-hardware-ports.md) | 1 | ✅ |
| 03 | [Management and initial setup](03-mgmt-initial-setup.md) | 1 | ✅ |
| 04 | [IP schema, FQDN, DNS, certificates](04-ip-fqdn-dns.md) | 1 | ✅ |
| 05 | [Configuration model](05-config-model.md) | 1 | ✅ |
| 06 | [Codec, media and policy](06-codec-media-policy.md) | 1 | ✅ |
| 07 | [PSTN trunk setup](07-pstn-trunk.md) | 1 | ✅ |
| 08 | [Design: Edge and Core](08-design-edge-core.md) | 2 | ✅ |
| 09 | [Edge to Core trunk](09-edge-to-core.md) | 2 | ✅ |
| 10 | [Teams via Core SBC](10-teams-via-core.md) | 2 | ✅ |
| 11 | [Teams direct from Edge, with PSTN](11-teams-direct.md) | 3 | ✅ |
| 12 | [SIP manipulation](12-sip-manipulation.md) | all | ⏳ |
| 13 | [Resilience and survivability](13-resilience.md) | all | ⏳ |
| 14 | [Security hardening](14-security.md) | all | ⏳ |
| 15 | [CLI and REST](15-cli-rest.md) | all | ⏳ |
| 16 | [Operations runbook](16-operations.md) | all | 📝 Draft |
| 17 | [Troubleshooting and log analysis](17-troubleshooting.md) | all | ⏳ |
| 18 | [Capstone](18-capstone.md) | all | 📝 Draft |
| 19 | [Example configuration (text listing)](19-example-config.md) | 2, 3 | ✅ |

## Page format

Every module page has: Objectives, Lesson, Lab, Self-check.

> [!NOTE]
> **Menu paths**
> WebUI paths are written as `Settings > SIP > SIP Server Tables`. Menus change between releases. Confirm the path in the Ribbon SBC Edge documentation for your release.