# 01 Ribbon portfolio and roles

## Objectives

- Place Edge, Core and PSX in the right role
- Tell SBC 1000/2000 apart from other Ribbon product lines
- Know the Edge management interfaces

## Portfolio

| Family | Products | Typical use |
|---|---|---|
| SBC Edge | SBC 1000, SBC 2000 (appliances), SBC SWe Edge (software) | Enterprise sites and branches |
| SBC Core | SBC 5000 series, 7000, SWe Core | Data centre, aggregation, carrier |
| PSX | Policy and routing server | Central routing decisions for Core |
| RAMP | Application Management Platform | Central management and reporting |

> [!WARNING]
> **Not the same product**
> EdgeMarc is a separate Ribbon product line. This course covers the **SBC 1000 and SBC 2000** (SBC Edge portfolio).
## SBC Edge platforms

| Platform | Max concurrent calls | Legacy interfaces |
|---|---|---|
| SBC 1000 | 192 | T1/E1, BRI, FXS, FXO (SKU dependent) |
| SBC 2000 | 600 | T1/E1, FXS (SKU dependent) |
| SBC SWe Edge | Software, license-sized | IP only |

Capacity and port counts vary by SKU and release. Confirm against the datasheet.

## Edge vs Core

| | SBC Edge | SBC Core |
|---|---|---|
| Used for | Site, branch, enterprise edge | Data centre, central, carrier |
| Scale | Hundreds of calls | Thousands and more |
| Line ports (PRI, FXS, FXO) | Yes (hardware models) | No, IP only |
| Management | WebUI, REST API, RAMP | EMA web tool, CLI |
| Main objects | Signaling groups, call routing tables | Zones, IP peers, trunk groups, routing labels |
| Routing | Local call routing tables | Local or via PSX |

## Management interfaces (Edge)

| Interface | Use |
|---|---|
| WebUI (HTTPS) | Configuration, real-time monitoring of channels, calls and alarms, logging, licensing, upgrades |
| REST API | Consistent configuration and deployment across many systems |
| RAMP | Central management and reporting for many sites |

## Roles in this course

| Component | Role |
|---|---|
| Edge | Carrier trunk termination, local policy, number normalization, local survivability, direct Teams connection (stage 3) |
| Core | Central SBC, Teams Direct Routing peer (stage 2), aggregation of Edge sites |
| PSX | Routing and policy decisions queried by Core |

## Self-check

<details markdown="1"><summary>Which Ribbon product terminates a carrier trunk with FXO backup at a 50-user branch?</summary>

SBC Edge (SBC 1000). Core has no line ports.

</details>
<details markdown="1"><summary>Is an EdgeMarc the same as an SBC 1000?</summary>

No. EdgeMarc is a different product line.

</details>