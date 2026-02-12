# Script Huawei – Slim Original Chamado

```bash
interface gpon-onu_1/4/3:9
name arch-cto-09-ruralnet-reginaldo
description arch-cto-09-ruralnet-reginaldo
sn-bind enable sn
tcont 1 profile a-upload-200m
gemport 1 unicast tcont 1 dir both
gemport 1 traffic-limit downstream a-download-400m
switchport mode hybrid vport 1
service-port 1 vport 1 user-vlan 301 vlan 301
pon-onu-mng gpon-onu_1/4/3:9
flow mode 1 tag-filter vid-filter untag-filter discard
flow 1 priority 0 vid 301
gemport 1 flow 1
switchport-bind switch_0/1 iphost 1
switchport-bind switch_0/1 veip 1
dhcp-ip ethuni eth_0/1 from-onu
dhcp-ip ethuni eth_0/2 from-onu
dhcp-ip ethuni eth_0/3 from-onu
dhcp-ip ethuni eth_0/4 from-onu 
```
