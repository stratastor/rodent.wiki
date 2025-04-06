# Troubleshooting Asymmetric Routing with Multiple ENIs in Samba AD DC on Ubuntu

## Overview

When running Samba AD DC on an Ubuntu server with multiple ENIs (Elastic Network Interfaces) in the same public subnet on AWS, you might encounter connectivity issues from internal instances—even though external connections work correctly. This guide documents a case where a Samba AD DC server (FS) with two network interfaces experienced connection failures when accessed from a TEST instance.

## Problem Description

**Environment:**

- **FS instance (Samba AD DC):**
  - Primary interface (`enX0`): **172.31.2.47**
  - Secondary interface (`ens6`): **172.31.11.191**
- **TEST instance:** **172.31.14.189**

**Symptoms:**

- Connections initiated from the TEST instance (e.g., telnet to port 22 for SSH or port 445 for SMB) hung indefinitely.
- SSH connections from an external client (e.g., from my Mac) to the FS instance worked normally.

**Initial Checks:**

- Security groups allowed traffic on the necessary ports (using 0.0.0.0/0 and CIDR `172.31.0.0/16`).
- Host firewalls (UFW) were inactive.
- Network ACLs were correctly configured.

## Investigation

### Traffic Capture and Asymmetric Routing

Using `tcpdump` on the FS instance revealed that the FS was replying with a source IP of **172.31.11.191** (from `ens6`), even though the connection was received on **172.31.2.47** (on `enX0`). This mismatch causes asymmetric routing where the reply packet’s source IP does not match the destination IP of the original request, leading to connection failure.

### Example Routing Output

Before implementing policy-based routing, the routing table on FS looked like this:

```bash
ubuntu@RODENT-FS1:/mnt/test$ ip route
default via 172.31.0.1 dev enX0 proto dhcp src 172.31.2.47 metric 100 
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown 
172.18.0.0/16 dev br-5b0ec349e35a proto kernel scope link src 172.18.0.1 linkdown 
172.19.0.0/16 dev br-6f3d5e31f4b3 proto kernel scope link src 172.19.0.1 linkdown 
172.20.0.0/16 dev br-47232d77e9a7 proto kernel scope link src 172.20.0.1 
172.31.0.0/20 dev ens6 proto kernel scope link src 172.31.11.191 
172.31.0.0/20 dev enX0 proto kernel scope link src 172.31.2.47 metric 100 
172.31.0.1 dev enX0 proto dhcp scope link src 172.31.2.47 metric 100 
172.31.0.2 dev enX0 proto dhcp scope link src 172.31.2.47 metric 100
```

Then, a dedicated routing table for the `enX0` interface was added:

```bash
ubuntu@RODENT-FS1:/mnt/test$ sudo ip route add default via 172.31.0.1 dev enX0 table 100
```

The routing table output remained similar because the new default route in table 100 is used only when specified by a policy rule.

### Policy-Based Routing Rule

The key change was to direct traffic originating from 172.31.2.47 to use table 100:

```bash
ubuntu@RODENT-FS1:/mnt/test$ sudo ip rule add from 172.31.2.47 lookup 100
```

Verification of the routing rule:

```
ubuntu@RODENT-FS1:/mnt/test$ ip rule show
0:      from all lookup local
32765:  from 172.31.2.47 lookup 100
32766:  from all lookup main
32767:  from all lookup default
```

With this rule in place, any packet with a source IP of 172.31.2.47 will use the routing table that forces it to exit via enX0. This ensures that replies to incoming requests on 172.31.2.47 are sent with the correct source IP.

## Resolution and Testing

After adding the policy-based routing rule, connectivity from the TEST instance to the FS instance on both port 22 (SSH) and port 445 (SMB) was successfully restored. Traffic captures confirmed that response packets now carried the correct source IP (172.31.2.47).

## Conclusion

The issue was caused by asymmetric routing on a multi-homed FS instance, where replies were being sent out via the secondary interface (ens6) with the wrong source IP. Implementing a policy-based routing rule directing traffic from 172.31.2.47 to use a dedicated routing table (table 100) resolved the issue.