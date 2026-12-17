# LACP EtherChannel with Link Failover (Packet Tracer)

## Objective

Combine two physical links between two switches into one logical link using LACP, then test how STP behaves before and after EtherChannel and verify connectivity when one member link fails.

## Topology

![Topology](images/topology.png)

- 2 x Switches: SW1, SW2
- 2 x PCs: PC1, PC2
- 2 x FastEthernet links between the switches
- Both PCs are in VLAN 10.

## Port Assignment

| Device | Port | Connected To | Mode | VLAN |
|--------|------|--------------|------|------|
| SW1 | Fa0/1 | PC1 | Access | 10 |
| SW2 | Fa0/1 | PC2 | Access | 10 |
| SW1 | Fa0/10 | SW2 Fa0/10 | Trunk / Po5 | - |
| SW1 | Fa0/11 | SW2 Fa0/11 | Trunk / Po5 | - |

## What I Configured

1. Created VLAN 10 and assigned Fa0/1 on both switches as an access port.
2. Configured Fa0/10 and Fa0/11 as trunk ports on both switches.
3. Configured EtherChannel using LACP (channel group 5):
   - SW1: `channel-group 5 mode active`
   - SW2: `channel-group 5 mode passive`
4. Configured Port-channel5 as a trunk on both switches.

## Why

- **EtherChannel:** combines multiple physical links into one logical interface.
- **LACP:** negotiates the bundle between the switches.
- **Active / Passive:** the active side initiates LACP negotiation and the passive side responds.
- **Redundancy:** if one member link fails, the remaining link can keep the Port-channel working.

## Results

### Before (without EtherChannel)

SW1 was elected as the root bridge for VLAN 10.

On SW2, STP blocked Fa0/11 to prevent a loop.

| Port | Role | State |
|------|------|-------|
| Fa0/10 | Root | FWD |
| Fa0/11 | Alternate | BLK |

The root path cost was 19.

![STP before EtherChannel](images/stp-before.png)

### After (with EtherChannel)

Both links were bundled into Port-channel5 using LACP.

| Interface | Status |
|-----------|--------|
| Po5 | SU |
| Fa0/10 | P |
| Fa0/11 | P |

- `S`: Layer 2.
- `U`: In use.
- `P`: Bundled in the Port-channel.

STP now sees Po5 as one logical interface instead of two separate links. On SW2, Po5 is the root port in the forwarding state, and the root path cost changed from 19 to 12.

![STP and EtherChannel after configuration](images/stp-after.png)

## Tests

### 1. Link Failover

- Started a continuous ping from PC1 to PC2 (`192.168.10.11`).
- Shut down SW1 Fa0/10 using `shutdown`.
- Result: 13 packets sent, 13 received, 0 lost (0% packet loss in this test).
- Po5 stayed up (SU), Fa0/10 was down (D), and Fa0/11 remained bundled (P) on both switches.

![Failover ping](images/failover-ping.png)

![EtherChannel during failover](images/failover-etherchannel.png)

### 2. Link Recovery

- Enabled SW1 Fa0/10 again using `no shutdown`.
- Fa0/10 rejoined the EtherChannel.
- Both member links returned to the P state, and Po5 remained in use.

![EtherChannel recovery](images/recovery-etherchannel.png)

| Test | Fa0/10 | Fa0/11 | Port-channel5 |
|------|--------|--------|---------------|
| Normal | P | P | SU |
| Link failure | D | P | SU |
| Link recovery | P | P | SU |

The results come from Packet Tracer. This test verifies link redundancy, not measured throughput on real hardware.

## Verification Commands

- `show spanning-tree vlan 10`
- `show etherchannel summary`
- `show running-config`

## Device Configs

- [SW1](configs/SW1.txt)
- [SW2](configs/SW2.txt)

## What I Learned

- Without EtherChannel, STP blocks one of the redundant links to prevent loops.
- LACP can form an EtherChannel using active and passive modes.
- STP treats an EtherChannel as one logical link.
- If one physical link fails, the Port-channel can continue working using the remaining link.
- A recovered link can rejoin the bundle automatically.

## Tools

- Cisco Packet Tracer