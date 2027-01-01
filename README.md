<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Policy-based site-to-site IPsec VPN with IKEv2</h1>

[Video](https://youtu.be/ueamM29DIdg) · [Technical report (PDF)](docs/technical-report.en.pdf)

> The screenshots come from the original lab. Identifying details have been masked in this edition. The configuration files use placeholders for private fields. Use them as references.

Traffic from PC-A to PC-B matches the selector on R1. The crypto map brings up the IKEv2 session with R2. The IPsec counters on R1 show what happened to the packets in each direction.

## Contents

1. [Lab objective](#lab-objective)
2. [Topology used](#topology-used)
3. [Repository structure](#repository-structure)
4. [What is a Policy-Based IKEv2 VPN?](#what-is-a-policy-based-ikev2-vpn)
5. [Base configuration of the devices](#base-configuration-of-the-devices)
6. [Explanation of R1 Script](#explanation-of-r1-script)
7. [Explanation of the IKEv2 section](#explanation-of-the-ikev2-section)
8. [Explanation of IPSec, ACL and crypto map](#explanation-of-ipsec-acl-and-crypto-map)
9. [Explanation of R2 Script](#explanation-of-r2-script)
10. [Difference Between IKEv1 and IKEv2](#difference-between-ikev1-and-ikev2)
11. [Operation flow](#operation-flow)
12. [Connectivity tests](#connectivity-tests)
13. [Main verification commands](#main-verification-commands)
14. [Validation summary](#validation-summary)
15. [Final Result](#final-result)

## Lab objective

This lab configures a **point-to-point, policy-based site-to-site VPN with IKEv2 and IPsec**. It connects LAN A behind R1 to LAN B behind R2.

Traffic between the two LANs crosses the ISP. When PC-A contacts PC-B, the ACL on R1 selects traffic between the networks. R1 and R2 negotiate an IKEv2 association and IPsec encrypts the packets between the routers.

## Topology used

![VPN IKEv2 Policy-Based Topology](images/01_topologia.png)

The topology is composed of two sites:

| Site | Device | Network | Main IP |
|---|---|---:|---:|
| LAN A | PC-A | 192.168.45.0/24 | 192.168.45.10 |
| LAN A | R1 | LAN A Gateway | 192.168.45.1 |
| WAN | R1 | Link to ISP | 20.25.8.46/30 |
| WAN | ISP | Towards R1 | 20.25.8.45/30 |
| WAN | ISP | Towards R2 | 20.25.8.49/30 |
| WAN | R2 | Link to ISP | 20.25.8.50/30 |
| LAN B | R2 | LAN B Gateway | 192.168.84.1 |
| LAN B | PC-B | 192.168.84.0/24 | 192.168.84.10 |

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`configs/`](configs/) | Configurations for the VPCS hosts, both switches, the ISP and both VPN endpoints. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 8 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

## What is a Policy-Based IKEv2 VPN?

A **site-to-site VPN** connects two complete networks. In this case, it connects LAN A `192.168.45.0/24` with LAN B `192.168.84.0/24`.

It is **point-to-point** because the tunnel is formed directly between two routers:

```text
R1 <====== VPN IPSec IKEv2 ======> R2
```

It is **policy-based** because the router uses a policy to decide which traffic should be encrypted. That policy is defined with an ACL called `ACL-IKEV2-POLICY`.

On R1, the ACL indicates that traffic from LAN A to LAN B should be encrypted:

```cisco
permit ip 192.168.45.0 0.0.0.255 192.168.84.0 0.0.0.255
```

On R2, the ACL is configured in reverse:

```cisco
permit ip 192.168.84.0 0.0.0.255 192.168.45.0 0.0.0.255
```

This traffic is called **interesting traffic**, because it is the traffic that activates the VPN and must travel protected by IPSec.

## Base configuration of the devices

### PC-A

For PC-A the IP `192.168.45.10/24` was configured and as gateway the LAN IP of R1 was used:

```bash
ip 192.168.45.10/24 192.168.45.1
save
```

Complete configuration: [`configs/PC-A.vpcs`](configs/PC-A.vpcs)

### PC-B

For PC-B the IP `192.168.84.10/24` was configured and as gateway the LAN IP of R2 was used:

```bash
ip 192.168.84.10/24 192.168.84.1
save
```

Complete configuration: [`configs/PC-B.vpcs`](configs/PC-B.vpcs)

### SW1 and SW2

On SW1 the VLAN 10 was created for LAN A. On SW2 the VLAN 20 was created for LAN B. The ports connected to the routers and to the PCs were configured as access ports.

Complete configurations:

- [`configs/SW1.cfg`](configs/SW1.cfg)
- [`configs/SW2.cfg`](configs/SW2.cfg)

### ISP

The ISP connects the WAN interfaces of R1 and R2. Only the VPN endpoints handle the private LAN routes.

Complete configuration: [`configs/ISP.cfg`](configs/ISP.cfg)

## Explanation of R1 Script

The complete configuration of R1 is in [`configs/R1.cfg`](configs/R1.cfg).

### Interfaces and default route

```cisco
interface GigabitEthernet0/0
 description WAN towards ISP
 ip address 20.25.8.46 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description LAN A to SW1
 ip address 192.168.45.1 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 20.25.8.45
```

The `GigabitEthernet0/0` interface is the WAN of R1 toward the ISP. The crypto map is applied there because traffic is encrypted through this interface toward R2.

The `GigabitEthernet0/1` interface is LAN A and functions as the gateway of PC-A.

The default route sends unknown traffic toward the ISP. When that traffic matches the VPN ACL, the router encrypts it before sending it.

## Explanation of the IKEv2 section

### IKEv2 Proposal

```cisco
crypto ikev2 proposal PROP-IKEV2-POLICY
 encryption aes-cbc-256
 integrity sha256
 group 14
```

The **proposal** defines the algorithms that R1 proposes to use during the IKEv2 negotiation.

- `encryption aes-cbc-256`: uses AES 256-bit for encryption.
- `integrity sha256`: uses SHA-256 to validate integrity.
- `group 14`: uses Diffie-Hellman group 14 to generate keys securely.

In simple terms, this block defines **what level of security will be proposed to establish the VPN**.

### IKEv2 Policy

```cisco
crypto ikev2 policy POL-IKEV2-POLICY
 proposal PROP-IKEV2-POLICY
```

The **policy** tells the router to use the previous proposal during negotiation. The proposal defines the algorithms, and the policy activates it as a valid option for IKEv2.

### IKEv2 Keyring

```cisco
crypto ikev2 keyring KR-IKEV2-POLICY
 peer R2
  address 20.25.8.50
  pre-shared-key local <LAB_KEY>
  pre-shared-key remote <LAB_KEY>
```

The **keyring** stores the information of the VPN peer and the pre-shared key.

- `peer R2`: identifies the remote router.
- `address 20.25.8.50`: indicates that the remote peer of R1 is the WAN of R2.
- `pre-shared-key`: defines the shared key that both routers will use to authenticate.

If the key does not match on R1 and R2, the VPN will not establish.

### IKEv2 Profile

```cisco
crypto ikev2 profile PROF-IKEV2-POLICY
 match identity remote address 20.25.8.50 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR-IKEV2-POLICY
```

The **profile** links the peer identity, the authentication method, and the keyring.

- `match identity remote address`: indicates against which peer this profile will be used.
- `authentication remote pre-share`: the remote router will authenticate with PSK.
- `authentication local pre-share`: the local router will also authenticate with PSK.
- `keyring local`: calls the keyring where the key is stored.

In summary, the profile answers this question: **How do I recognize and authenticate the other router?****

## Explanation of IPSec, ACL and crypto map

### Transform-set IPSec

```cisco
crypto ipsec transform-set TS-IKEV2-POLICY esp-aes 256 esp-sha-hmac
 mode tunnel
```

The **transform-set** defines how IPSec will protect the real traffic between PC-A and PC-B.

- `esp-aes 256`: encrypts the traffic with AES-256.
- `esp-sha-hmac`: validates integrity/authentication of the IPSec packets.
- `mode tunnel`: encapsulates the original packet inside another IP packet. This mode is the most common in site-to-site VPN.

### Interesting Traffic ACL

```cisco
ip access-list extended ACL-IKEV2-POLICY
 permit ip 192.168.45.0 0.0.0.255 192.168.84.0 0.0.0.255
```

This ACL is not used to block traffic. It is used to identify which traffic should be encrypted. On R1, the interesting traffic is the one going from LAN A to LAN B.

### Crypto map

```cisco
crypto map CMAP-IKEV2-POLICY 10 ipsec-isakmp
 set peer 20.25.8.50
 set transform-set TS-IKEV2-POLICY
 set ikev2-profile PROF-IKEV2-POLICY
 match address ACL-IKEV2-POLICY
```

The **crypto map** puts all the pieces together:

- `set peer`: indicates the remote router.
- `set transform-set`: indicates how IPSec will protect the traffic.
- `set ikev2-profile`: indicates which IKEv2 profile will be used to negotiate.
- `match address`: indicates which ACL defines the interesting traffic.

Then the crypto map is applied on the WAN interface:

```cisco
interface GigabitEthernet0/0
 crypto map CMAP-IKEV2-POLICY
```

This allows the router to check the traffic leaving through the WAN and encrypt the one that matches the ACL.

## Explanation of R2 Script

The complete configuration of R2 is in [`configs/R2.cfg`](configs/R2.cfg).

R2 uses the same logic as R1, but reversed. Its local LAN is `192.168.84.0/24` and the remote LAN is `192.168.45.0/24`.

That is why its ACL is as follows:

```cisco
ip access-list extended ACL-IKEV2-POLICY
 permit ip 192.168.84.0 0.0.0.255 192.168.45.0 0.0.0.255
```

It also changes the remote peer. For R2, the peer is R1:

```cisco
set peer 20.25.8.46
```

And in the IKEv2 profile, the WAN IP of R1 is recognized:

```cisco
match identity remote address 20.25.8.46 255.255.255.255
```

## Difference Between IKEv1 and IKEv2

IKEv1 and IKEv2 are used to negotiate IPSec VPNs, but IKEv2 is more modern and more organized.

In IKEv1 normally blocks like:

```cisco
crypto isakmp policy
crypto isakmp key
crypto ipsec transform-set
crypto map
```

In IKEv2 the configuration is better separated:

```cisco
crypto ikev2 proposal
crypto ikev2 policy
crypto ikev2 keyring
crypto ikev2 profile
crypto ipsec transform-set
crypto map
```

IKEv1 works with the traditional concept of **Phase 1** and **Phase 2**. IKEv2 works with **IKE SA** and **Child SA/IPSec SA**. In practice, IKEv2 is cleaner, more efficient, and more recommended for modern configurations.

## Operation flow

When PC-A pings PC-B, the following occurs:

1. PC-A sends traffic toward `192.168.84.10`.
2. The traffic arrives at R1.
3. R1 checks the ACL `ACL-IKEV2-POLICY`.
4. As the traffic matches the ACL, it is considered interesting traffic.
5. R1 negotiates IKEv2 with R2 using the PSK `<LAB_KEY>`.
6. R1 and R2 agree on AES-256, SHA-256 and DH group 14.
7. The IKE SA is created.
8. Then the IPSec SA is created.
9. The real traffic between PC-A and PC-B travels encrypted.
10. R2 receives the traffic, decrypts it, and delivers it to PC-B.

## Connectivity tests

To validate the VPN, real traffic was first generated from PC-A toward PC-B. This is important because a policy-based VPN typically comes up when it detects interesting traffic that matches the ACL.

First, this command was executed from PC-A:

```bash
ping 192.168.84.10
```

Then the IKEv2 negotiation, the IPSec session, the encryption counters and the ACL matches were checked.

### Verification of IKEv2 SA on R1

![show crypto ikev2 sa](images/02_r1_show_crypto_ikev2_sa.png)

The command `show crypto ikev2 sa` demonstrates that the IKEv2 negotiation was successful. In the output, the remote peer `20.25.8.50` and the state `READY` are observed, confirming that R1 and R2 successfully created the IKEv2 security association.

### Verification of IPSec SA on R1

![show crypto ipsec sa part 1](images/03_r1_show_crypto_ipsec_sa_1.png)

The command `show crypto ipsec sa` demonstrates that IPSec is protecting real traffic. In the output, packets `encaps`, `encrypt`, `decaps` and `decrypt` are observed, indicating that R1 is correctly encrypting and decrypting traffic.

![show crypto ipsec sa part 2](images/04_r1_show_crypto_ipsec_sa_2.png)

In the continuation, inbound and outbound SAs in state `ACTIVE` are observed. This confirms that there are security associations for inbound and outbound IPSec traffic.

### Verification of VPN session

![show crypto session](images/05_r1_show_crypto_session.png)

The command `show crypto session` shows a clear summary of the VPN. In the output, `Session status: UP-ACTIVE`, the peer `20.25.8.50` and the IPSec flow between `192.168.45.0/24` and `192.168.84.0/24` are observed.

### Verification of interesting traffic ACL

![show access-lists ACL-IKEV2-POLICY](images/06_r1_show_access_lists_acl_ikev2_policy.png)

The command `show access-lists ACL-IKEV2-POLICY` confirms that the ACL is matching traffic between the two LANs. In the output, matches are observed, meaning that the correct traffic is being selected for the VPN.

### Verification of crypto map

![show crypto map](images/07_r1_show_crypto_map.png)

The `show crypto map` command confirms that the crypto map is configured with the correct peer `20.25.8.50`, the transform-set `TS-IKEV2-POLICY`, the profile `PROF-IKEV2-POLICY`, the ACL `ACL-IKEV2-POLICY`, and that it is applied on `GigabitEthernet0/0`.

### Successful ping from PC-A to PC-B

![Ping PC-A via PC-B](images/08_pc_a_ping_pc_b.png)

Finally, the ping from PC-A to PC-B was successful. This confirms that end-to-end communication is working and that the traffic between both LANs is passing through the IPSec IKEv2 VPN.

## Main verification commands

On PC-A

```bash
ping 192.168.84.10
```

On R1:

```cisco
show crypto ikev2 sa
show crypto ipsec sa
show crypto session
show access-lists ACL-IKEV2-POLICY
show crypto map
```

On R2:

```cisco
show crypto ikev2 sa
show crypto ipsec sa
show crypto session
show access-lists ACL-IKEV2-POLICY
show crypto map
```

## Validation summary

| Reading on R1 | Observation | Check |
| --- | --- | --- |
| `show crypto ikev2 sa` | `READY` | Negotiation with the remote peer. |
| `show crypto ipsec sa` | Encapsulated and decapsulated packets | Traffic in both directions. |
| `show crypto session` | `UP-ACTIVE` | Session associated with the flow between the two LANs. |
| ACL | Matches for the selected traffic | The test reaches the intended rule. |
| Crypto map | Applied on the WAN | The policy is attached to the exit interface. |

## Final Result

The IPSec IKEv2 Policy-Based VPN is functioning correctly. The output shows that:

- The IKE SA is in the state `READY`.
- The VPN session is `UP-ACTIVE`.
- The ACL has matches for interesting traffic.
- The crypto map is applied on the WAN interface of R1.
- The IPSec counters show encrypted and decrypted traffic.
- PC-A is able to communicate with PC-B via ping.

### Locate a break between the two LANs

Before and after a test from PC-A, compare ACL hits with IPsec counters for the same peer. If hits increase but the receiver records no incoming packets, compare the networks selected at each end. If packets reach the other LAN, check the return path from PC-B.

---

iClexi · [MIT License](LICENSE)
