# 03 Management and initial setup

**Stage 1**

## Objectives

- Bring a unit from factory default to a reachable, licensed, time-synced, logging unit
- Know what Initial Setup configures and what the Easy Configuration wizard adds

## Management paths

| Path | Use |
|---|---|
| WebUI (HTTPS) | Configuration, monitoring (channels, calls, alarms), logging, licenses, upgrades, restart |
| REST API | Repeatable configuration across many units |
| RAMP | Central management for many sites |

## Setup flow

```mermaid
flowchart LR
    A["Rack, power,<br/>cable Admin port"] --> B["Initial Setup<br/>(basic configuration)"]
    B --> C["Browser login<br/>to Admin IP"]
    C --> D["License"]
    D --> E["Easy Configuration wizard<br/>or manual build"]
    E --> F["Backup and test calls"]
```

## Initial Setup

Initial Setup sets the basic configuration of the system. It runs once. After it completes, the unit is managed from a browser.

| Section | Content |
|---|---|
| System information | Name, time zone, NTP servers |
| IP address | Network configuration (static or DHCP), Admin IP, default gateway |
| Local users | Administrator user name and password |
| Syslog | Optional syslog server |
| Easy Setup | Launch on first login, or do not launch |
| RAMP | Optional registration to RAMP |

Lab values:

| Field | Value |
|---|---|
| Hostname | `sbc-edge01` |
| Admin IP | `192.168.100.11/24` |
| Default gateway (management) | `192.168.100.1` |
| NTP | `infra.demo.sbc.com` (`192.168.100.5`) |
| Syslog | `192.168.100.5` |
| Time zone | Per site |

> [!NOTE]
> **Console**
> After setup the console shows the Admin IP address.
## First login

1. Browse to `https://192.168.100.11`.
2. Log in with the administrator account created in Initial Setup.
3. If the pre-login message checkbox is shown, acknowledge it.
4. Apply the license. Software editions need a valid license before the Easy Configuration wizard opens.

The main screen has tabs, a menu tree, the device name and the last login time.

## Easy Configuration wizard

| Item | Detail |
|---|---|
| Access | Launched after Initial Setup, or later from the `Tasks` tab |
| Steps | Choose provider and user endpoint, enter details, review a read-only summary, submit |
| Scenarios | SIP Trunk to Teams, ISDN PSTN to Teams, SIP Trunk to IP PBX, IP PBX to Teams, SIP Trunk to ISDN PBX, FXO to on-premises (SBC 1000) and others |
| Naming | The scenario description (up to 32 characters) prefixes every object it creates |
| Behavior | Adds new objects. Does not change existing configuration. Running it again creates a new set. |

Use the wizard to see the objects it creates. This course builds the objects manually in [Module 05](05-config-model.md) and [Module 07](07-pstn-trunk.md).

## Day-zero checklist

| Item | Check |
|---|---|
| Admin IP reachable only from management network | |
| Administrator password set, default accounts reviewed | |
| License installed | |
| NTP synchronized | |
| Syslog server receiving logs | |
| Log level set (WebUI log settings: debug to critical) | |
| Configuration backup saved | |
| Software at the approved release | |

## Lab

1. Run Initial Setup with the lab values.
2. Log in and install the license.
3. Open `Tasks` and view the Easy Configuration scenarios. Do not submit.
4. Confirm time sync and one syslog message at the syslog server.

## Self-check

<details markdown="1"><summary>Which interface is used for Initial Setup on an SBC 2000?</summary>

The Admin port.

</details>
<details markdown="1"><summary>You run the Easy Configuration wizard twice. What happens?</summary>

It adds a second set of objects. It does not update the first set.

</details>