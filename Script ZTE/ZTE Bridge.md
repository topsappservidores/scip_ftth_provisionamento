# Script ZTE – Bridge

```bash
configure terminal
interface gpon-olt_1/[portaslotid]/[portaid]
onu [onuID] F601 sn [serial]
!
exit
interface gpon-onu_1/[portaslotid]/[portaid]:[onuID] 
name [nomeCliente]
tcont 1 profile 1G
gemport 1 tcont 1
!
exit
interface vport-1/[portaslotid]/[portaid]:[onuID]
service-port 1 vport 1 user-vlan [portavlan] vlan [portavlan]
!
exit
pon-onu-mng gpon-onu_1/[portaslotid]/[portaid]:[onuID] 
service 1 gemport 1 vlan [portavlan]
vlan port eth_0/1 mode tag vlan [portavlan]
exit
```
