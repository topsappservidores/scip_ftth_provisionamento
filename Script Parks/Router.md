# Script Parks – Router

```bash
gpon enable-all-onus
configure terminal 
!
interface gpon[portaalias]
onu add serial-number [serial]
!
end
configure terminal
!
interface gpon[portaalias]
onu [serial] alias [splitUsuario]
onu [serial] flow-profile router_pppoe_vlan[portavlan]_pon[alias]
onu [serial] iphost 1 pppoe auth auto
onu [serial] iphost 1 pppoe contrigger alwayson idletimer 0
onu [serial] iphost 1 pppoe nat disable
onu [serial] iphost 1 pppoe username [splitUsuario] password [senha]
onu [serial] vlan-translation-profile _[portavlan] iphost 1

!
!
end







configure terminal
interface gpon1/[portaid]
onu [serial] flow-profile PON1.[portaid]_VLAN[portavlan]_ROUTER
onu [serial] alias [splitUsuario]
end
copy r s
conf t
interface gpon1/[portaid]
onu [serial] flow-profile PON1.[portaid]_VLAN[portavlan]_ROUTER_PPPOE
onu [serial] iphost 1 pppoe username [usuario] password [senha]
exit
```
