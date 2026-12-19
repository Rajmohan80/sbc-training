# 02 Hardware and ports

**Stage 1**

## Objectives

- Identify the front and rear panel elements of the SBC 1000 and SBC 2000
- Map each port to a function in the lab
- Avoid the Ethernet bridge loop

## Platform comparison

| Item | SBC 1000 | SBC 2000 |
|---|---|---|
| Max concurrent calls | 192 | 600 |
| IP Ethernet ports | 3 (third port only on v2 hardware), plus Ethernet port 4 when an ASM is installed | 4 |
| Dedicated management port | No | Yes (Admin port) |
| Default Ethernet behavior | Ports bridged in factory default | Each of the 4 ports in its own VLAN, isolated |
| T1/E1 | Up to 4 | Up to 16 (two 8-port spans) |
| FXS | Up to 24 | Up to 48 |
| BRI | Up to 12 | No |
| FXO | SKU dependent | Local gateway required |
| Ethernet redundancy pairs | 1 | 2 |

Source: Ribbon datasheet and SBC Edge documentation. Port counts depend on installed cards. Check the SKU.

## Front panel (SBC 2000)

| # | Element | Function |
|---|---|---|
| 1 | Reset | System reset button |
| 2 | USB ports | Main board USB |
| 3 | Power | Power status LED |
| 4 | Alarm | Alarm LED |
| 5 | Peer Node | Peer node status LED (also locator LED) |
| 6 | Ready | Ready LED |
| 7 | Admin Port | System administration Ethernet port |
| 8 | Ports 1-4 | Application Ethernet ports |
| 9 | USB ports | For the Application Solution Module (ASM), when installed |
| 10-11 | Expansion bays | Future and networking expansion |
| 12 | Ethernet status | Ethernet status LEDs |

The Admin port is used for Initial Setup and for all browser-based management.

## Rear panel (SBC 1000)

| # | Element | Function |
|---|---|---|
| 1 | Grounding screw | ESD protection and chassis ground |
| 2 | AC input | Power supply connector |
| 3 | Analog telephony ports | FXS, FXO or BRI in various combinations |
| 4 | DS1 ports | T1/E1 |

Not every port exists on every unit. T1/E1 cards are factory installed.

## Port roles in the lab

```mermaid
flowchart LR
    MGMT["Mgmt switch<br/>192.168.100.0/24"] --- ADM["Admin port<br/>192.168.100.11"]
    subgraph EDGE["SBC 2000"]
        ADM
        E1["Ethernet 1<br/>192.168.1.11"]
        E2["Ethernet 2<br/>10.0.0.11"]
    end
    E1 --- LAN["Branch LAN<br/>PBX, phones"]
    E2 --- WAN["Carrier-facing network"]
```

| Port | Network | Address |
|---|---|---|
| Admin | Management | `192.168.100.11` |
| Ethernet 1 | Branch LAN (internal) | `192.168.1.11` |
| Ethernet 2 | Carrier-facing (external) | `10.0.0.11` |

On an SBC 1000 there is no Admin port. Management shares an Ethernet port, so use a management VLAN.

> [!WARNING]
> **Bridge loop**
> In the factory-default SBC 1000/2000 configuration, two or more LAN Ethernet ports on the same bridge must not connect to the same Ethernet switch or network. Doing so creates a broadcast loop. Connect them to separate networks, or to a switch that runs spanning tree.
> [!NOTE]
> **Admin port**
> Keep the Admin port on the management network only. Do not bridge it with call ports.
## Ethernet redundancy

A standby Ethernet port can back up an active port. Traffic then moves to an alternate switch in the same subnet. Configure under `Settings > Node Interfaces > Ports`.

## Status LEDs to check on arrival

| LED | Expected |
|---|---|
| Power | On |
| Ready | On after boot |
| Alarm | Off |
| Ethernet status | Link per cabled port |

## Lab

1. Label every element on a photo of your unit (or the diagram above).
2. Cable the lab: Admin to management switch, Ethernet 1 to branch LAN, Ethernet 2 to carrier-facing network.
3. Size a branch with 120 users and a peak of 25 concurrent PSTN calls. Which platform, and why?

<details markdown="1"><summary>Answer key</summary>

3. SBC 1000. Peak 25 calls is far below 192. Add T1/E1 or analog cards only if the site needs legacy interfaces.

</details>
## Self-check

<details markdown="1"><summary>Why must two bridged LAN ports not go to the same switch?</summary>

The bridge forwards broadcasts between the ports and the switch forwards them back, creating a loop.

</details>
<details markdown="1"><summary>Which port is used for Initial Setup on an SBC 2000?</summary>

The Admin port.

</details>