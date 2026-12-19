# SIP response codes

| Code | Meaning | First check on the SBC |
|---|---|---|
| 100 | Trying | Normal |
| 180 | Ringing | Normal |
| 183 | Session progress (early media) | Normal |
| 200 | OK | Normal |
| 301 / 302 | Moved | Redirect target, Contact header |
| 400 | Bad request | Malformed header, manipulation rule error |
| 401 / 407 | Authentication required | Credentials, registration mode |
| 403 | Forbidden | Source IP not allowed, peer not trusted, policy |
| 404 | Not found | Called number format, routing table, transformation |
| 408 | Request timeout | Peer unreachable, firewall, NAT, wrong port |
| 480 | Temporarily unavailable | Called party offline, routing |
| 482 | Loop detected | Routing loop between devices |
| 484 | Address incomplete | Number length, missing digits |
| 486 | Busy here | Called party busy |
| 488 | Not acceptable here | Codec or SRTP mismatch, SDP |
| 500 | Server internal error | Peer fault, check peer logs |
| 503 | Service unavailable | Channel limit, peer overloaded or down |
| 504 | Server timeout | Upstream timeout |
| 603 | Decline | Called party rejected |

## Quick method

1. Find the first failing response in the trace.
2. Note which leg returned it (ingress or egress).
3. Map the code to the object in the table above.
4. Check signaling first, then media.
