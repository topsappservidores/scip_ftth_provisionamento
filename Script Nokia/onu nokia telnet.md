# Configuração ONU Nokia Telnet

Comandos para configurar interface, QoS e VLAN em equipamentos Nokia via CLI.

```bash
configure equipment ont interface 1/1/[portaslotid]/[portaid]/[onuID] sw-ver-pland disabled desc1 [splitUsuario] sernum [serial] optics-hist enable
admin-state up
configure equipment ont slot 1/1/[portaslotid]/[portaid]/[onuID]/1 planned-card-type ethernet plndnumdataports 1 plndnumvoiceports 0 admin-state up
configure interface port uni:1/1/[portaslotid]/[portaid]/[onuID]/1/1 admin-up
configure qos interface 1/1/[portaslotid]/[portaid]/[onuID]/1/1 upstream-queue 0 bandwidth-profile name:HSI_1G_UP
configure bridge port 1/1/[portaslotid]/[portaid]/[onuID]/1/1 max-unicast-mac 100 max-committed-mac 1
configure bridge port 1/1/[portaslotid]/[portaid]/[onuID]/1/1 vlan-id [vlanID] tag single-tagged
configure bridge port 1/1/[portaslotid]/[portaid]/[onuID]/1/1 pvid [vlanID]
```