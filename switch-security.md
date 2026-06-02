# Switch Security – Mitigating LAN Attacks

## 1. Port Security
Limits the number of MAC addresses allowed on a switch port.
Prevents MAC flooding attacks.

```bash
Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security violation restrict
Switch(config-if)# switchport port-security mac-address sticky
```

## 2. DHCP Snooping
Prevents rogue DHCP servers from assigning incorrect IP addresses.

```bash
Switch(config)# ip dhcp snooping
Switch(config)# ip dhcp snooping vlan 10
Switch(config)# interface fa0/1
Switch(config-if)# ip dhcp snooping trust
```

## 3. Dynamic ARP Inspection (DAI)
Prevents ARP spoofing and ARP poisoning attacks.

```bash
Switch(config)# ip arp inspection vlan 10
Switch(config)# interface fa0/1
Switch(config-if)# ip arp inspection trust
```

## 4. Disabling Unused Ports
Reduces attack surface by shutting down ports not in use.

```bash
Switch(config)# interface range fa0/10-24
Switch(config-if-range)# shutdown
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 999
```

## Key Concepts
- **MAC flooding**: attacker overwhelms CAM table, switch broadcasts all traffic
- **Rogue DHCP**: attacker assigns wrong gateway to intercept traffic (MITM)
- **ARP spoofing**: attacker links their MAC to a legitimate IP address
- **Black hole VLAN**: unused VLAN with no routing, isolates inactive ports
