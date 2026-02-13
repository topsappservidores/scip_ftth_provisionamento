# Script Think – Slim Router

```bash
# 1. Entrar no modo de configuração global da OLT
conf

# 2. Acessar a interface GPON específica (Placa/Slot)
# Exemplo: gpon 0/1
interface gpon 0/[portaslotid]

# 3. Adicionar a ONU fisicamente na porta PON
# [portaid]: Porta PON (0 a 15)
# [onuID]: ID lógico da ONU (Deve ser único, de 0 a 127)
# sn-auth: Serial da ONU para autenticação
# lineprofile-id 1: Perfil de linha (T-CONT/Gemport padrão)
# srvprofile-id 2: Perfil de serviço (Habilita capacidades de Roteamento/WiFi)
ont add [portaid] [onuID] sn-auth "[serial]" omci ont-lineprofile-id 1 ont-srvprofile-id 2 desc "[nomeCliente]"

# 4. Configurar a WAN da ONU (Discador PPPoE Interno)
# Cria a WAN Index 0, define como PPPoE e insere Usuario/Senha
# A VLAN aqui é a VLAN que o provedor usa para autenticação (Ex: 301, 300...)
ont ipconfig [portaid] [onuID] ip-index 0 pppoe vlan [portavlan] priority 0 user-account username "[usuario]" password "[senha]"

# 5. Vincular a WAN ao serviço de Internet
# Habilita o serviço de dados na WAN Index 0 criada acima
ont internet-config [portaid] [onuID] ip-index 0

# 6. Configurar o perfil de NAT da WAN
# profile-id 0: Geralmente é o perfil padrão de NAT (Network Address Translation)
ont wan-config [portaid] [onuID] ip-index 0 profile-id 0

# 7. Habilitar Roteamento na porta LAN (ETH 1)
# "enable": Diz para a porta LAN agir como Gateway, não como Bridge
ont port route [portaid] [onuID] eth 1 enable

# 8. Definir VLAN Nativa da porta LAN
# Garante que o tráfego interno seja tratado corretamente pela CPU da ONU
ont port native-vlan [portaid] [onuID] eth 1 vlan [portavlan]

# 9. Sair da interface GPON para configurar a Service-Port globalmente
quit

# 10. Criar o Fluxo de Tráfego (Service Port)
# [servicoPortaID]: ID único do fluxo na OLT (Service-Port Index)
# gemport 1: Deve casar com o Line Profile 1
# traffic-table: Define a velocidade (Plano do cliente).
# Index 17 (Upload) e 18 (Download) devem existir previamente na OLT.
service-port [servicoPortaID] vlan [portavlan] gpon 0/[portaslotid]/[portaid] ont [onuID] gemport 1 multi-service user-vlan [portavlan] tag-transform translate inbound traffic-table index [profileName] outbound traffic-table index [profileName_2]

# 11. Adicionar descrição ao fluxo para identificação visual
service-port desc [servicoPortaID] description "[nomeCliente]"

# 12. Salvar as configurações na memória Flash da OLT
save

# 13. Sair do sistema
quit
```
