# SBC concepts

## Definition

A Session Border Controller sits at the border between two SIP networks. It terminates each call and creates a new call on the other side. This is a back-to-back user agent (B2BUA).

```mermaid
flowchart LR
    A["Network A<br/>(for example PSTN carrier)"] <-->|"Leg 1: SIP + RTP"| SBC["SBC<br/>B2BUA"]
    SBC <-->|"Leg 2: SIP + RTP"| B["Network B<br/>(for example Core SBC, PBX)"]
```

Each leg has its own Call-ID, addresses, ports, codecs and security.

## Jobs

| Job | What it does |
|---|---|
| Security | Accept signaling only from known peers; TLS, SRTP, rate limits, DoS protection |
| Topology hiding | Replace Via, Contact, Record-Route and SDP addresses with the SBC's own |
| NAT traversal | Fix private addresses in SIP and SDP; anchor media |
| Interoperability | Normalize numbers, rewrite headers, adapt SIP behavior per peer |
| Media control | Codec filtering, transcoding, SRTP to RTP, DTMF and fax handling |
| Routing and policy | Choose the destination by number, source, time or load; limit calls |

## Placement

```mermaid
flowchart LR
    subgraph Inside["Inside (trusted)"]
        PH["Phones / PBX"]
    end
    subgraph DMZ["DMZ"]
        SBC["SBC"]
    end
    subgraph Outside["Outside (untrusted)"]
        CAR["Carrier / Cloud"]
    end
    PH --- SBC --- FW["Firewall"] --- CAR
```

| Design | Description |
|---|---|
| Two-leg (DMZ) | One interface inside, one outside. Every call crosses the SBC. |
| Single interface | One interface, separate VLANs or sub-interfaces. Same logic. |
| Behind NAT | SBC has a private address; firewall maps a public address to it. Public address must be configured in the SBC for SIP and media. |

## Signaling and media paths

| Mode | Behavior |
|---|---|
| Media anchored (proxy) | RTP flows endpoint - SBC - endpoint. Needed for NAT fix, transcoding, topology hiding. |
| Media direct (bypass) | SBC handles signaling only. RTP flows endpoint to endpoint. Saves DSP and bandwidth. Needs routable media path. |

## Typical object chain (vendor-neutral)

1. Network interface and IP address
2. Listening port and protocol (SIP signaling)
3. Peer definition (address or FQDN of the far end)
4. Trunk or leg that ties the above together
5. Media and codec profile
6. Number transformation
7. Routing from one leg to another
8. SIP manipulation for special cases

See [Vendor object names](../cheatsheets/vendor-object-names.md).

## High availability

| Item | Detail |
|---|---|
| Pair | Active and standby share one set of service addresses |
| HA link | Dedicated link for heartbeat and call state |
| Failover | Standby takes the addresses if heartbeat stops |
| Check | One active, one standby, state in sync |

## Self-check

<details markdown="1"><summary>Name three things an SBC changes in an outgoing INVITE.</summary>

Via and Contact (its own address), SDP `c=` and port (media anchored on the SBC), caller and called number format (transformation). Also codec list and headers by manipulation rules.

</details>
<details markdown="1"><summary>When must media stay anchored on the SBC?</summary>

NAT fix, transcoding, SRTP to RTP interworking, topology hiding, call recording or lawful intercept.

</details>