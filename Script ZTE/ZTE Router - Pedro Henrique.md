# Script ZTE – Router (Pedro Henrique)

```bash
configure terminal

interface gpon_olt-1/[portaslotid]/[portaid]
	onu [onuID] type ROUTER sn [serial]
exit

interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
	name GPON00F0DAD8
	sn-bind enable sn
	tcont 1 profile GLOBAL
	gemport 1 tcont 1
exit

interface vport-1/[portaslotid]/[portaid].[onuID]:1
	service-port 1 user-vlan [portavlan] vlan [portavlan] svlan [portaParam1]
exit

pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
	service 1 gemport 1 vlan [portavlan]
	wan-ip 1 ipv4 mode pppoe username [usuario] password [senha] vlan-profile pppoe-[portavlan] host 1
	security-mgmt 1 state enable ingress-type iphost 1 protocol web
	security-mgmt 1 state enable mode forward ingress-type wan protocol web
exit 

end
write
exit
exit
```
