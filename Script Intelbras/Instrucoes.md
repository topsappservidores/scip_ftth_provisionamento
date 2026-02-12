# Instruções Intelbras

A OLT tem 2 processos para ativação do cliente

Inicialmente precisa provisionar e depois criar seu serviço.

## Visualizar ONU aguardando provisionamento:
```bash
onu show gpon <1-8>
```

## Configurando provisionamento:
```bash
onu set gpon <1-8> onu <1-128> id x meprof intelbras-modelo

onu set gpon <1-8> onu <1-128> serial-number ITBS12345678 meprof intelbras-modelo
```

### Modelos:
*   intelbras-110
*   intelbras-110g
*   intelbras-121w
*   intelbras-1420g
*   intelbras-default
*   intelbras-110b
*   intelbras-121ac
*   intelbras-142ng
*   intelbras-142nw
*   intelbras-r1

### Na versão mais atual:
*   intelbras-120ac
*   intelbras-1200r

## Configurando o serviço:

### Bridge:
```bash
bridge add gpon <1-8> onu <1-128> downlink vlan <120-127> tagged eth 1
```

### Router:
```bash
bridge add gpon <1-8> onu <1-128> downlink vlan <120-127> tagged router
```

## Comandos úteis

### Visualizar ONUs nas interfaces:
```bash
onu status gpon 1 
onu inventory gpon 1
```

### Deletar ONU:
```bash
onu delete gpon 1 onu 1
y
n
y

onu delete gpon 1 all
y
```

### VERIFICAR E LIMPAR ONUs INVALIDAS, OFFLINE OU DUPLICADAS
```bash
alarm show
onu find fsan 12345678

onu show gpon 1
```
