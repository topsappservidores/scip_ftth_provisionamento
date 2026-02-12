# Script TP-Link – Slim Router

```bash
[desprovisionar]
conf
interface gpon 0/[portaslotid]
ont add [portaid] sn-auth "[serial]" omci ont-lineprofile-id 1 ont-srvprofile-id 10 desc "[splitUsuario]"
ont port route [portaid] [onuID] eth 1 enable
ont ipconfig [portaid] [onuID] ip-index 0 pppoe vlan [portavlan] priority 0 user-account username "[usuario]" password "[senha]"
ont internet-config [portaid] [onuID] ip-index 0
ont wan-config [portaid] [onuID] ip-index 0 profile-id 0
quit
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 1 multi-service user-vlan [portavlan] tag-transform translate inbound traffic-table index 17 outbound traffic-table index 18
service-port desc [servicoPortaID] description "[nomeCliente]"
save
quit
quit
```
