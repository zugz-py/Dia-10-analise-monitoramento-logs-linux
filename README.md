
# Dia 10 — Análise e monitoramento de logs no Linux

## Objetivo

Desenvolver habilidades práticas de análise,
filtragem e monitoramento de logs de autenticação,
aplicadas à rotina de um Analista SOC Júnior.

## Ambiente de laboratório

- Ubuntu Server
- VirtualBox
- PuTTY e SSH
- Arquivo de logs fictícios: logs/auth.log

## Comandos estudados

### GREP — Filtragem de informações

| Comando | Função |
|---|---|
| `grep` | Pesquisar palavras e padrões |
| `grep -i` | Ignorar maiúsculas e minúsculas |
| `grep -c` | Contar linhas correspondentes |
| `grep -n` | Mostrar números das linhas |
| `grep -v` | Inverter a pesquisa |
| `grep -F` | Pesquisar texto literal |
| `grep -ic` | Contar linhas ignorando maiúsculas e minúsculas |
| `grep -in` | Pesquisar e mostrar números das linhas |
| `grep -vn` | Inverter a pesquisa e mostrar números das linhas |

### FIND — Localização de arquivos

| Comando | Função |
|---|---|
| `find` | Localizar arquivos e diretórios |
| `-type f` | Localizar arquivos comuns |
| `-type d` | Localizar diretórios |
| `-name` | Pesquisar pelo nome |
| `-iname` | Ignorar maiúsculas e minúsculas |
| `-size 0c` | Localizar arquivos vazios |
| `-size +1M` | Localizar arquivos maiores que 1 MiB |
| `-mtime 0` | Localizar arquivos modificados nas últimas 24 horas |
| `-mtime -7` | Localizar arquivos modificados nos últimos sete dias |

### LESS — Visualização de logs

| Comando ou tecla | Função |
|---|---|
| `less` | Visualizar arquivos de forma interativa |
| `/` | Pesquisar palavras |
| `n` | Próximo resultado |
| `N` | Resultado anterior |
| `g` | Ir ao início do arquivo |
| `G` | Ir ao final do arquivo |
| `q` | Sair do visualizador |

### HEAD e TAIL

| Comando | Função |
|---|---|
| `head` | Visualizar as primeiras linhas |
| `head -n 5` | Visualizar as cinco primeiras linhas |
| `tail` | Visualizar as últimas linhas |
| `tail -n 3` | Visualizar as três últimas linhas |
| `tail -f` | Monitorar novos registros em tempo real |
| `Ctrl + C` | Encerrar o monitoramento |

## Laboratório prático — Análise de autenticações

Foram simulados eventos de autenticação
bem-sucedida e malsucedida em um ambiente Linux.

### Atividades realizadas

- Identificação de falhas de autenticação.
- Identificação de autenticações bem-sucedidas.
- Pesquisa de endereços IP nos logs.
- Contagem de registros de falhas.
- Localização de arquivos por extensão, tamanho e data.
- Monitoramento de logs em tempo real com dois terminais.

### Exemplos de comandos utilizados

bash
grep -ic "Failed" logs/auth.log
grep -in "accepted" logs/auth.log
find . -type f -iname "*.log"
less logs/auth.log
head -n 1 logs/auth.log
tail -n 3 logs/auth.log
tail -f logs/auth.log

## Resultados

- 40 missões de treinamento realizadas.
- Simulado final: nota 9/10 com acertos parciais.
- Monitoramento de novos eventos em tempo real.
- Desenvolvimento de habilidades de análise de logs.

## Evidências

Capturas de tela dos exercícios práticos
serão adicionadas posteriormente.

## Conclusão

Este laboratório permitiu desenvolver conhecimentos
práticos de análise e monitoramento de logs,
identificação de eventos suspeitos e utilização
de ferramentas essenciais do Linux para segurança defensiva.

Todos os eventos utilizados foram simulados
em um ambiente de laboratório.
