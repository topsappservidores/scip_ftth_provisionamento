# Script Parks – Bridge

```bash
configure terminal
interface gpon[portaid]
onu add serial-number [serial]
onu [serial] flow bridge_onu
onu [serial] vlan-translation-profile [portavlan] uni-port 1
onu [serial] ethernet-profile auto-on uni-port 1
onu [serial] alias [usuario]




configure terminal
!
interface gpon[portaalias]
onu add serial-number [serial]
onu [serial] alias [alias]
onu [alias] ethernet-profile auto-on uni-port 1
onu [alias] flow-profile onu_bridge_vlan_[portavlan]_pon[portaid]
onu [alias] vlan-translation-profile _[portavlan] uni-port 1
onu reset [alias]
!
```
