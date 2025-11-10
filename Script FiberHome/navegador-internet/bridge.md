## Configuração de ONU em modo BRIDGE (FiberHome)

Este documento consolida os comandos e exemplos para colocar ONUs FiberHome em modo bridge a partir da OLT (via CLI), por telnet ou via TL1. Use os exemplos abaixo como template — substitua os campos entre colchetes pelos valores reais da sua rede.

### Pré-requisitos

- Acesso administrativo à OLT (CLI / Telnet / TL1).
- Identificação do slot, PON e ONU (por ex.: slot=16, pon=15, onu=2) ou MAC/serial da ONU.
- VLANs de serviço (S-VLAN / C-VLAN) definidas pela operadora.

---

### 1) Exemplo (CLI OLT) — GPON / EPON

Comandos em modo administrativo da OLT para adicionar porta/serviço e aplicar VLANs (exemplo genérico):

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# add gepon slot 16 pon 15 onu 2 port 1 service number 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv num 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv 1 vlan_m tag 0 33024 3010
Admin\onu\lan# apply onu 16 15 2 vlan
```

Observações:

- `slot`, `pon`, `onu` e `port` devem ser ajustados conforme seu inventário.
- `vlan_m tag 0 33024 3010` é um exemplo onde `33024` e `3010` representam IDs de VLAN usadas pela operadora (substitua pelos valores corretos).

---

### 2) Exemplo (Telnet / CLI alternativo) — FiberHome (script telnet)

Comandos usados em muitos scripts de telnet para FiberHome (exemplo com placeholders):

```
cd gpononu
set whitelist phy_addr address [serial] password null action add slot [portaslotid] link [portaid] onu [onuID] type 5506-01-A1
cd epononu
cd qinq
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 service number 1
set epon slot [portaslotid] pon [portaid] onu [onuID] port 1 service 1 vlan_mode tag 0 33024 [portavlan]
apply onu [portaslotid] [portaid] [onuID] vlan
```

Substitua:

- `[serial]` — MAC/serial da ONU (usado em whitelist).
- `[portaslotid]` — número do slot da OLT.
- `[portaid]` — número do PON na OLT.
- `[onuID]` — ID local da ONU (por exemplo, 1, 2, 3).
- `[portavlan]` — VLAN do assinante (C-VLAN) fornecida.

---

### 3) Exemplo (TL1) — mensagens TL1 usadas por FiberHome

Exemplo de comandos TL1 (template extraído dos scripts):

```
ADD-ONU::OLTID=[nameolt],PONID=NA-NA-[portaalias]:CTAG::AUTHTYPE=MAC,ONUTYPE=AN5506-01-A1,NAME=[usuario],ONUID=[serial];

CFG-LANPORTVLAN::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial],ONUPORT=NA-NA-NA-1:CTAG::CVLAN=[portavlan],CCOS=0;

CFG-WEBADMINISTRATOR::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial]:CTAG::WEBUSERNAME=[admwebuser],WEBPASSWORD=[admwebpass];

RESET-ONU::OLTID=[nameolt],PONID=NA-NA-[portaalias],ONUIDTYPE=MAC,ONUID=[serial]:CTAG::;
```

Campos importantes:

- `OLTID` — identificador da OLT.
- `PONID` / `portaalias` — alias do PON (depende do mapeamento usado no OSS).
- `ONUID` — serial (ou MAC) da ONU.
- `CVLAN` — VLAN do assinante.

---

### 4) Exemplo completo (valores fictícios)

Supondo: slot=16, pon=15, onu=2, vlan assinante=3010, s-vlan=33024, serial=AA:BB:CC:DD:EE:FF

CLI OLT:

```
add gepon slot 16 pon 15 onu 2 port 1 service number 1
set ep sl 16 p 15 o 2 p 1 serv num 1
set ep sl 16 p 15 o 2 p 1 serv 1 vlan_m tag 0 33024 3010
apply onu 16 15 2 vlan
```

Telnet (script):

```
set whitelist phy_addr address AA:BB:CC:DD:EE:FF password null action add slot 16 link 15 onu 2 type 5506-01-A1
set epon slot 16 pon 15 onu 2 port 1 service number 1
set epon slot 16 pon 15 onu 2 port 1 service 1 vlan_mode tag 0 33024 3010
apply onu 16 15 2 vlan
```

TL1 (template):

```
ADD-ONU::OLTID=OLT01,PONID=NA-NA-pon15:CTAG::AUTHTYPE=MAC,ONUTYPE=AN5506-01-A1,NAME=clienteONUs,ONUID=AA:BB:CC:DD:EE:FF;
CFG-LANPORTVLAN::OLTID=OLT01,PONID=NA-NA-pon15,ONUIDTYPE=MAC,ONUID=AA:BB:CC:DD:EE:FF,ONUPORT=NA-NA-NA-1:CTAG::CVLAN=3010,CCOS=0;
RESET-ONU::OLTID=OLT01,PONID=NA-NA-pon15,ONUIDTYPE=MAC,ONUID=AA:BB:CC:DD:EE:FF:CTAG::;
```

---

### Notas e recomendações

- Sempre faça um backup da configuração da OLT antes de aplicar alterações em produção.
- Teste em um ambiente controlado ou em horário de manutenção quando possível.
- Verifique se a VLAN e parâmetros de QoS estão de acordo com o perfil do cliente.
- Alguns modelos usam variações de comandos (AN5506-01-A1, AN5506-04, etc.); adapte `type`/`ONUTYPE` conforme o modelo.

---

Autor: equipe de provisionamento
Última atualização: <!-- data automática -->

## CONFIGURAÇÃO ONU EM BRIDGE

```
Admin# cd onu
Admin\onu# cd lan
Admin\onu\lan# add gepon slot 16 pon 15 onu 2 port 1 service number 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv num 1
Admin\onu\lan# set ep sl 16 p 15 o 2 p 1 serv 1 vlan_m tag 0 33024 3010
Admin\onu\lan# apply onu 16 15 2 vlan
```
