# Vendor object names

Same building blocks, different names. Names are from recent software and can change between releases.

| Building block | AudioCodes | Ribbon SBC Edge | Ribbon SBC Core |
|---|---|---|---|
| Network interface | IP Interface | Node interface | IP interface group |
| SIP listening port | SIP Interface | Signaling group (listen port) | SIP signaling port |
| Far-end address | Proxy Set | SIP Server Table | IP peer |
| Trunk to the far end | IP Group | Signaling group | SIP trunk group |
| Codec and media settings | Coders Group, IP Profile | Media List, SIP Profile | Codec and packet profiles |
| Call routing | IP-to-IP Routing | Call Routing Table | Routing label, routes |
| Number changes | Manipulation tables | Transformation Table | Digit manipulation rules |
| Routing server | none | none | PSX |

## Ribbon Core structure

```mermaid
flowchart TD
    AC["Address context"] --> Z["Zone"]
    Z --> SP["SIP signaling port"]
    Z --> IP["IP peer"]
    Z --> TG["SIP trunk group"]
    TG --> RL["Routing label / routes"]
```

## Typical port naming

| Platform | Management | Call ports | HA |
|---|---|---|---|
| Ribbon SBC Edge 1000/2000 | Admin port | Ethernet ports | n/a (verify per release) |
| Ribbon SBC Core | mgmt0 / mgmt1 | pkt0, pkt1, pkt2, pkt3 | ha0 |
| AudioCodes Mediant | OAMP interface | GE ports (paired groups) | HA port |

Port-to-function mapping is a design choice. Use the site design document.
