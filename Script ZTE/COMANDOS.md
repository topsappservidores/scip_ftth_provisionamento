# 📑 Documentação de Comandos `show`

Esta lista contém os comandos de visualização e diagnóstico para sistemas de rede, organizados por funcionalidades.

---

## 📂 Administração e Sistema

| Comando              | Descrição                                           |
|----------------------|---------------------------------------------------|
| show running-config  | Mostrar configuração operacional atual.            |
| show startup-config  | Mostrar configuração de inicialização.             |
| show this            | Mostrar configuração do modo atual.                |
| show configuration   | Mostrar informações de configuração.               |
| show version         | (Subentendido em show software) Mostrar informações de software do sistema. |
| show clock           | Mostrar o relógio atual do sistema.                |
| show hostname        | Mostrar o nome da rede do sistema.                 |
| show history         | Mostrar o histórico de comandos da sessão.         |
| show terminal        | Mostrar parâmetros de configuração do terminal.    |
| show privilege       | Mostrar nível de privilégio atual.                 |
| show system          | Mostrar modo de switch para ZTP.                   |
| show filesystem      | Mostrar sistema de arquivos do dispositivo operável.|

---

## 🛡️ Segurança e AAA

| Comando                        | Descrição                                      |
|--------------------------------|------------------------------------------------|
| show aaa-accounting-template   | Configuração do modelo de contabilidade AAA.   |
| show aaa-authentication-template | Configuração do modelo de autenticação AAA. |
| show aaa-authorization-template | Configuração do modelo de autorização AAA.   |
| show radius-server             | Informações do servidor RADIUS.                |
| show tacacs-server             | Configuração do servidor TACACS+.              |
| show local-user                | Informações do usuário local.                  |
| show username                  | Informações sobre usuários registrados.        |
| show access-list               | Informações para lista de acesso (ACL).        |
| show ipv4-access-lists         | Listas de acesso IPv4.                         |
| show ipv6-access-lists         | Listas de acesso IPv6.                         |
| show login                     | Configuração de defesa contra ataque.          |
| show strong-password-info      | Parâmetros de configuração de senha forte.     |

---

## 🔌 Hardware e Inventário

| Comando             | Descrição                                      |
|---------------------|-----------------------------------------------|
| show card           | Informações do cartão (boards).               |
| show backboard      | Informações da tabela/chassi.                 |
| show device         | Informações do dispositivo.                   |
| show equipment      | Informações do equipamento.                   |
| show fan            | Informações das ventoinhas.                   |
| show power          | Informações de energia.                       |
| show processor      | Informações do processador.                   |
| show temperature    | Informações detalhadas de temperatura.        |
| show battery        | Status da bateria.                            |
| show hardware-state | Resultados de autoverificação de hardware.    |

---

## 🌐 Interfaces e Rede (L2/L3)

| Comando        | Descrição                                           |
|----------------|---------------------------------------------------|
| show interface | Exibir propriedades e estatísticas da interface.   |
| show ip        | Informações de IP.                                |
| show ipv6      | Informações IPv6.                                 |
| show vlan      | Status da VLAN.                                   |
| show arp       | Tabela ARP (IP para MAC).                         |
| show mac       | Informações do endereço MAC.                      |
| show route-map | Informações do mapa de rotas.                     |
| show bgp       | Informações do protocolo BGP.                     |
| show isis      | Informações de roteamento IS-IS.                  |
| show ospf      | (Geralmente sob show ip protocol) Informações de roteamento. |
| show lacp      | Informações do protocolo LACP.                    |
| show lldp      | Informações do protocolo LLDP.                    |

---

## 🚀 Tecnologia PON (GPON/EPON/NGPON)

| Comando          | Descrição                                      |
|------------------|-----------------------------------------------|
| show gpon        | Informações gerais GPON.                      |
| show epon        | Configuração do EPON.                         |
| show ngpon       | Informações NGPON.                            |
| show onu-type    | Modelo e tipo de ONU.                         |
| show service-port| Configuração da porta de serviço.              |
| show pon-alarm   | Alarmes específicos de redes PON.              |
| show protection  | Informações de proteção PON.                   |

---

## 🔦 Óptico e Transmissão

| Comando                        | Descrição                                      |
|--------------------------------|------------------------------------------------|
| show optical-module-info       | Dados do módulo óptico da porta (SFP/XFP).     |
| show optical-module-light-status | Status da luz (Potência TX/RX).              |
| show optical-module-alarm-ctrl | Controle de alarme do módulo óptico.           |
| show wave-channel-information  | Informações do canal de onda WDM-PON.          |

---

## 📈 Monitoramento e Diagnóstico

| Comando                 | Descrição                                      |
|--------------------------|-----------------------------------------------|
| show logging             | Informações de registro (logs).               |
| show alarm               | Informações de alarme ativos.                 |
| show debug               | Estado das opções de depuração.               |
| show statistics          | Estatísticas gerais.                          |
| show ping                | Informações de testes de conectividade.       |
| show tech-support        | Informações completas para suporte técnico.   |
| show cpu-load-threshold  | Limite de uso da CPU.                         |
| show memory-threshold    | Limite de uso da memória.                     |

---

## 🛠️ Protocolos de Serviço e Túneis

| Comando             | Descrição                                      |
|---------------------|-----------------------------------------------|
| show mpls           | Informações do protocolo MPLS.                |
| show l2vpn / l3vpn  | Informações de VPN camadas 2 e 3.             |
| show pwe3           | Informações de PWE3.                          |
| show pppoe          | Comandos e status PPPoE.                      |
| show igmp           | Informações globais do IGMP (Multicast).      |
| show qos            | Informações de Qualidade de Serviço.          |
