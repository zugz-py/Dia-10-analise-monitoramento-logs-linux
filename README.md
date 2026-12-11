# Dia 10 — Análise e monitoramento de logs no Linux

## Objetivo

Aprender a analisar, filtrar e monitorar logs utilizando o terminal Linux, simulando atividades da rotina de um analista SOC.

## Ambiente utilizado

- Ubuntu Server
- VirtualBox
- PuTTY
- SSH
- Arquivo de autenticação simulado (auth.log)

## GREP — Filtragem de informações

| Comando | Função |
|---|---|
| `grep` | Pesquisar palavras e padrões |
| `grep -i` | Ignorar maiúsculas e minúsculas |
| `grep -c` | Contar linhas correspondentes |
| `grep -n` | Mostrar números das linhas |
| `grep -v` | Exibir linhas que não correspondem ao padrão |
| `grep -F` | Pesquisar texto literal |
| `grep -ic` | Contar linhas ignorando maiúsculas e minúsculas |
| `grep -in` | Pesquisar e mostrar números das linhas |
| `grep -cv` | Contar linhas que não correspondem ao padrão |
| `grep -vn` | Inverter a pesquisa e mostrar números das linhas |

## FIND — Localização de arquivos

| Comando ou opção | Função |
|---|---|
| `find` | Localizar arquivos e diretórios |
| `-type f` | Localizar arquivos comuns |
| `-type d` | Localizar diretórios |
| `-name` | Pesquisar pelo nome |
| `-iname` | Pesquisar ignorando maiúsculas e minúsculas |
| `-size 0c` | Localizar arquivos vazios |
| `-size +1M` | Localizar arquivos maiores que 1 MiB |
| `-mtime 0` | Localizar arquivos modificados nas últimas 24 horas |
| `-mtime -7` | Localizar arquivos modificados nos últimos sete dias |
| `-mtime +7` | Localizar arquivos modificados há pelo menos oito dias |

## LESS — Leitura de arquivos

| Comando ou tecla | Função |
|---|---|
| `less` | Visualizar arquivos de forma interativa |
| `/` | Pesquisar informações |
| `n` | Próximo resultado |
| `N` | Resultado anterior |
| `g` | Ir ao início do arquivo |
| `G` | Ir ao final do arquivo |
| `q` | Sair do visualizador |

## HEAD e TAIL

| Comando | Função |
|---|---|
| `head` | Visualizar as primeiras dez linhas |
| `head -n 5` | Visualizar as cinco primeiras linhas |
| `tail` | Visualizar as últimas dez linhas |
| `tail -n 3` | Visualizar as três últimas linhas |
| `tail -f` | Acompanhar novos registros em tempo real |
| `Ctrl + C` | Encerrar o monitoramento |

## Laboratório prático

Criei um arquivo chamado auth.log dentro do diretório de logs do meu laboratório SOC.

Nesse arquivo, simulei eventos de autenticação bem-sucedida e malsucedida.

### Registros simulados

```text
Dec 10 10:15:20 Failed password for admin from 192.168.1.50
Dec 10 10:18:30 Accepted password for carlos from 192.168.1.20
Dec 10 15:25:10 Failed password for root from 192.168.1.80
```

### Identificação de falhas de autenticação

```bash
grep "Failed" logs/auth.log
```

### Identificação de autenticações bem-sucedidas

```bash
grep "Accepted" logs/auth.log
```

### Contagem de falhas

```bash
grep -c "Failed" logs/auth.log
```

### Pesquisa de um endereço IP

```bash
grep -F "192.168.1.50" logs/auth.log
```

### Localização de arquivos de log

```bash
find . -type f -name "*.log"
```

### Localização por data de modificação

```bash
find ./logs -type f -mtime -7 -name "*.log"
```

## Monitoramento em tempo real

Utilizei duas sessões simultâneas do PuTTY.

Na primeira sessão, executei:

```bash
tail -f logs/auth.log
```

Na segunda sessão, acrescentei um novo evento de autenticação ao arquivo.

Consegui visualizar o novo registro aparecendo automaticamente na primeira sessão, sem precisar executar novamente o comando.

Essa foi uma das atividades mais interessantes do laboratório, pois consegui observar na prática como funciona o acompanhamento contínuo de logs.

## Dificuldades encontradas

Durante os exercícios, tive dificuldade para combinar algumas opções do grep e do find, principalmente ao utilizar filtros por tamanho, data de modificação e extensão.

Realizei 40 missões de treinamento e um simulado final para reforçar esses conhecimentos.

## O que aprendi

- Identificar falhas de autenticação.
- Diferenciar acessos bem-sucedidos e malsucedidos.
- Pesquisar endereços IP em arquivos de log.
- Localizar arquivos utilizando diferentes critérios.
- Combinar opções de comandos Linux.
- Monitorar novos eventos em tempo real.

Consegui entender melhor como os logs podem auxiliar na identificação e investigação de atividades suspeitas.

