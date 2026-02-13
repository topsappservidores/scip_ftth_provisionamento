# Script TP-Link – Slim Router

```bash
[desprovisionar]
conf
interface gpon 0/[portaslotid]
ont add [portaid] sn-auth "[serial]" omci ont-lineprofile-id 1 ont-srvprofile-id 2 desc "[nomeCliente]"
ont ipconfig [portaid] [onuID] ip-index 0 pppoe vlan [portavlan] priority 0 user-account username "[usuario]" password "[senha]"
ont internet-config [portaid] [onuID] ip-index 0
ont wan-config [portaid] [onuID] ip-index 0 profile-id 0
ont port route [portaid] [onuID] eth 1 enable
ont port native-vlan [portaid] [onuID] eth 1 vlan [portavlan]
quit
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 1 multi-service user-vlan [portavlan] tag-transform translate inbound traffic-table index [profileName] outbound traffic-table index [profileName_2]
service-port desc [servicoPortaID] description "[nomeCliente]"
save
quit
```
