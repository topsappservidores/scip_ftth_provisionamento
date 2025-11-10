## CONFIGURAÇÃO ONU EM BRIDGE

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# add gepon slot 16 pon 15 onu 2 port 1 service number 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv num 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv 1 vlan_m tag 0 33024 3010
Admin\onu\lan# apply onu 16 15 2 vlan
```

## Verifica onde esta a pon do cliente

cd onu
show unauthlist slot [portaslotid] pon [ponid]
show discovery slot all pon all

## Verifica o próximo ID do cliente

cd onu
show onu_ver slot [portasloid] pon [ponid]

## Adiciona da whitelist

set whitelist phy_addr address ITBS0a772e9c password null action add slot [portaslotid] pon [ponid] onu [onuID] type [onutype]

## Configuração em bridge

cd onu
cd lan
add gepon slot [ponslotid] pon [ponID] onu [onuID] port 1 service number 1
set ep sl [portaslotid] p [ponID] o [onuID] p 1 serv num 1
set ep sl [portslotid] p [ponID] o [onuID] p 1 serv 1 vlan_m tag 0 33024 3010
apply onu [portslotid] [ponID] [onuID] vlan
