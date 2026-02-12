# Script Huawei – Slim Bridge

```bash
[desprovisionar]
conf
interface gpon 0/[portaslotid]
ont add [portaslotid] sn-auth "[serial]" omci ont-lineprofile-id 1 ont-srvprofile-id 2 desc "[splitUsuario]"
ont port route 0 [onuID] eth 1 enable
quit

serv [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gem 1 multi-serv user-vlan [portavlan] tag trans
serv [servicoPortaID] inbound tra index 17 out tra index 18
```
