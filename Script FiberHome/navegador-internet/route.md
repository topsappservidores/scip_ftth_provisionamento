## CONFIGURAÇÃO ONU EM ROUTER

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# set wancfg slot X Y W index 1 mode internet type route [valor da VLAN] [valor do COS] nat enable
qos enable dsp pppoe proxy disable [Usuario] [Senha] auto active enable entries 1 fe1
Admin\onu\lan# apply wancfg slot X Y W
```
