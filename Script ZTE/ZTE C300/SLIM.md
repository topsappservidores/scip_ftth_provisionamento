# Script ZTE – Slim Router

```bash
configure terminal
interface gpon-olt_1/[portaslotid]/[portaid]
onu [onuID] type [onumodel] sn [serial]
exit
interface gpon-onu_1/[portaslotid]/[portaid]:[onuID]
name "[nomeCliente]"
description [splitUsuario]
tcont 1 profile a-upload-50m
gemport 1 unicast tcont 1 dir both
gemport 1 traffic-limit downstream a-download-100m
switchport mode hybrid vport 1
service-port 1 vport 1 user-vlan [vlanID] vlan [vlanID]
exit
pon-onu-mng gpon-onu_1/[portaslotid]/[portaid]:[onuID]
flow 1 priority 0
gemport 1 flow 1
wan-ip 1 ipv4 mode pppoe username [splitUsuario] password [senha] vlan-profile [vlanID]
switchport-bind switch_0/1 iphost 1
dhcp-ip ethuni eth_0/1 from-onu
exit
exit
write
```
