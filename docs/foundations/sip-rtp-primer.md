# SIP and RTP primer

## Signaling and media

| Plane | Protocol | Transport | Port |
|---|---|---|---|
| Signaling | SIP | UDP, TCP | 5060 |
| Signaling (encrypted) | SIP over TLS | TCP | 5061 |
| Media | RTP | UDP | negotiated in SDP (range on the SBC) |
| Media (encrypted) | SRTP | UDP | negotiated in SDP |

SIP sets up the session. RTP carries the audio. They take different paths and ports. This is why a plain firewall fails with voice.

## Core SIP methods

| Method | Use |
|---|---|
| INVITE | Start a session (call) |
| ACK | Confirm the final response to INVITE |
| BYE | End a session |
| CANCEL | Cancel a pending INVITE |
| OPTIONS | Query capability, keepalive to a peer |
| REGISTER | Bind a user or trunk to a contact address |
| REFER | Transfer |
| UPDATE / re-INVITE | Change session parameters (hold, codec, media path) |

## Response classes

| Class | Meaning | Examples |
|---|---|---|
| 1xx | Provisional | 100 Trying, 180 Ringing, 183 Session Progress |
| 2xx | Success | 200 OK |
| 3xx | Redirect | 302 Moved Temporarily |
| 4xx | Client error | 401, 403, 404, 408, 480, 486, 488 |
| 5xx | Server error | 500, 503 |
| 6xx | Global failure | 603 Decline |

See [SIP response codes](../cheatsheets/sip-response-codes.md).

## Basic call flow

```mermaid
sequenceDiagram
    participant A as Caller
    participant B as Callee
    A->>B: INVITE (SDP offer)
    B-->>A: 100 Trying
    B-->>A: 180 Ringing
    B-->>A: 200 OK (SDP answer)
    A->>B: ACK
    A<<->>B: RTP media
    A->>B: BYE
    B-->>A: 200 OK
```

## Key headers

| Header | Purpose |
|---|---|
| Via | Path of the request, response routing |
| From / To | Calling and called party |
| Call-ID | Identifies the dialog |
| CSeq | Request sequence and method |
| Contact | Where to send subsequent requests |
| Request-URI | Destination of the request |
| P-Asserted-Identity | Trusted caller identity |
| Diversion / History-Info | Forwarding information |

## SDP (offer and answer)

The INVITE body carries the media offer. The 200 OK carries the answer.

```
m=audio 16384 RTP/AVP 8 0 101
c=IN IP4 10.0.0.11
a=rtpmap:8 PCMA/8000
a=rtpmap:0 PCMU/8000
a=rtpmap:101 telephone-event/8000
a=ptime:20
```

| Line | Meaning |
|---|---|
| `m=` | Media type, RTP port, profile, payload types |
| `c=` | Address where media must be sent |
| `a=rtpmap` | Payload type to codec mapping |
| `a=ptime` | Packetization interval (ms) |
| `telephone-event` | DTMF in RTP (RFC 2833/4733) |
| `RTP/SAVP` + `a=crypto` | SRTP in use |

> [!WARNING]
> **NAT**
> The `c=` line carries an IP address inside the payload. If it is a private address, the far end sends media to an unreachable destination. This is the main reason an SBC rewrites SDP.
## Codecs

| Codec | Bitrate | Note |
|---|---|---|
| G.711 (PCMU/PCMA) | 64 kbps | Default for PSTN and Teams |
| G.729 | 8 kbps | Low bandwidth, needs licence or DSP |
| G.722 | 64 kbps | Wideband |
| Opus | variable | Wideband, cloud services |

## Self-check

<details markdown="1"><summary>Why does SIP need an SBC at the network border, but plain HTTP does not?</summary>

SIP carries IP addresses and ports in its payload (SDP, Contact, Via) and opens media on new ports per call. NAT and firewalls do not rewrite them correctly. The SBC terminates both call legs and writes its own addresses on each.

</details>
<details markdown="1"><summary>Which message tells you the callee has answered?</summary>

200 OK to the INVITE, followed by ACK from the caller.

</details>