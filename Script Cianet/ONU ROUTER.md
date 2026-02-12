# Script Cianet – ONU Router

```bash
interface gpon-olt [portaslotid]/[portaid]
onu [onuID] type 1porta sn [serial]
exit
interface gpon-onu [portaslotid]/[portaid]:[onuID]
name [splitUsuario]
tcont 1 profile 1GB
gemport 1 tcont 1
service-port 1 gemport 1 user-vlan untagged vlan-add [portavlan]
remote service 1 gem 1
remote uni eth_1/1 vlan-mode transparent
remote wan 1 route internet pppoe [splitUsuario] [senha] vlan-mode tag [portavlan] priority 1
```
