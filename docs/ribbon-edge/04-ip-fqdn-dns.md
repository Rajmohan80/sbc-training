# 04 IP schema, FQDN, DNS and certificates

**Stage 1**

## Objectives

- Build the interface, VLAN and route plan for the Edge
- Define FQDNs and DNS records
- Know where certificates and TLS profiles are used

## Interface model

| Layer | Object | Menu |
|---|---|---|
| Physical | Ethernet ports | `Settings > Node Interfaces > Ports` |
| Logical | IP interface (address, VLAN) per port | `Settings > Node Interfaces` |
| Routing | Static routes, default gateway | `Settings > Routing` (verify per release) |

One logical interface per network keeps signaling groups simple: each signaling group listens on one interface.

## Lab address plan

| Interface | Network | Address | Gateway |
|---|---|---|---|
| Admin (management) | `192.168.100.0/24` | `192.168.100.11` | `192.168.100.1` |
| Ethernet 1 (LAN) | `192.168.1.0/24` | `192.168.1.11` | `192.168.1.1` |
| Ethernet 2 (WAN) | `10.0.0.0/24` | `10.0.0.11` | `10.0.0.1` |

`10.0.0.0/24` stands for a public, carrier-facing range.

## Static routes

| Destination | Next hop | Purpose |
|---|---|---|
| `0.0.0.0/0` | `10.0.0.1` | Default route toward carrier |
| `192.168.2.0/24` | `192.168.1.1` | Core network (stage 2) |
| `192.168.100.0/24` | `192.168.100.1` | Management (if not directly connected) |

Rule: one default route. Specific routes for internal networks.

## FQDN and DNS plan

| Name | Type | Value | Use |
|---|---|---|---|
| `sbc-edge01.demo.sbc.com` | A | `192.168.1.11` | Edge internal name |
| `sbc-edge01-wan.demo.sbc.com` | A | `10.0.0.11` | Edge carrier-facing name |
| `carrier.demo.sbc.com` | A | `10.0.0.50` | Carrier SBC |
| `core01.demo.sbc.com` | A | `192.168.2.21` | Core SBC (stage 2) |
| `pbx.demo.sbc.com` | A | `192.168.1.50` | IP PBX |
| `infra.demo.sbc.com` | A | `192.168.100.5` | DNS, NTP, syslog |

| Setting | Value |
|---|---|
| DNS servers | `192.168.100.5` (primary) and a second resolver |
| Peer addressing | Use IP in the SIP server table for fixed peers. Use FQDN when the peer has several addresses or changes. |
| Time | NTP is required. Certificates and logs depend on correct time. |

## Certificates and TLS

| Item | Detail |
|---|---|
| Used for | TLS on the Core trunk (stage 2) and on the Teams trunk (stage 3) |
| Objects | SBC certificate, TLS profile, trusted CA |
| Names | Certificate CN or SAN must match the FQDN the peer connects to |
| Stage 1 | Not needed: carrier and PBX legs use UDP/TCP without TLS |
| Stage 3 | Public CA certificate required for the Teams-facing FQDN. See [Module 11](11-teams-direct.md). |

## Lab

1. Configure the three interfaces and the default route.
2. Create the DNS records above.
3. From the Edge, confirm: gateway reachable on each interface, `carrier.demo.sbc.com` resolves.

## Self-check

<details markdown="1"><summary>Why use one default route and specific routes for internal networks?</summary>

With two or more default routes the Edge cannot choose a path predictably. Internal networks (Core, management) need their own next hops.

</details>
<details markdown="1"><summary>When is an IP address better than an FQDN in a SIP server table?</summary>

A fixed single-address peer (for example a carrier SBC with IP authentication). FQDN suits peers with several addresses.

</details>