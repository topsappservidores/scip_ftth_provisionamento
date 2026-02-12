# Base de Scripts para Provisionamento FTTH

Este repositório serve como uma base centralizada de scripts para provisionamento de diferentes modelos de OLTs e ONUs. Ele foi projetado para facilitar o trabalho de técnicos e engenheiros ao configurar equipamentos de redes FTTH (Fiber to the Home).

## Modelos de OLT disponíveis

Os scripts estão organizados por fabricante e modelo. Atualmente, suportamos os seguintes fabricantes:

- **Cianet**
- **Datacom**
- **Digistar**
- **FiberHome**
- **Huawei**
- **Intelbras**
- **Nokia**
- **Parks**
- **V-SOL**
- **TP-Link**
- **ZTE**

Cada pasta contém scripts específicos para diferentes cenários, como configuração de ONUs em modo bridge, router, ou com suporte a Wi-Fi.

## Como usar

1. Clone este repositório para sua máquina local:

   ```bash
   git clone https://github.com/topsappservidores/scip_ftth_provisionamento.git
   ```

2. Navegue até a pasta do fabricante e modelo desejado.

3. Siga as instruções contidas nos arquivos de script para aplicar as configurações necessárias.

## Contribuindo

Contribuições são bem-vindas! Se você deseja adicionar novos scripts ou melhorar os existentes, siga estas etapas:

1. Faça um fork deste repositório.
2. Crie uma nova branch para suas alterações:
   ```bash
   git checkout -b minha-nova-feature
   ```
3. Envie suas alterações e abra um Pull Request.

## Melhorias

Sempre que possível adicionar um arquivos de referência com os comandos que a OLT suporta, assim como onde os script fora utilizandos. Qual o cenário?

Sempre que for possível informar o modelo da OLT, versão do firmware e o que o scrip realiza

## Como o sistema processa os Scripts

1. O sistema TopSapp se conecta a OLT com os dados de autenticação disponíveis, já cadastrados, abrindo um shell no equipamento

2. Processa os scripts, os scrips tem alguma váriavies que são substituidas pelo dados do cadastro do cliente e dados FTTH

3. Execução: O sistema se conecta na OLT e executa os comandos já processados.

> Caso tudo ocora bem o termianl do cliente será provisionado no equipamento

## Como efetuar Debug dos Scripts

Os scripts são todos os comandos para que uma ONU seja listada na OLT e possa se comunicar, há diversas maneira de realizar o proceso, o que pode ser um problema devido nem o cliente saber, como a sua rede funciona.

Um passo importante é verificar as configurações que estão sendo utilizada no momento.

Todos os concentradores e OLT trabalham com as configurações em execução e armazenada e estão em execução, geralmente o cliente configura a mesma ou seu técnico seja um consultor ou tercerizado.

Com as configurações em execução é possível ter uma noção de como os cliente trabalha em sua rede.

Um segundo passo é buscar a documentação do equipamento do cliente, pesquisar para X equipamento como provionalo, pode lhe dar noçãoes de comandos básicos a serem utilizados

O terceiro passo é ter um scrip já em funcionamento do cliente, dessa maneira é possível identificar o funcionamento da rede do cliente e realiar ajustes do mesmo

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo LICENSE para mais detalhes.

## TopSapp Gestão de provedores
