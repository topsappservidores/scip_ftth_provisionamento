# FiberHome Telnet – Script Bridge

```bash
cd gpononu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] link [portaid] onu [onuID] type 5506-01-A1
cd epononu
cd qinq
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 service number 1
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 service 1 vlan_mode tag 0 33024 [portavlan]
apply onu [portaslotid] [portaid] [onuID] vlan
```
