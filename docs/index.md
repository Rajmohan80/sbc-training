# SBC Training

Technical training on Session Border Controllers for engineers who know networking and voice.

## Courses

| Course | Scope | Status |
|---|---|---|
| [Foundations](foundations/index.md) | SIP/RTP primer, SBC concepts, glossary | ✅ Ready |
| [Ribbon Edge (SBC 1000/2000)](ribbon-edge/index.md) | Four stages: Edge with PSTN; Edge to Core to Teams; Edge with PSTN and Teams; Core with PSX | ✅ Stages 1-3 ready |
| [Ribbon Core SBC + PSX](ribbon-core/index.md) | Stage 4: central PSTN, PSX routing, Teams Direct Routing | ⏳ Planned |
| [AudioCodes](audiocodes/index.md) | Mediant SBC | ⏳ Planned |

## Start here

| If you are | Read |
|---|---|
| New to SBCs | [SBC concepts](foundations/sbc-concepts.md), then [Ribbon portfolio](ribbon-edge/01-portfolio.md) |
| Familiar with SBCs, new to Ribbon Edge | [Stage 1: hardware and ports](ribbon-edge/02-hardware-ports.md) |
| Deploying Teams voice | [Teams via Core](ribbon-edge/10-teams-via-core.md) or [Teams direct from Edge](ribbon-edge/11-teams-direct.md) |
| Looking for a quick reference | [Cheat sheets](cheatsheets/index.md) |

## Four stages

| Stage | Design |
|---|---|
| 1 | Edge SBC with PSTN and local PBX |
| 2 | Edge to Core to Teams |
| 3 | Edge with PSTN and Teams together |
| 4 | Core with PSX, centralized PSTN and Teams routing |

## Reference design

```mermaid
flowchart LR
    PSTN["PSTN carrier"] <-->|"SIP trunk"| EDGE["Ribbon SBC Edge<br/>1000 / 2000"]
    EDGE <-->|"SIP/TLS + SRTP"| CORE["Ribbon SBC Core"]
    CORE <-->|"routing query"| PSX["PSX"]
    CORE <-->|"Direct Routing<br/>TLS 5061"| TEAMS["Microsoft Teams"]
```

## Conventions

- All addresses, names and numbers are lab examples. See [Labs](labs/index.md) for the addressing plan.
- Menu names and object names are from recent Ribbon and AudioCodes software. They change between releases; confirm the click path in the vendor guide for your release.
- Each module page contains the lesson, a lab and a self-check.
