# 16 Operations runbook

**Applies to:** all stages

> [!WARNING]
> **Status: draft, not validated on hardware.** Sections marked *Source-checked* follow the Ribbon SBC Edge documentation (links in each section). Sections marked *Unverified* are design guidance. Menu paths differ between releases. Try each procedure on a lab unit before production.

> [!NOTE]
> Public version: no named people, phone numbers, addresses or customer data. Contacts are role placeholders.

## 1 Scope

| Item | Value |
|---|---|
| Units | Ribbon SBC 1000 / 2000 |
| Designs | Stage 1 (PSTN), Stage 2 (via Core), Stage 3 (direct Teams) |
| Management | WebUI, REST API, RAMP |

## 2 Daily and weekly checks (Unverified: items are design guidance)

| Check | Where | Expected |
|---|---|---|
| Alarms | WebUI alarm view | None critical |
| SIP server tables | `Settings > SIP > SIP Server Tables` (status) | All peers Up |
| Signaling groups | WebUI monitoring | Up, channels within limit |
| Active calls and channels | WebUI monitoring | Below licensed capacity |
| Certificates | Settings, security | More than 30 days to expiry |
| Time | System settings | NTP synchronized |
| Remote syslog | Syslog server | Logs arriving |
| Backup | Backup store | Last backup within policy |

Weekly: confirm the backup file restores (see section 6), review warning-level logs.

## 3 Network changes (Unverified)

| Change | Steps | Rollback |
|---|---|---|
| Change an interface IP | Back up. Edit the logical interface in `Settings > Node Interfaces`. Update static routes, signaling group listen addresses, DNS records, peer allow-lists. | Restore backup |
| Add a static route | Add the route, test reachability to the peer | Delete the route |
| Change DNS or NTP | Edit system settings, confirm resolution and sync | Restore previous values |

An IP change on an interface used by a signaling group takes that group down. Do it in a maintenance window. Ask the carrier and Core team to update their peer addresses first.

## 4 Configuration objects (Unverified)

Always create dependencies first: see [Module 05](05-config-model.md) build order.

| Task | Steps |
|---|---|
| Add a peer | Server table, SIP profile, signaling group, call routing entry |
| Add a DID | Match range already in the routing table? No change. If not, add a routing entry and transformation rule, then assign the number in the Teams tenant (if Teams). |
| Change capacity | Edit channels on the signaling group (1 to 960). Stay below trunk and licence limits. |
| Add a codec | Media profile, add to the media list below existing entries, test one call |

## 5 SIP manipulation changes

*Source-checked:* [Working with Message Rule Tables](https://publicdoc.rbbn.com/x/2IkeD), [Message rule limits](https://publicdoc.rbbn.com/x/mIRjCQ), [rule types](https://publicdoc.rbbn.com/x/eCaOG).

| Item | Detail |
|---|---|
| Path | `Settings > SIP > Message Manipulation > Message Rule Table` |
| Limits | Up to 100 tables, 32 rules per table (all rule types) |
| Rule types | Header, Request, Status, Raw |
| Order | Rules can be re-sequenced. Order matters. |

Procedure:
1. Back up the configuration.
2. Create or edit a message rule table. Add one rule at a time.
3. Attach the table to the signaling group (verify the field per release).
4. Place a test call and read the resulting message in the call trace.
5. Roll back by detaching the table or restoring the backup.

## 6 Backup and restore

*Source-checked:* [Backing up](https://publicdoc.rbbn.com/x/XZmhG), [Restoring](https://publicdoc.rbbn.com/x/BYQeD), [Restore with passphrase](https://publicdoc.rbbn.com/x/XpmhG).

| Item | Detail |
|---|---|
| Backup path | `Tasks > System > Backup/Restore Config`, or `Settings > System > Node-Level Settings > Backup Config` |
| Content | Configuration file, including imported certificates |
| File | One `.tar` file |
| Passphrase | Optional, up to 128 alphanumeric characters. Restore needs the same passphrase. |
| Naming | Rename the file with the software version and date |
| Storage | Copy to a location off the unit |

Backup steps:
1. Choose Backup Configuration.
2. Enter the passphrase (optional), confirm it.
3. Save the `.tar` file. Rename it. Copy it off the unit.

Restore steps:
1. Open Node-Level Settings, choose Restore Config.
2. Select the file and enter the same passphrase.
3. Choose whether to replace user passwords (read the field help first).
4. Confirm. Check the system after it applies.

Schedule: back up before every change and on a regular cycle. Test one restore on a lab unit.

## 7 Software upgrade

*Source-checked:* [SBC 1000/2000 firmware upgrade](https://publicdoc.rbbn.com/x/OYIeD), [Upgrade prerequisites](https://publicdoc.rbbn.com/x/DEYpFg), [Version check](https://publicdoc.rbbn.com/x/nJmhG).

| Step | Action |
|---|---|
| 1 | Read the Ribbon SBC 1000/2000 upgrade guide and release notes for the target release |
| 2 | Confirm current software maintenance (needed to download and upgrade) |
| 3 | Check the running version: `System > Overview` |
| 4 | Back up the configuration. Rename it with the current version. |
| 5 | Set all logging to Error level before the upgrade, unless Ribbon support advises otherwise |
| 6 | If the unit has an ASM, upgrade the SBC Communication Service first (see the upgrade guide) |
| 7 | Run the upgrade in a maintenance window: `Tasks > System > Firmware Upgrade` |
| 8 | Confirm version, peers Up, test calls |
| 9 | Restore the log level |

Rollback: the system keeps an application partition pair (see `Settings > System > Software Management`). Use the vendor procedure to boot the previous partition, or restore the backup.

## 8 Licensing (Unverified)

| Item | Detail |
|---|---|
| What to check | Installed licences and capacity before adding calls or features |
| Needed for | Transcoding, Teams features, session capacity (per your order) |
| When | Before a change that adds calls, transcoding or a new feature |

## 9 Logging and alarms

*Source-checked:* [Log levels](https://publicdoc.rbbn.com/x/NYceD), [Local log setting](https://publicdoc.rbbn.com/x/FZGtDQ), [Subsystems for telephony](https://publicdoc.rbbn.com/x/vCeOG), [Logging overview](https://publicdoc.rbbn.com/x/64AeD).

| Item | Detail |
|---|---|
| Global level | `Settings > Logging Configuration > Local Log > Global Log Level`, then Apply |
| Normal level | Error or Warning |
| Troubleshooting level | Informational: sufficient for configuration, setup and interoperability issues |
| Debug and Trace | Only on request from Ribbon support. Not set globally. |
| Local vs remote | Local logging is for quick checks. Use remote syslog for long retention. |
| Telephony subsystems | Common Call Control, Media Stream Controller, SIP Stack, Call Routing, Core Switching/Routing, ISDN Protocol |

Alarm triage (Unverified, by symptom):

| Alarm or symptom | First action |
|---|---|
| Server table down | Ping the peer, check route and firewall, check peer side |
| TLS failure | Certificate dates, names, trust chain, time |
| Channel limit reached | Compare calls against channels and carrier limit |
| Certificate expiring | Start renewal (section 10) |
| Time not synchronized | Check NTP reachability |

## 10 Certificates (Unverified)

1. Create the request with the exact FQDN as CN and SAN.
2. Submit to the CA. Install the issued certificate and the chain.
3. Update the TLS profile. Test one call per leg.
4. Keep the old certificate until the new one is proven.

## 11 Change management

| Change type | Lead time | Approval | Window | Rollback |
|---|---|---|---|---|
| Routing or number rule | 2 days | Network lead | Off-peak | Restore backup |
| SIP manipulation | 2 days | Network lead | Off-peak | Detach rule table |
| Software upgrade | 5 days | Change board | Scheduled | Previous partition or backup |
| Certificate renewal | 7 days | Security | Business hours | Previous certificate |
| New DID block | 3 days | Telecom | Business hours | Remove assignment |

Lead times are examples. Use your organisation's policy.

Pre-change checklist: backup taken and stored off the unit, active calls low, window announced, rollback tested, monitoring on.

## 12 Resilience and DR (Unverified)

| Item | Detail |
|---|---|
| Ethernet redundancy | Standby port pairs: 1 pair on SBC 1000, up to 2 on SBC 2000 |
| Local fallback | Edge keeps local PSTN-to-PBX calls when Core is down (design in [Module 09](09-edge-to-core.md)) |
| Spare unit | Pre-staged unit with the latest backup |
| DR steps | Restore the latest backup on the spare, update DNS and carrier peer addresses, verify with test calls, record the incident |

## 13 Roles (placeholders)

| Level | Role |
|---|---|
| L1 | Service desk |
| L2 | Network engineer on call |
| L3 | Voice architect |
| Vendor | Ribbon support, per contract |
| Carrier | Carrier NOC, per SLA |
| Microsoft | Teams support, per contract |

## Validation checklist for this page

| Section | Confirm on a unit |
|---|---|
| 6 Backup and restore | Backup produces a `.tar`. Restore with the passphrase succeeds. |
| 7 Upgrade | Menu path and ASM note match your release guide |
| 5 SIP manipulation | Where the rule table attaches to a signaling group |
| 9 Logging | Menu path and available levels |
| 2 Daily checks | Where each status is shown |
