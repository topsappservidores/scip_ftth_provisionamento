## CONFIGURAÇÃO ONU EM ROUTER

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# set wancfg slot X Y W index 1 mode internet type route [valor da VLAN] [valor do COS] nat enable
qos enable dsp pppoe proxy disable [Usuario] [Senha] auto active enable entries 1 fe1
Admin\onu\lan# apply wancfg slot X Y W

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

cd onu
cd lan
set wancfg slot [ponid] [portaslotid] [portaid] index 1 mode internet type route [portavlan] 0 nat enable
qos disable dsp pppoe proxy disable [usuario] [senha] null auto active enable entries 6 fe1 fe2 fe3 fe5 ssid1 ssid5
set wancfg sl [ponid] [portaslotid] [portaid] ind 1 ip-stack-mode both ipv6-src-type slaac prefix-src-type delegate
apply wancfg slot [ponid] [portaslotid] [portaid]
