# Labs and addressing plan

All courses use one example addressing plan. Values are placeholders only.

> [!NOTE]
> **Address ranges**
> - **Internal** = private ranges `192.168.x.x`.
> - **External** = `10.0.x.x`. It stands in for public addresses (carrier side, internet side).
> - Domain = `demo.sbc.com` (example only).
## Networks

| Network | Range | Purpose |
|---|---|---|
| Management | `192.168.100.0/24` | Admin access to all SBCs, PSX, syslog, NTP |
| Branch voice LAN | `192.168.1.0/24` | Branch phones, Edge LAN interface |
| HQ voice LAN | `192.168.2.0/24` | Core SBC and PSX internal interfaces |
| Carrier-facing (external) | `10.0.0.0/24` | Edge WAN interface and carrier SBC |
| Teams-facing (external) | `10.0.1.0/24` | Core SBC external interface |
| Edge DMZ (design 2.2 only) | `192.168.50.0/24` | Edge external leg behind the internet firewall |

## Devices

| Device | FQDN | Management | Internal | External |
|---|---|---|---|---|
| Ribbon SBC Edge | `sbc-edge01.demo.sbc.com` | `192.168.100.11` | `192.168.1.11` | `10.0.0.11` |
| Ribbon SBC Core | `core01.demo.sbc.com` | `192.168.100.21` | `192.168.2.21` | `10.0.1.21` |
| PSX | `psx01.demo.sbc.com` | `192.168.100.31` | `192.168.2.31` | none |
| Carrier SBC (peer) | `carrier.demo.sbc.com` | n/a | n/a | `10.0.0.50` |
| Edge for design 2.2 | `sbc-teams.demo.sbc.com` | `192.168.100.12` | `192.168.1.12` | DMZ `192.168.50.12`, firewall public `10.0.2.100` |
| DNS / NTP / syslog | `infra.demo.sbc.com` | `192.168.100.5` | | |

## Gateways and routes

| Network | Gateway |
|---|---|
| Branch voice LAN | `192.168.1.1` |
| HQ voice LAN | `192.168.2.1` |
| Management | `192.168.100.1` |
| Carrier-facing | `10.0.0.1` |
| Teams-facing | `10.0.1.1` |

Branch to HQ traffic (`192.168.1.0/24` to `192.168.2.0/24`) is routed over the WAN by the branch router.

## Numbers

| Item | Value |
|---|---|
| DID range | `+1 212 555 0100` to `+1 212 555 0199` |
| Pilot DID | `+1 212 555 0100` |
| Extensions | `1000` to `1199` |
| Normalized format on all SBC legs | E.164 (`+1212...`) |

## Ports

| Leg | Protocol and port |
|---|---|
| Carrier trunk | SIP/UDP 5060 (or TCP/TLS per carrier) |
| Edge to Core | SIP/TLS 5061, SRTP |
| Core to Teams | SIP/TLS 5061, SRTP |
| RTP/SRTP range (example) | UDP 16384-32767 |
| Management | HTTPS 443, SSH 22 (management network only) |

## Lab index

| Lab | Module | Stage | Status |
|---|---|---|---|
| Label the lab topology | [00](../ribbon-edge/00-welcome.md) | 1 | ✅ |
| Label the hardware, cable the lab | [02](../ribbon-edge/02-hardware-ports.md) | 1 | ✅ |
| Initial Setup, license, NTP, syslog | [03](../ribbon-edge/03-mgmt-initial-setup.md) | 1 | ✅ |
| Interfaces, routes, DNS | [04](../ribbon-edge/04-ip-fqdn-dns.md) | 1 | ✅ |
| Codecs and number plan | [06](../ribbon-edge/06-codec-media-policy.md) | 1 | ✅ |
| Carrier trunk and PBX leg, test calls | [07](../ribbon-edge/07-pstn-trunk.md) | 1 | ✅ |
| Trace a Teams-bound PSTN call | [08](../ribbon-edge/08-design-edge-core.md) | 2 | ✅ |
| Edge to Core trunk | [09](../ribbon-edge/09-edge-to-core.md) | 2 | ✅ |
| Teams direct from Edge, combined routing | [11](../ribbon-edge/11-teams-direct.md) | 3 | ✅ |
| Remaining labs | 12-18, Core + PSX | | ⏳ |
