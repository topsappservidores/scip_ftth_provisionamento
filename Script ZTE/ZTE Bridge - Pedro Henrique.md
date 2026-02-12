# Script ZTE – Bridge (Pedro Henrique)

```bash
configure terminal

interface gpon_olt-1/[portaslotid]/[portaid]
	onu [onuID] type BRIDGE sn [serial]
exit

interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
	name "[nomeCliente]"
	sn-bind enable sn
	tcont 1 profile GLOBAL
	gemport 1 tcont 1
exit

interface vport-1/[portaslotid]/[portaid].[onuID]:1
	service-port 1 user-vlan [portavlan] vlan [portavlan] svlan [portaParam1]
exit

pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
  service 1 gemport 1 vlan [portavlan]
  vlan port eth_0/1 mode tag vlan [portavlan]
exit 

end
write
exit
exit
```
