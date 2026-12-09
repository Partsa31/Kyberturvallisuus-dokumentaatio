# Access Security Technologies

Course lab notes on defensive access-layer controls. Device labels and the embedded screenshot from the original vault have been omitted.

## DHCP snooping

The notes enabled DHCP snooping globally and for a VLAN, then trusted only the intended uplink ports. Client-facing ports were configured with a binding limit.

```text
dhcpv4-snooping
vlan 32
 dhcpv4-snooping

interface 1/1/1-1/1/2
 dhcpv4-snooping trust

interface 1/1/3-1/1/7
 dhcpv4-snooping max-bindings 1
```

## Port security

The lab example enabled port security and limited the number of clients on access ports.

```text
port-access port-security enable
port-access event-log client

interface 1/1/3-1/1/7
 port-access allow-flood-traffic disable
 port-access port-security
  enable
  client-limit 1
```

These are study examples, not validated production templates. Confirm the behavior and command syntax for the switch model and software version in use.
