# Integração Datacom Telnet

Para utilização deve ser enviado aqui para atualização do servidor. 

## Novos recursos disponíveis: 
- **Busca de ONU ID diretamente da porta**: 
Desconsiderando os campos de "ONU ID INICIO" preenchidos la na porta e buscando o id disponível na OLT.

- **Busca de Service-port disponível na OLT**: 
Necessita mudar no script para o comando.

- **Ao desprovisionar uma onu**:
ONU ID e service-port serão removidos do campo no sistema. 

### Ajuste necessário no SCRIPT para o SERVICE-PORT

Anterior: 
```bash
service-port [codServicoONU] gpon [portaalias] onu [onuID] gem 1 match vlan vlan-id [portavlan] action vlan replace vlan-id [portavlan]
```

Nova: 
```bash
service-port new
gpon [portaalias] onu [onuID] gem 1 match vlan vlan-id [portavlan] action vlan replace vlan-id [portavlan]
commit comment DMOS_GPON_ATIVA_ONU_BRIDGE_10.4.1
```
