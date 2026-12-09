# Centralized Syslog

Course lab notes for sending device logs and NTP traffic through a management VRF. The original management addresses and device-specific examples have been generalized; `192.0.2.0/24` is reserved for documentation examples.

```text
interface Management1
 vrf MGMT
 ip address 192.0.2.11/24
 no shutdown

ntp server vrf MGMT 192.0.2.103 prefer iburst

logging vrf MGMT host 192.0.2.103
logging format hostname ipv4
logging facility local0
```

The original notes also used separate syslog facilities for network-device groups and configured a Linux `rsyslog` host to write those facilities to separate files. Verify commands and logging requirements against the target platform before use.
