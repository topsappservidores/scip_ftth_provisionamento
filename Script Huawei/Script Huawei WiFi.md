# Script Huawei – Wi-Fi

```bash
[desprovisionar]
conf
interface gpon 0/[portaslotid]
ont add [portaid] sn-auth [serial] omci ont-lineprofile-id [portavlan] ont-srvprofile-id [portavlan] desc "[nomeCliente]"
ont ipconfig [portaid] [onuID] pppoe vlan [portavlan] priority 5 user-account username "[usuario]" password [senha]   --ppoe
ont internet-config [portaid] [onuID] ip-index 0
ont wan-config [portaid] [onuID] ip-index 0 profile-id 10
ont port native-vlan [portaid] [onuID] eth 1 vlan [portavlan] priority 0
ont port native-vlan [portaid] [onuID] eth 2 vlan [portavlan] priority 0
ont port native-vlan [portaid] [onuID] eth 3 vlan [portavlan] priority 0
ont port native-vlan [portaid] [onuID] eth 4 vlan [portavlan] priority 0
ont port route [portaid] [onuID] eth 1-4 enable
quit
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 5 multi-service user-vlan [portavlan] tag-transform translate
service-port desc [servicoPortaID] description "[nomeCliente]"
diagnose
telnet ont 0/[portaslotid]/[portaid] [onuID]

set ssid index 1 name [ssidname] visible 1 security WPA-WPA2-Personal password [ssidpassword] --wifi

set ssid index 5 name [ssidname]-5G visible 1 security WPA-WPA2-Personal password [ssidpassword]
```
