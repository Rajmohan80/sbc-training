# 19 Example configuration (text listing)

**Applies to:** Stage 2 (Scenario A) and Stage 3 (Scenario B)

## Objectives

- Read a complete Edge configuration as a plain list, without screenshots
- Build Scenario A: Edge to Core, Teams via Core (Edge configuration only)
- Build Scenario B: Edge direct to Teams
- Use G.711 A-law as the preferred codec, with other codecs in the same list

> [!NOTE]
> **Format.** Ribbon documents the SBC 1000/2000 through the WebUI and REST API. No CLI is published for these models, so this page is a configuration listing in YAML form. Each block is one object. Each key is a WebUI field. Enter the same values in the same order in the WebUI, or send them through the REST API. Field names and menu paths vary by release: verify per release.

> [!WARNING]
> Lab values only: `demo.sbc.com`, `192.168.x.x`, `10.0.x.x`, `+1 212 555 01xx`. Replace every value for a real site.

## Common base (both scenarios)

Same as Stage 1. Build in this order.

### Step 1: Interfaces and routes

```yaml
# Settings > Node Interfaces
interfaces:
  - name: ADMIN        # SBC 2000 Admin port
    ip: 192.168.100.11/24
    gateway: 192.168.100.1
  - name: LAN          # Ethernet 1
    ip: 192.168.1.11/24
  - name: WAN          # Ethernet 2
    ip: 10.0.0.11/24
static_routes:
  - { destination: 0.0.0.0/0,        next_hop: 10.0.0.1 }     # default, carrier side
  - { destination: 192.168.2.0/24,   next_hop: 192.168.1.1 }  # Core network (Scenario A)
dns: [192.168.100.5]
ntp: [192.168.100.5]
syslog: 192.168.100.5
```

### Step 2: Codecs

G.711 A-law is first. The media list order is the preference order.

```yaml
# Media > Media Profiles
media_profiles:
  - { name: PCMA,  codec: G.711 A-law, packet_time: 20 }
  - { name: PCMU,  codec: G.711 u-law, packet_time: 20 }
  - { name: G722,  codec: G.722,       packet_time: 20 }
  - { name: G729,  codec: G.729,       packet_time: 20 }

# Media > Media Lists
media_lists:
  - name: ML_CARRIER_PBX
    profiles: [PCMA, PCMU, G729]          # A-law preferred
    dtmf: RFC2833, payload 101
    fax: T.38 or pass-through per carrier
  - name: ML_SRTP                          # for Core and Teams legs
    profiles: [PCMA, PCMU, G722]
    dtmf: RFC2833, payload 101
    srtp_profile: SDES_SRTP
```

Rules: keep G.711 on every leg. Add G.729 only where WAN bandwidth requires it. Different codec sets on two legs of one call cause transcoding (licence and DSP needed).

### Step 3: SIP profiles

```yaml
# Settings > SIP > SIP Profiles
sip_profiles:
  - { name: CARRIER_PROFILE, base: default }
  - { name: PBX_PROFILE,     base: default }
```

### Step 4: Carrier and PBX server tables

```yaml
# Settings > SIP > SIP Server Tables
sip_server_tables:
  - name: CARRIER_SRV
    entries:
      - { type: IP, address: 10.0.0.50, port: 5060, transport: UDP }
    monitor: SIP Options
  - name: PBX_SRV
    entries:
      - { type: IP, address: 192.168.1.50, port: 5060, transport: UDP }
    monitor: SIP Options
```

### Step 5: Number plan (transformation tables)

```yaml
# Settings > Call Routing > Transformation Tables
transformation_tables:
  - name: TT_CARRIER_TO_PBX
    entries:
      - field: called
        match: "+12125550 followed by 3 digits"
        action: 'remove "+12125550", then add "1"'      # +12125550123 -> 1123
      - { field: calling, match: any, action: none }
  - name: TT_PBX_TO_E164
    entries:
      - field: called
        match: '"9" followed by 10 digits'
        action: 'remove "9", add "+1"'                   # 912125550199 -> +12125550199
      - field: calling
        match: '"1" followed by 3 digits'
        action: 'remove "1", add "+12125550"'            # 1123 -> +12125550123
```

### Step 6: Carrier and PBX signaling groups

```yaml
# Settings > Signaling Groups
signaling_groups:
  - name: SG_CARRIER
    type: SIP
    listen_interface: WAN
    listen_address: 10.0.0.11
    listen_port: 5060
    transport: UDP
    sip_profile: CARRIER_PROFILE
    sip_server_table: CARRIER_SRV
    media_list: ML_CARRIER_PBX
    channels: 30
    call_routing_table: CRT_FROM_CARRIER
  - name: SG_PBX
    type: SIP
    listen_interface: LAN
    listen_address: 192.168.1.11
    listen_port: 5060
    transport: UDP
    sip_profile: PBX_PROFILE
    sip_server_table: PBX_SRV
    media_list: ML_CARRIER_PBX
    channels: 30
    call_routing_table: CRT_FROM_PBX
```

## Scenario A: Edge to Core, Teams via Core

The Edge has no Teams objects. Teams-bound calls go to Core. Core and PSX route them to Teams.

```mermaid
flowchart LR
    CAR["Carrier<br/>10.0.0.50"] <-->|"SG_CARRIER"| EDGE["Edge"]
    PBX["PBX<br/>192.168.1.50"] <-->|"SG_PBX"| EDGE
    EDGE <-->|"SG_CORE<br/>TLS 5061 + SRTP"| CORE["Core 192.168.2.21"]
    CORE <--> TEAMS["Teams"]
```

### Step A1: Certificates, TLS and SRTP

```yaml
# Settings > Security > TLS / Certificates
certificate:
  subject_cn: sbc-edge01.demo.sbc.com
  san_dns: [sbc-edge01.demo.sbc.com]
  chain: install the CA that signs the Core certificate, and the Edge certificate chain
tls_profiles:
  - { name: TLS_CORE, certificate: sbc-edge01 cert, trusted_ca: CORE_CA, min_version: TLS 1.2, mutual_auth: yes }

# Settings > Security > SDES-SRTP Profiles
sdes_srtp_profiles:
  - { name: SDES_SRTP, cipher: AES_CM_128_HMAC_SHA1_80 }
```

### Step A2: Core server table and signaling group

```yaml
sip_profiles:
  - { name: CORE_PROFILE, base: default }

sip_server_tables:
  - name: CORE_SRV
    entries:
      - { type: FQDN, address: core01.demo.sbc.com, port: 5061, transport: TLS, tls_profile: TLS_CORE }
    monitor: SIP Options

signaling_groups:
  - name: SG_CORE
    type: SIP
    listen_interface: LAN
    listen_address: 192.168.1.11
    listen_port: 5061
    transport: TLS
    tls_profile: TLS_CORE
    sip_profile: CORE_PROFILE
    sip_server_table: CORE_SRV
    media_list: ML_SRTP
    channels: 60
    call_routing_table: CRT_FROM_CORE
```

### Step A3: Call routing tables

```yaml
# Settings > Call Routing > Call Routing Tables
call_routing_tables:
  - name: CRT_FROM_CARRIER
    entries:
      - { order: 1, match_called: "+12125550100 to +12125550149", transformation: TT_CARRIER_TO_PBX, destination: SG_PBX }
      - { order: 2, match_called: "+12125550150 to +12125550199", transformation: none,              destination: SG_CORE }   # Teams DIDs, E.164 kept
      - { order: 3, match_called: any, action: Deny }
  - name: CRT_FROM_CORE
    entries:
      - { order: 1, match_called: "+12125550100 to +12125550149", transformation: TT_CARRIER_TO_PBX, destination: SG_PBX }
      - { order: 2, match_called: any E.164, transformation: none, destination: SG_CARRIER }
      - { order: 3, match_called: any, action: Deny }
  - name: CRT_FROM_PBX
    entries:
      - { order: 1, match_called: "9 + 10 digits", transformation: TT_PBX_TO_E164, destination: SG_CARRIER }
      - { order: 2, match_called: emergency number, transformation: none,           destination: SG_CARRIER }
      - { order: 3, match_called: any, action: Deny }
```

### Step A4: Check

| Check | Expected |
|---|---|
| `CARRIER_SRV`, `PBX_SRV`, `CORE_SRV` status | Up |
| Call to `+12125550123` | PBX extension `1123` rings |
| Call to `+12125550160` | Reaches Core as `+12125550160` |
| Core stopped | PBX calls still work, `SG_CORE` down |

## Scenario B: Edge direct to Teams

The Edge now holds the public IP, FQDN, certificate and Teams objects. Requirements are in [Module 11](11-teams-direct.md).

```mermaid
flowchart LR
    CAR["Carrier"] <-->|"SG_CARRIER"| EDGE["Edge<br/>DMZ 192.168.50.12"]
    PBX["PBX"] <-->|"SG_PBX"| EDGE
    EDGE <-->|"SG_TEAMS<br/>TLS 5061 + SRTP"| FW["Firewall<br/>public 10.0.2.100"] <--> TEAMS["Teams proxies"]
```

### Step B1: DMZ interface and Teams certificate

```yaml
interfaces:
  - name: DMZ            # additional Ethernet port
    ip: 192.168.50.12/24
    gateway: 192.168.50.1   # the internet firewall
    nat_public_ip: 10.0.2.100   # static 1:1 on the firewall; lab stand-in for a real public IP
dns: [resolver reachable from the DMZ that resolves *.pstnhub.microsoft.com]

certificate:
  subject_cn: sbc-teams.demo.sbc.com
  san_dns: [sbc-teams.demo.sbc.com]
  issuer: public CA in the Microsoft Trusted Root Program
  eku: Server Authentication
  key: RSA 2048 or larger
tls_profiles:
  - { name: TLS_TEAMS, certificate: sbc-teams cert, trusted_ca: roots required by Microsoft, min_version: TLS 1.2, mutual_auth: yes }
```

Public DNS: `sbc-teams.demo.sbc.com` A `10.0.2.100`. Domain `demo.sbc.com` registered in the Microsoft 365 tenant.

### Step B2: Teams server table and signaling group

```yaml
sdes_srtp_profiles:
  - { name: SDES_SRTP, cipher: AES_CM_128_HMAC_SHA1_80 }   # Teams SBC leg uses SDES, not DTLS-SRTP

sip_profiles:
  - { name: TEAMS_PROFILE, base: default, note: "Teams-specific settings per Ribbon Teams guide for your release" }

sip_server_tables:
  - name: TEAMS_PROXIES
    entries:
      - { type: FQDN, address: sip.pstnhub.microsoft.com,  port: 5061, transport: TLS, tls_profile: TLS_TEAMS }
      - { type: FQDN, address: sip2.pstnhub.microsoft.com, port: 5061, transport: TLS, tls_profile: TLS_TEAMS }
      - { type: FQDN, address: sip3.pstnhub.microsoft.com, port: 5061, transport: TLS, tls_profile: TLS_TEAMS }
    monitor: SIP Options

signaling_groups:
  - name: SG_TEAMS
    type: SIP
    listen_interface: DMZ
    listen_address: 192.168.50.12
    listen_port: 5061
    transport: TLS
    tls_profile: TLS_TEAMS
    nat_public_address: 10.0.2.100    # used in Contact, Via and SDP
    sip_profile: TEAMS_PROFILE
    sip_server_table: TEAMS_PROXIES
    media_list: ML_SRTP               # PCMA first, then PCMU, G.722
    channels: 20
    call_routing_table: CRT_FROM_TEAMS
```

### Step B3: Call routing tables

```yaml
call_routing_tables:
  - name: CRT_FROM_CARRIER
    entries:
      - { order: 1, match_called: "+12125550100 to +12125550149", transformation: TT_CARRIER_TO_PBX, destination: SG_PBX }
      - { order: 2, match_called: "+12125550150 to +12125550199", transformation: none,              destination: SG_TEAMS }
      - { order: 3, match_called: any, action: Deny }
  - name: CRT_FROM_TEAMS
    entries:
      - { order: 1, match_called: "+12125550100 to +12125550149", transformation: TT_CARRIER_TO_PBX, destination: SG_PBX }
      - { order: 2, match_called: any E.164, transformation: none, destination: SG_CARRIER }
      - { order: 3, match_called: any, action: Deny }
  - name: CRT_FROM_PBX
    entries:
      - { order: 1, match_called: "extension 1150 to 1199 (Teams users)", transformation: TT_PBX_TO_E164, destination: SG_TEAMS }
      - { order: 2, match_called: "9 + 10 digits", transformation: TT_PBX_TO_E164, destination: SG_CARRIER }
      - { order: 3, match_called: emergency number, transformation: none, destination: SG_CARRIER }
      - { order: 4, match_called: any, action: Deny }
```

In `TT_PBX_TO_E164` add one entry: called `11` + 2 digits, remove `1`, add `+12125550`, for the Teams extension range.

### Step B4: Firewall (summary)

| Direction | Protocol | Ports | Peer |
|---|---|---|---|
| Edge to Microsoft | TCP | 5061 | `52.112.0.0/14`, `52.120.0.0/14` |
| Microsoft to Edge | TCP | Edge 5061, source 1024-65535 | same ranges |
| Both | UDP | 3478-3481, 49152-53247 (Microsoft side) | same ranges |

SIP ALG off. Full table in [Module 11](11-teams-direct.md).

### Step B5: Tenant

Run the PowerShell in [Module 11](11-teams-direct.md) with `-Fqdn sbc-teams.demo.sbc.com`.

### Step B6: Check

| Check | Expected |
|---|---|
| `TEAMS_PROXIES` status | Up (3 proxies answer OPTIONS) |
| Microsoft OPTIONS in the SIP log | Received and answered |
| PSTN to Teams DID `+12125550160` | Teams user rings, two-way audio |
| Teams user to `+12125550199` | Carrier receives E.164 |
| PSTN to PBX `+12125550123` | PBX `1123` rings, unchanged |

## Codec reference for the lists above

| Order | Codec | Why |
|---|---|---|
| 1 | G.711 A-law | Preferred in this course |
| 2 | G.711 u-law | Interop fallback |
| 3 | G.722 (SRTP list) or G.729 (carrier/PBX list) | Wideband, or low bandwidth |

Teams accepts G.711 and G.722 on the SBC leg (Microsoft lists SILK, G.711, G.722 and G.729 between the SBC and media processor). Confirm your release's codec support before you add G.729.

## Self-check

<details markdown="1"><summary>Which objects exist in Scenario B but not in Scenario A?</summary>

`TLS_TEAMS`, `TEAMS_PROXIES`, `SG_TEAMS`, `CRT_FROM_TEAMS`, the DMZ interface with NAT, and the public Teams certificate. In Scenario A these are on Core.

</details>

<details markdown="1"><summary>Why is G.711 A-law first in every media list?</summary>

It is accepted by the carrier, the PBX, Core and Teams. One common codec means no transcoding.

</details>
