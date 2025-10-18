# Configuração para provisionamento Bridge

```bash
configure terminal 
interface gpon 0/[portaid]
onu add [onuID] profile default sn [serial]
onu [onuID] desc [usuario]
onu [onuID] tcont 1 name tcont1 dba default1
onu [onuID] gemport 1 tcont 1 gemport_name default
onu [onuID] gemport 1 traffic-limit  downstream default
onu [onuID] service ser_1 gemport 1 vlan [portavlan] --- Essa linha esta com probleas
onu [onuID] service-port [portavlan] gemport 1 uservlan [portavlan] vlan [portavlan]
onu [onuID] portvlan eth 1 mode tag vlan [portavlan]
write
exit
```

# Exemplo de provisionamento

```bash
onu add 1 profile default sn SU10b2004196 ok
onu 1 desc weder.cotrim ok
onu 1 tcont 1 name tcont1 dba default1 ok
onu 1 gemport 1 tcont 1 gemport_name gemport portid 146 ok
onu 1 gemport 1 traffic-limit downstream default ok
onu 1 service ser_1 gemport 1 vlan 108 ok
onu 1 service-port 108 gemport 1 uservlan 108 vlan 108 new_cos 0 ok
onu 1 portvlan eth 1 mode tag vlan 108 ok
```

> Utiliza o “?” para informações dos comandos