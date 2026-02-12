# Script Huawei – ONU Bridge

```bash
[desprovisionar]
conf
interface gpon 0/[portaslotid]
ont add [portaid] sn-auth [serial] omci ont-lineprofile-id [portavlan] ont-srvprofile-id [portavlan] desc "[nomeCliente]"
ont port native-vlan [portaid] [onuID] eth 1 vlan [portavlan] priority 0
quit
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 5 multi-service user-vlan [portavlan] tag-transform translate
service-port desc [servicoPortaID] description "[nomeCliente]"
interface gpon 0/[portaslotid]
ont reset [portaid] [onuID]
```
