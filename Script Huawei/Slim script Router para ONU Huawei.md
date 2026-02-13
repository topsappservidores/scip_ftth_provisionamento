# Script Huawei – Slim Router

```bash
[desprovisionar]
# O comando abaixo entra no modo de configuração global da OLT.
conf

# Acessa a interface da placa GPON específica (Ex: gpon 0/1).
# [portaslotid]: Número do slot onde a placa está espetada.
interface gpon 0/[portaslotid]

## COMENTÁRIO ORIGINAL: Não é necessário informar o ID da ONU, pois o comando irá remover a configuração de todas as ONUs associadas à porta
# NOTA TÉCNICA: O comentário acima (do original) sugere remoção, mas os comandos abaixo CONFIGURAM a ONU.

# Ativa a porta Ethernet 1 (LAN) da ONU para que o roteador do cliente (ou PC) receba sinal.
# [portaid]: O número da porta PON (Ex: 14).
ont port route [portaid] eth 1 enable

# Configura a WAN da ONU (Discador PPPoE interno).
# Cria uma interface virtual (ip-index 0) com a VLAN e as credenciais do cliente.
# [onuID]: O ID da ONU na fibra (0-127).
# [portavlan]: A VLAN de serviço (Ex: 301).
# [usuario]/[senha]: Credenciais PPPoE.
ont ipconfig [portaid] [onuID] ip-index 0 pppoe vlan [portavlan] priority 0 user-account username "[usuario]" password "[senha]"

# Ativa o NAT e o Roteamento na interface WAN criada acima (ip-index 0).
# Sem isso, a ONU não navega, apenas conecta.
ont internet-config [portaid] [onuID] ip-index 0

# Vincula a configuração WAN ao "WAN Profile 0" da OLT.
# O profile 0 geralmente é o padrão que permite tráfego irrestrito ou base.
ont wan-config [portaid] [onuID] ip-index 0 profile-id 0

# Sai da interface GPON e volta para o modo (config).
quit

# Cria a "Service Port" (O túnel de tráfego dentro da OLT).
# Essa linha conecta a VLAN do cliente (user-vlan) até a VLAN de Uplink (vlan), permitindo a comunicação com o concentrador (Mikrotik).
# [servicoPortaID]: ID único da conexão na OLT (Ex: 1073).
# gemport 1: Canal de tráfego dentro da fibra.
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 1 multi-service user-vlan [portavlan] tag-transform translate inbound traffic-table index [profileName] outbound traffic-table index [profileName_2]

# Adiciona uma descrição à Service Port criada para facilitar a identificação futura (Ex: Nome do Cliente).
service-port desc [servicoPortaID] description "[nomeCliente]"

# Salva as alterações na memória flash da OLT para não perder se reiniciar.
save

# Encerra a conexão com a OLT.
quit
```
