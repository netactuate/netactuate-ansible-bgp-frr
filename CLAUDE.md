# netactuate-ansible-bgp-frr — AI Provisioning Context

This playbook deploys anycast BGP infrastructure on NetActuate's global edge using FRR
(Free Range Routing). Same API, same variables, same inventory format as the BIRD2 variant
— only the BGP daemon differs.

Success means: every node has FRR running with bgpd, all BGP sessions are Established,
and your anycast prefixes are reachable from anywhere via the nearest PoP.

## Required Inputs

| Input | Source | Example |
|-------|--------|---------|
| API key | portal.netactuate.com/account/api | `"abc123..."` |
| Contract ID | Portal API page | `"12345"` |
| BGP group ID | NetActuate support | `"67890"` |
| ASN | NetActuate or customer-owned | `"65000"` |
| IPv4 prefix | Assigned with BGP group | `"192.0.2.0/24"` |
| IPv6 prefix | Assigned with BGP group | `"2001:db8::/48"` |
| Anycast IPv4 | First usable in prefix | `"192.0.2.1"` |
| Anycast IPv6 | First usable in prefix | `"2001:db8::1"` |
| SSH public key | Customer's local machine | Content of `~/.ssh/id_ed25519.pub` |
| Locations | Customer choice | `LAX, FRA, SIN, LHR, TYO` |
| Plan | Customer choice | `"VR8x4x50"` |
| Hostname pattern | Customer choice | `"myapp-POP-edge1.example.com"` |

## Files to Edit

### 1. `keys.pub`
Paste the customer's SSH public key.

### 2. `group_vars/all`
Copy from `group_vars/all.example` and set:
```yaml
auth_token: "<API_KEY>"
bgp_group: "<BGP_GROUP_ID>"
contract_id: "<CONTRACT_ID>"

bgp_networks:
    IPv4:
    - { net: "<IPV4_PREFIX>/<CIDR>", ips: [ "<ANYCAST_IPV4>" ], origin: "<ASN>" }
    IPv6:
    - { net: "<IPV6_PREFIX>/<CIDR>", ips: [ "<ANYCAST_IPV6>" ], origin: "<ASN>" }
```

### 3. `hosts`
Add one line per node under `[nodes]`:
```ini
myapp-LAX-edge1.example.com location=LAX bgp_enabled=True plan='VR8x4x50'
```

## Commands to Run

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade pip && pip install ansible
pip install git+https://github.com/netactuate/naapi.git@vapi2
ansible-galaxy collection install git+https://github.com/netactuate/ansible-collection-compute.git,vapi2

ansible-playbook createnode.yaml
ansible-playbook bgp.yaml
```

## How to Validate

```bash
ssh ubuntu@<node-ip>
sudo vtysh -c "show bgp summary"
```

**Expected:** All peers show `Established` state with PfxRcd > 0.

```bash
sudo vtysh -c "show ip bgp"
```

**Expected:** Your IPv4 prefix appears in the BGP table.

## How to Tear Down

```bash
ansible-playbook deletenode.yaml
```

## FRR Config Explanation

Config file: `/etc/frr/frr.conf` (generated from `roles/frr/templates/frr.conf.j2`)
Daemons file: `/etc/frr/daemons` (bgpd and vtysh_enable set to `yes`)

The template generates:
- **router bgp**: Uses customer ASN, node's public IP as router-id
- **neighbors**: One entry per IPv4 and IPv6 upstream peer from the API
- **address-family ipv4/ipv6 unicast**: Announces customer prefixes
- **prefix-lists**: BGP-ANNOUNCE-V4/V6 — only permit customer prefixes, deny default
- **route-maps**: EXPORT-BGP-V4/V6 filters outbound to only announced prefixes;
  ACCEPT-IN permits all inbound

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `UNREACHABLE` during createnode | VM still booting | Wait 60s and re-run `createnode.yaml` |
| `netactuate.compute.node` not found | Collection not installed | Run `ansible-galaxy collection install ...` |
| BGP session stays at `Connect` | Peering not converged | Wait 2-5 min; check `vtysh -c "show bgp neighbors"` |
| FRR not starting | Daemons file not updated | Check `/etc/frr/daemons` — bgpd must be `yes` |
| No routes announced | Prefix-list mismatch | Verify bgp_networks in group_vars/all matches assigned prefix |

## Full Variable Reference

| Variable | Location | Type | Description |
|----------|----------|------|-------------|
| `auth_token` | group_vars/all | string | NetActuate API key |
| `ssh_public_key` | group_vars/all | string | Path to public key file |
| `operating_system` | group_vars/all | string | `Ubuntu 24.04 LTS (20240423)` |
| `bgp_group` | group_vars/all | string | BGP group ID |
| `contract_id` | group_vars/all | string | Billing contract ID |
| `bgp_networks` | group_vars/all | dict | IPv4/IPv6 prefixes, anycast IPs, origin ASN |
| `location` | hosts (per-node) | string | PoP code |
| `bgp_enabled` | hosts (per-node) | boolean | Must be `True` |
| `plan` | hosts (per-node) | string | VM plan |
