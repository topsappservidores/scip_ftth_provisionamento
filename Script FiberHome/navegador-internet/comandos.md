## COMANDO INICIAL - DESATIVAR PAGINAÇÃO

### IMPORTANTE: Execute este comando primeiro para desativar a paginação e visualizar saídas completas

```
User> terminal length 0
```

## PASSO 1 - DESCOBRIR QUAL SLOT/PON A NOVA ONU FOI ADICIONADA

Acesse o contexto de ONU e busque ONUs não autorizadas:

```
Admin# cd onu
Admin\onu# show unauthlist slot 15 pon 1
Admin\onu# show discovery slot all pon all
```

## PASSO 2 - VERIFICAR QUAL O PRÓXIMO ID DISPONÍVEL

ID (NÚMERO DA ONU) é de 1-128 por PON. Para verificar o próximo número disponível:

```
Admin# cd onu
Admin\onu# show onu_ver slot 16 pon 15
```

## PASSO 3 - Adicionar onu na whitelist

```
Admin\onu# set whitelist phy_addr address ITBS0a772e9c password null action add slot 16 pon 15 onu 2 type HG260
```

## CONFIGURAÇÃO ONU EM BRIDGE

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# add gepon slot 16 pon 15 onu 2 port 1 service number 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv num 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv 1 vlan_m tag 0 33024 3010
Admin\onu\lan# apply onu 16 15 2 vlan
```

## CONFIGURAÇÃO ONU EM ROUTER

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# set wancfg slot X Y W index 1 mode internet type route [valor da VLAN] [valor do COS] nat enable
qos enable dsp pppoe proxy disable [Usuario] [Senha] auto active enable entries 1 fe1
Admin\onu\lan# apply wancfg slot X Y W
```

## COMANDOS DE VERIFICAÇÃO ÚTEIS

### Verificar quantas onus tem em cada slot e pon

```
Admin\onu# show onu auth-and-online statistics level port
```

### Verificar ONUs autorizadas em PON específica

```
Admin\onu# show authorization slot 16 pon 15
```

### Verificar MAC de uma PON específica ou ONU

```
Admin# show mac-address port 1/16/15
Admin# show mac-address port 1/16/15 onu 5
```

### Verificar MAC em uma VLAN específica

```
Admin# show mac-address vlan xxxx
```

### Localizar MAC de uma ONU na OLT

```
show mac_find onu mac_address xxxxxxxxxxxx
```

### Verificar MAC chegando na porta LAN da OLT

```
show mac_list slot 3 pon 1 onu 2 port 1
```

### Verificar MACs em determinada placa PON

```
show mac-address card 0/1
```

### Verificar informações da porta LAN da ONU

```
show feport_status slot 3 pon 1 onu 2
```

### Verificar quais ONUs estão online na PON

```
show online slot 1 pon 1
```

### Verificar tempo de uptime da ONU

```
show onu_time slot 16 pon 15 onu 2
```

### Visualizar última data/hora de on/off da ONU

```
show onu_last_on_and_off_time slot 1 pon 1 onu 4
```

### Visualizar configurações de gerenciamento local

```
show onu_local_manage_config slot 16 pon 15 onu 4
```

### Visualizar estado active/disable da ONU

```
show onu_state slot 1 pon 1 onulist 1,2,3,4,5
```

### Informações de modelo/hardware/marca

```
show onu_vendor_and_equipment_info slot 16 pon 15
```

### Informações detalhadas de software/hardware

```
show onu_ver slot 1 pon 1
```

### Informações ópticas da ONU

```
show optic_module slot 1 pon 1 onu 3
```

### Quantidade de ONUs autorizadas e status

```
show system onusum authed_and_online
```

### Visualizar tipos de porta/energy saving

```
show energy_saving_cfg slot 16 pon 15 onu 7
```

## DESAUTORIZAR ONU

### Para GEPON

```
Admin\onu# set whitelist phy_addr address ITBS0a3112a6 password null action delete slot 15 pon 1 onu 6 type HG260
Admin\onu# set unauthorization slot 16 pon 15 onu 6
```

### Para EPON

```
set epon slot <1-18> pon <1-8> sequence <onulist> unauthorized
```
