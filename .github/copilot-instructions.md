# Orientações para Agentes de IA - Provisionamento FTTH

Este repositório é uma base de conhecimento centralizada para scripts de provisionamento de equipamentos de rede Fiber to the Home (FTTH), como OLTs (Optical Line Terminals) e ONUs/ONTs (Optical Network Units/Terminals).

## Visão Geral da Arquitetura

O projeto não contém código-fonte tradicional (como Python, Java, etc.), mas sim uma coleção de arquivos de texto (`.txt`, `.md`) que contêm sequências de comandos para configuração de equipamentos de rede.

A estrutura do projeto é organizada por fabricante de equipamento. Cada diretório principal representa um fabricante específico.

- **Estrutura de Diretórios**: Os scripts são agrupados em diretórios nomeados de acordo com o fabricante do equipamento (por exemplo, `Script FiberHome/`, `Script Huawei/`, `Script ZTE/`).
- **Conteúdo dos Arquivos**: Os arquivos contêm comandos de configuração para serem executados em interfaces de linha de comando (CLI), como Telnet ou TL1.
- **Convenção de Nomenclatura**: Os nomes dos arquivos são descritivos e indicam a função do script. Padrões comuns incluem:
    - `ONU BRIDGE.txt`: Configura uma ONU em modo Bridge.
    - `ONU ROUTER.txt`: Configura uma ONU em modo Router.
    - `WIFI.txt`: Inclui comandos para configuração de Wi-Fi.
    - `VEIP.txt`: Scripts relacionados à configuração de serviços VEIP (Virtual Ethernet Interface Point).

## Fluxos de Trabalho Essenciais

O fluxo de trabalho principal neste repositório é a consulta e utilização dos scripts de configuração.

1.  **Localizar o Script**: Navegue até o diretório do fabricante do equipamento a ser provisionado (ex: `Script Nokia/`).
2.  **Selecionar o Cenário**: Encontre o arquivo que corresponde ao cenário de configuração desejado (ex: `PROVISIONAR COM WIFI.txt` para configurar uma ONU Nokia com Wi-Fi).
3.  **Aplicar a Configuração**: Copie o conteúdo do script e execute-o na interface de gerenciamento do equipamento correspondente.

## Pontos Importantes

- **Não há compilação ou build**: Os arquivos são para uso direto (copiar e colar).
- **Contexto é chave**: O nome do arquivo e a estrutura de diretórios fornecem todo o contexto necessário para entender a finalidade de um script.
- **Atualizações**: Ao adicionar um novo script, siga a estrutura de pastas existente e use um nome de arquivo claro e descritivo.
