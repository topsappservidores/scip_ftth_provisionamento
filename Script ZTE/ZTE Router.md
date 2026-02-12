# Script ZTE – Router

```bash
configure terminal
interface gpon_olt-1/[portaslotid]/[portaid]
onu [onuID] type F670LV1.1.01 sn [serial]
exit
configure terminal
interface gpon_onu-1/[portaslotid]/[portaid]:[onuID]
tcont 1 profile UP-1GBPS
gemport 1 tcont 1
exit
interface vport-1/[portaslotid]/[portaid].[onuID]:1
service-port 1 user-vlan [vlanID] vl
service-port 1 user-vlan [vlanID] vlan [vlanID] 
exit
pon-onu-mng gpon_onu-1/[portaslotid]/[portaid]:[onuID]
service 1 gemport 1 vlan [vlanID] 
wan-ip 1 ipv4 mode pppoe username [usuario] password [senha] vlan-profile [vlanID] host 1
end
write
```
