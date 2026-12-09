# Static IPv6 Routing

Course lab notes for configuring IPv6 interface addresses and static routes. The embedded course image from the original vault is not included in this text-focused export.

```text
interface Ethernet 2
 ipv6 enable
 ipv6 address fe80::46:1 link-local

interface Ethernet 3
 ipv6 enable
 ipv6 address fe80::46:3 link-local

interface loopback0
 ipv6 enable
 ipv6 address 2001:db8:46::3/128

interface Ethernet 3
 ipv6 enable
 ipv6 address 2001:db8:46:2::1/64

ipv6 route 2001:db8:46::1/128 Ethernet 1 fe80::46:1
ipv6 route 2001:db8:46::2/128 Ethernet 1 fe80::46:2
ipv6 route 2001:db8:46::3/128 Ethernet 2 fe80::46:3
ipv6 route 2001:db8:46:3::/64 Ethernet 2 fe80::46:3
```

The `2001:db8::/32` addresses are documentation examples. These notes are a record of coursework, not a production-ready configuration.
