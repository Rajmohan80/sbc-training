# 06 Codec, media and policy

**Stage 1**

## Objectives

- Build media profiles and media lists per leg
- Write the number plan as transformation rules
- Apply routing and capacity policy

## Codecs

| Codec | Bitrate | Use |
|---|---|---|
| G.711 A-law / µ-law | 64 kbps | Default on carrier, PBX and Teams legs |
| G.729 | 8 kbps | WAN constrained legs (needs transcoding if the other leg differs) |
| G.722 | 64 kbps | Wideband where supported |

Check the codec support list for your release before you promise a codec.

| Object | Setting |
|---|---|
| Media profile | One per codec: `PCMA`, `PCMU`, `G729` |
| Media list `G711_LIST` | PCMA, PCMU |
| DTMF | RFC 2833 telephone-event (payload 101) on every leg |
| Fax | T.38 or pass-through per carrier |
| SRTP | SDES-SRTP profile where the peer needs encryption (Core, Teams) |

Transcoding happens when two legs have no common codec. It uses DSP resources and needs a license. Prefer a common codec and avoid transcoding.

## Media list rules

| Rule | Reason |
|---|---|
| Same codec set on both legs of a normal call | No transcoding |
| One media list per peer type | Easy to audit |
| Order = preference | First common codec wins |

## Number plan (lab)

| Item | Value |
|---|---|
| DID range | `+1 212 555 0100` to `0199` |
| PBX DIDs (stage 1, 2) | `0100` to `0199` |
| Teams DIDs (stage 2, 3) | `0150` to `0199` |
| PBX extensions | `1100` to `1199` (`1` + last 3 DID digits) |
| Format on SBC legs | E.164 |

Example: `+12125550123` is extension `1123`.

## Transformation tables

| Table | Field | Match | Change | Result |
|---|---|---|---|---|
| `TT_CARRIER_TO_PBX` | Called | `+12125550` + 3 digits | Remove `+12125550`, add `1` | `1123` |
| `TT_CARRIER_TO_PBX` | Calling | Any E.164 | None | Pass through |
| `TT_PBX_TO_CARRIER` | Called | `9` + 10 digits | Remove `9`, add `+1` | `+12125550199` |
| `TT_PBX_TO_CARRIER` | Calling | `1` + 3 digits | Remove `1`, add `+12125550` | `+12125550123` |

These are rules in words. The WebUI uses match type and value fields per entry. Test each rule with a trace.

Check the arithmetic: `+12125550123` minus `+12125550` leaves `123`, plus the leading `1` gives `1123`.

## Routing policy

| Policy | Setting |
|---|---|
| Call routing table | One table per ingress signaling group |
| Entry order | Most specific pattern first, default last |
| Emergency numbers | Own entry, no transformation, own priority |
| Default | A final Deny entry so unknown calls are rejected |
| Capacity | Channel count per signaling group (1 to 960). Match to trunk capacity. |
| Alternate destination | List a second destination signaling group for failover |

Call admission: set the signaling group channel count below the carrier limit. Excess calls are rejected at the Edge, not at the carrier.

## Lab

1. Create media profiles PCMA, PCMU and list `G711_LIST`.
2. Write the transformation table entries above for the lab DIDs.
3. Test with two numbers: `+12125550100` and `+12125550199`. Expected extensions: `1100`, `1199`.

<details markdown="1"><summary>Answer key</summary>

Called number to the PBX: `1100` and `1199`. Outbound `9 212 555 0199` becomes `+12125550199`.

</details>
## Self-check

<details markdown="1"><summary>Why avoid transcoding where possible?</summary>

It consumes DSP resources, needs a license, adds delay and can cause quality loss.

</details>
<details markdown="1"><summary>Why end each call routing table with a Deny entry?</summary>

Calls that match no entry are rejected on purpose, which blocks toll fraud attempts and routing mistakes.

</details>