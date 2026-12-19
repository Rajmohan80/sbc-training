# 11 Teams direct from Edge, with PSTN and Teams together

**Stage 3**

The Edge connects to Teams itself. Signaling and media leave through the site internet firewall. No Core in the Teams path.

## Objectives

- Know when to use this design
- List every requirement: public IP, FQDN, certificate, firewall, tenant
- Build the Edge side and the tenant side

## When to use

| Use | Do not use |
|---|---|
| Site has local internet breakout | Core SBC and PSX should own all routing |
| Core is not reachable or not deployed | Many sites would each need a public IP, certificate and tenant trunk |
| Pilot or small site | Central policy is required |

Pick **one** path per Teams voice route. Do not send the same users through both [module 10](10-teams-via-core.md) and this module.

## Topology

```mermaid
flowchart LR
    CAR["Carrier<br/>10.0.0.50"] <--> EDGE["Edge<br/>DMZ 192.168.50.12<br/>LAN 192.168.1.12"]
    EDGE <--> FW["Internet firewall<br/>public 10.0.2.100<br/>1:1 NAT"]
    FW <-->|"TLS 5061 + SRTP"| TEAMS["Teams SIP proxies<br/>and media processors"]
    EDGE --- PH["Local phones"]
```

> [!NOTE]
> `10.0.2.100` stands for a public address in this lab. In production it is a routable public IP.
## Requirements

| # | Requirement | Lab example |
|---|---|---|
| 1 | Public IP for the SBC (static NAT is allowed) | `10.0.2.100` mapped to `192.168.50.12` |
| 2 | Public DNS A record for the SBC FQDN | `sbc-teams.demo.sbc.com` to `10.0.2.100` |
| 3 | FQDN domain registered in the Microsoft 365 tenant | `demo.sbc.com` (not `*.onmicrosoft.com`) |
| 4 | Certificate: FQDN as CN or SAN, public CA in the Microsoft Trusted Root Program, Server Authentication EKU, key 2048 bit or more | CN `sbc-teams.demo.sbc.com` |
| 5 | Mutual TLS: trust the root of the Microsoft proxy certificate | Install the required root CAs in the Teams TLS trust store |
| 6 | Firewall rules for signaling and media | Below |
| 7 | No SIP ALG on the firewall | Disable |
| 8 | SBC FQDN unique (not used elsewhere, for example Azure Communication Services) | |

## Microsoft endpoints

| Item | Value |
|---|---|
| SIP proxies (priority order) | `sip.pstnhub.microsoft.com`, `sip2.pstnhub.microsoft.com`, `sip3.pstnhub.microsoft.com` |
| Signaling and media IP ranges | `52.112.0.0/14`, `52.120.0.0/14` |
| Rule | Allow the full ranges, not only the addresses DNS returns |

## Firewall rules

| Direction | Protocol | Source | Destination | Purpose |
|---|---|---|---|---|
| SBC to Microsoft | TCP (TLS) | SBC signaling port | `52.112.0.0/14`, `52.120.0.0/14` port **5061** | SIP signaling |
| Microsoft to SBC | TCP (TLS) | `52.112.0.0/14`, `52.120.0.0/14` source ports 1024-65535 | SBC public IP, SBC signaling port | SIP signaling |
| SBC to Microsoft | UDP | SBC media ports | `52.112.0.0/14`, `52.120.0.0/14` ports **3478-3481**, **49152-53247** | SRTP media |
| Microsoft to SBC | UDP | `52.112.0.0/14`, `52.120.0.0/14` source ports 3478-3481, 49152-53247 | SBC public IP, SBC media ports | SRTP media |

In-band DTMF is not supported on the Teams leg. Use RFC 2833.

Plan at least two media ports per concurrent call. Example: 20 calls need 40 or more UDP ports in the SBC media range.

With media bypass the media path differs. See Microsoft's media bypass planning article.

## NAT rules

| Item | Setting |
|---|---|
| NAT type | Static 1:1 (public to SBC DMZ address) |
| SBC setting | Configure the public IP as the NAT address for signaling and media so SIP headers and SDP carry `10.0.2.100` |
| SIP ALG | Off |
| Source port | Keep SBC signaling and media ports unchanged through the firewall |

## Edge configuration summary

| Object | Setting |
|---|---|
| Logical interface (DMZ) | `192.168.50.12/24`, gateway = firewall, NAT public `10.0.2.100` |
| DNS | Resolver reachable from the DMZ, resolves `*.pstnhub.microsoft.com` |
| Certificate | CN or SAN `sbc-teams.demo.sbc.com`, chain installed |
| TLS profile | TLS 1.2 or later, mutual authentication (confirm the current minimum in Microsoft documentation) |
| SIP server table `TEAMS_PROXIES` | `sip.pstnhub.microsoft.com`, `sip2...`, `sip3...`, TLS 5061, OPTIONS keepalive |
| Signaling group `TEAMS_DIRECT` | Listen TLS 5061, SRTP, SIP profile for Teams |
| SDES-SRTP profile | Cipher `AES_CM_128_HMAC_SHA1_80`. Teams uses SDES on the SBC leg (not DTLS-SRTP). |
| Media list | G.711 on the Teams leg. Transcode at the Edge if the carrier leg uses another codec. |
| Call routing table | Teams-originated calls to `FROM_CARRIER`. Carrier-originated calls for Teams DIDs to `TEAMS_DIRECT`. |
| Transformation | Called and calling number to E.164 on both legs |

> [!WARNING]
> **Verify per release**
> Ribbon provides a configuration wizard for Teams on the Edge. Object names and menu paths vary by release. Check the Ribbon SBC Edge guide for your release.
## Tenant configuration (PowerShell)

```powershell
# 1. Add the SBC as a PSTN gateway
New-CsOnlinePSTNGateway -Fqdn sbc-teams.demo.sbc.com `
  -SipSignalingPort 5061 `
  -MaxConcurrentSessions 20 `
  -Enabled $true

# 2. PSTN usage
Set-CsOnlinePstnUsage -Identity Global -Usage @{Add="Usage-Demo"}

# 3. Voice route to the gateway
New-CsOnlineVoiceRoute -Identity "VR-Demo" `
  -NumberPattern ".*" `
  -OnlinePstnGatewayList sbc-teams.demo.sbc.com `
  -Priority 1 `
  -OnlinePstnUsages "Usage-Demo"

# 4. Voice routing policy
New-CsOnlineVoiceRoutingPolicy -Identity "VRP-Demo" -OnlinePstnUsages "Usage-Demo"

# 5. Assign to a user and set the number
Grant-CsOnlineVoiceRoutingPolicy -Identity user1@demo.sbc.com -PolicyName "VRP-Demo"
Set-CsPhoneNumberAssignment -Identity user1@demo.sbc.com `
  -PhoneNumber "+12125550150" -PhoneNumberType DirectRouting
```

## Call flow

```mermaid
sequenceDiagram
    participant C as Carrier
    participant E as Edge
    participant F as Firewall (NAT)
    participant T as Teams
    C->>E: INVITE +12125550150
    E->>E: Transform, route to TEAMS_DIRECT
    E->>F: INVITE (TLS 5061, Contact = sbc-teams.demo.sbc.com)
    F->>T: INVITE (src 10.0.2.100)
    T-->>F: 200 OK
    F-->>E: 200 OK
    E-->>C: 200 OK
    E<<->>T: SRTP (UDP 3478-3481, 49152-53247)
```

## Edge with PSTN and Teams together

Stage 3 combines the carrier trunk (module 07) and the Teams leg on one Edge. The optional local PBX stays.

| Signaling group | Peer | Ingress routing table |
|---|---|---|
| `SG_CARRIER` | Carrier `10.0.0.50` | `CRT_FROM_CARRIER` |
| `SG_PBX` | IP PBX `192.168.1.50` | `CRT_FROM_PBX` |
| `TEAMS_DIRECT` | Teams proxies | `CRT_FROM_TEAMS` |

`CRT_FROM_CARRIER` (E.164 called number):

| Order | Match | Destination | Transformation |
|---|---|---|---|
| 1 | `+12125550150` to `+12125550199` (Teams DIDs) | `TEAMS_DIRECT` | None (stay E.164) |
| 2 | `+12125550100` to `+12125550149` (PBX DIDs) | `SG_PBX` | `TT_CARRIER_TO_PBX` |
| 3 | Any | Deny | |

`CRT_FROM_TEAMS`:

| Order | Match | Destination | Transformation |
|---|---|---|---|
| 1 | `+12125550100` to `+12125550149` (PBX DIDs) | `SG_PBX` | `TT_CARRIER_TO_PBX` |
| 2 | Any other E.164 | `SG_CARRIER` | None |

`CRT_FROM_PBX`: add an entry for Teams DIDs to `TEAMS_DIRECT` before the carrier entries. Convert the dialed extension to E.164 first.

Teams users call each other inside Teams. The Edge sees only PSTN and PBX traffic.

```mermaid
flowchart LR
    CAR["Carrier"] <--> EDGE["Edge"]
    PBX["IP PBX"] <--> EDGE
    EDGE <-->|"TLS 5061"| FW["Firewall"] <--> TEAMS["Teams"]
```

DID plan: `0100`-`0149` PBX, `0150`-`0199` Teams. A DID belongs to one side only.

## Verification

| Step | Check | Expected |
|---|---|---|
| 1 | `nslookup sbc-teams.demo.sbc.com` from the internet | `10.0.2.100` (lab placeholder) |
| 2 | TLS handshake to SBC port 5061 from outside | Certificate chain valid, CN matches |
| 3 | Edge sends OPTIONS to the three Microsoft proxies | 200 OK |
| 4 | Microsoft OPTIONS to SBC visible in the SIP log | Received, answered 200 OK |
| 5 | Teams user to PSTN test call | Rings, two-way audio |
| 6 | PSTN to Teams test call | Rings, two-way audio |
| 7 | PSTN to PBX test call at the same time | Rings extension `1123`, no change from Stage 1 |
| 8 | Teams to PBX extension | Routed through the Edge, E.164 on the Teams leg |

## Failure points

| Symptom | Likely cause | Check |
|---|---|---|
| TLS handshake fails | Certificate CN/SAN, chain, root not in trust store | Certificate details, TLS log |
| No OPTIONS from Microsoft | FQDN not public, tenant domain not registered, port 5061 blocked | DNS, firewall, tenant gateway status |
| OPTIONS 200 but calls fail 403/404 | Voice route, PSTN usage, number format | Tenant policy, called number |
| One-way or no audio | UDP ranges blocked, SIP ALG, wrong NAT address in SDP | Firewall log, SDP `c=` line |
| Call drops at 30 s | ACK or Contact address wrong | Contact header must carry the FQDN |

## Compare with Teams via Core (module 10)

| | Module 10: via Core | Module 11: direct from Edge |
|---|---|---|
| Public IP, FQDN, certificate | On Core only | On each Edge |
| Tenant trunks | One (Core) | One per Edge |
| Routing control | Central (PSX) | Local (Edge) |
| Firewall rules to Microsoft | Core site | Each Edge site |
| Scale | Many sites | Few sites |
| WAN dependency | Yes (Edge to Core) | No (internet only) |

## Lab

1. Fill the firewall table for a 40-call site (list the UDP port range you reserve).
2. Write the DNS record and the certificate subject for the Edge.
3. Draw the call flow when the Edge is behind NAT. Mark where the SBC puts its public address.

<details markdown="1"><summary>Answer key</summary>

1. At least 80 media ports (two per call). Example `UDP 16384-16463` on the SBC. The Microsoft side stays `3478-3481` and `49152-53247`.
2. `sbc-teams.demo.sbc.com` A record to the firewall public address. Certificate CN or SAN `sbc-teams.demo.sbc.com`.
3. Public address in Contact and Via of the SIP messages and in the SDP `c=` line.

</details>
## Self-check

<details markdown="1"><summary>Why must the full Microsoft ranges be allowed and not only the DNS answers?</summary>

The proxy and media processor addresses used for a call can come from the whole range, not only the addresses returned by DNS at that moment.

</details>
<details markdown="1"><summary>Which devices need a public certificate in module 10 and in module 11?</summary>

Module 10: Core only. Module 11: every Edge that connects to Teams directly.

</details>
Next: [Core SBC and PSX course](../ribbon-core/index.md) (Stage 4).
