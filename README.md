# DHCP for Multiple VLANs (Router as DHCP Server)

Cisco Packet Tracer lab: a router acts as the DHCP server for three VLANs, giving each PC an address, gateway, and DNS server from a per-VLAN pool. Builds on my [inter-VLAN routing lab](https://github.com/AaronSantos03/vlan-intervlan-routing).

## Objective
Replace static IP addressing with DHCP so PCs in Sales, IT, and Guest VLANs get their settings automatically.

## Topology
![Topology](screenshots/01-topology.png)

Same layout as the VLAN lab: ISR4331 router (R1), 2960 switch (SW1), and three PCs, with a trunk carrying VLANs 10, 20, and 30 to the router.

## How DHCP works (DORA)
1. **Discover:** the PC broadcasts a request for a DHCP server.
2. **Offer:** the server offers an address from the matching pool.
3. **Request:** the PC accepts the offer.
4. **Acknowledge:** the server confirms the lease.

Broadcasts stay inside a VLAN. R1 has a subinterface in each VLAN, so it hears each PC's Discover on the right subinterface and answers from the right pool.

## Configuration
| VLAN | Pool | Network | Excluded | Gateway |
|---|---|---|---|---|
| 10 | SALES | 192.168.10.0/24 | .1-.10 | 192.168.10.1 |
| 20 | IT | 192.168.20.0/24 | .1-.10 | 192.168.20.1 |
| 30 | GUEST | 192.168.30.0/24 | .1-.10 | 192.168.30.1 |

- `ip dhcp excluded-address` reserves addresses (gateway and static devices) so they are never leased out.
- Each pool sets `network`, `default-router`, and `dns-server`.
- Full configs: [R1](configs/R1.txt), [SW1](configs/SW1.txt)

![Final DHCP config](screenshots/08-config-section-dhcp.png)

## Verification
**Pools:**

![show ip dhcp pool](screenshots/02-show-ip-dhcp-pool.png)

**Leases (one per VLAN, starting at .11 because of the exclusions):**

![show ip dhcp binding](screenshots/03-show-ip-dhcp-binding.png)

**PC0 received its address, mask, and gateway:**

![PC0 ipconfig](screenshots/04-pc0-ipconfig-dhcp.png)

**Inter-VLAN connectivity still works (TTL=127 means one router hop):**

![ping](screenshots/05-ping-pc0-to-pc2.png)

## Troubleshooting: DHCP failing with a correct-looking config

While running failure tests, PC2 (Guest VLAN) could not get an address and kept reporting "DHCP request failed."

![DHCP failed](screenshots/06-broken-no-addresses.png)

**What I checked first:**
- Router interfaces and subinterfaces were up/up
- Exclusions were correct (3 per pool)
- The GUEST pool showed the full 254-address range

**Cause:** a typo in the GUEST pool, `network 192.168.30.0 255.255.255.8`, which is not a valid subnet mask, so the pool could not serve PC2's requests.

**Fix:** corrected the mask to `255.255.255.0`. PC2 then leased 192.168.30.11 with its gateway and DNS server.

![Fixed](screenshots/07-fixed-pool.png)

**Takeaway:** `show running-config | section dhcp` is a fast way to catch typos in pool settings. Verify each layer (link, interface, pool config) instead of assuming.

## Other failure tests
- **Excluded the entire GUEST range:** PC2 reported "DHCP request failed" with address 0.0.0.0, because excluded addresses are never offered.
- **Removed `default-router` from a pool:** the PC received an address but no gateway, so cross-VLAN pings failed.

## What I learned
- The DORA process and why a router can serve DHCP across VLANs
- Why exclusions matter, and how `show ip dhcp pool` and `show ip dhcp binding` read
- Why a host with no default gateway cannot reach other subnets
- Layered troubleshooting for service failures

## Tools
Cisco Packet Tracer, Cisco IOS CLI

## Files
- `lab2-dhcp.pkt`: Packet Tracer file
- `configs/`: device running configs
- `screenshots/`: verification output
