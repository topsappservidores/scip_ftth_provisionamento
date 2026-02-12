# Script Huawei – ONU Router

```bash
[desprovisionar]
conf
interface gpon 0/[portaslotid]
ont add [portaid] sn-auth [serial] omci ont-lineprofile-id [portavlan] ont-srvprofile-id 11 desc "[nomeCliente]"
ont ipconfig [portaid] [onuID] pppoe vlan [portavlan] priority 5 user-account username [splitUsuario] password [senha]
ont internet-config [portaid] [onuID] ip-index 0
ont wan-config [portaid] [onuID] ip-index 0 profile-id 0
ont tr069-server-config [portaid] [onuID] profile-id 10
ont port route [portaid] [onuID] eth 1-4 enable
quit
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 1 multi-service user-vlan [portavlan] tag-transform translate
service-port desc [servicoPortaID] description "[nomeCliente]"
```
