# Multicast for NTP

Course lab notes for enabling IPv4 multicast routing, PIM sparse mode, and a rendezvous point. The original lab-specific address has been replaced with a documentation address.

```text
router multicast
 ipv4 routing

interface Ethernet 1
 pim ipv4 sparse-mode

interface Loopback0
 ip address 192.0.2.10/32
 pim ipv4 sparse-mode

router pim sparse-mode
 ipv4
  rp address 192.0.2.10
```

`192.0.2.0/24` is reserved for documentation examples. Verify syntax and design requirements against the target platform before use.
