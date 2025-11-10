config
interface gpon [portaalias]
no shutdown
onu [onuID]
name [usuario]
serial-number [serial]
service-profile BRIDGE
line-profile BRIDGE
ethernet 1
native vlan vlan-id 1000
exit
exit
service-port new
gpon [portaalias] onu [onuID] gem 2 match vlan vlan-id 1000 action vlan replace vlan-id 1000
commit comment DMOS_GPON_ATIVA_ONU_BRIDGE_10.4.1
commit
exit