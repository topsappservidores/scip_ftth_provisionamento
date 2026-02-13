```
configure terminal

interface gpon_olt-1/[portaslotid]/[portaid]
onu [onuID] type [onumodel] sn [serial]
exit

# 2. Configuração de T-CONT e GEMPORT
interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
name "[nomeCliente]"
description [splitUsuario]
tcont 1 profile SMARTOLT-400M-UP
gemport 1 name internet tcont 1
exit

interface vport-1/[portaslotid]/[portaid].[onuID]:1
service-port 1 user-vlan [vlanID] vlan [vlanID]
qos traffic-policy SMARTOLT-800M-DOWN direction egress
exit

# 4. Configuração de WAN e PPPoE (DENTRO DO PON-ONU-MNG)
pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
service 1 gemport 1 vlan [vlanID]
wan-ip  ipv4 mode pppoe username [splitUsuario] password [senha] vlan-profile arch-vlan-301 host 1
veip 1
dhcp-ip ethuni eth_0/1 from-onu
exit

exit
write

```