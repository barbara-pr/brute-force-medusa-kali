# Teoria — Pentest, OSINT, Redes e Metasploit

Resumo organizado das anotações feitas durante as aulas do bootcamp, cobrindo desde os fundamentos de um pentest até o uso do Metasploit/Meterpreter em um laboratório Windows. Serve de apoio conceitual para os testes práticos documentados no `README.md`.

## 1. O que é pentest

Pentest (teste de penetração) é uma avaliação de segurança em que profissionais autorizados simulam técnicas de ataque para descobrir se sistemas, redes ou aplicações podem ser comprometidos. **Não é uma invasão livre** — exige autorização formal, escopo definido, limites claros e tratamento adequado das evidências coletadas.

**Tipos de pentest:**

| Tipo | Informação inicial | Analogia |
|---|---|---|
| Black-box | Nenhuma informação interna | Avaliar como alguém externo |
| Grey-box | Informações/acesso limitado | Avaliar com conta comum |
| White-box | Acesso total (código, arquitetura) | Avaliar com visão interna completa |

**Red team x Blue team:** red team simula ataques dentro de regras autorizadas; blue team foca em detectar, responder e reduzir incidentes. As duas equipes trabalham juntas para melhorar a segurança geral.

## 2. Metodologia (PTES)

Um pentest segue um processo organizado, não uma sequência aleatória de ferramentas:

1. **Pré-engajamento** — definição de objetivos, escopo, autorização e regras
2. **Coleta de informações** — OSINT, dados públicos sobre o alvo
3. **Modelagem de ameaças** — organização de ativos e riscos possíveis
4. **Análise de vulnerabilidades** — identificação de fraquezas
5. **Exploração** — validação controlada de uma vulnerabilidade autorizada
6. **Pós-exploração** — avaliação limitada do impacto do acesso obtido
7. **Relatório** — registro de evidências, riscos e recomendações

O relatório final normalmente tem duas versões: o **técnico** (detalhado, para quem vai corrigir) e o **gerencial** (visão geral, para quem toma decisões).

## 3. OSINT (Open Source Intelligence)

Coleta e análise de informações disponíveis em fontes abertas. Importante: "aberto" não significa "livre para qualquer uso" — dados públicos também podem ser sensíveis.

- **Metadados:** dados sobre um arquivo (autor, software usado, versão, datas) que podem vazar informações sem que o criador perceba.
- **Google Hacking / Dorks:** operadores de busca avançada (`site:`, `intitle:`, `inurl:`, `intext:`, `filetype:`) usados para refinar resultados de pesquisa.
- **Ferramentas citadas:** Exploit-DB (base de vulnerabilidades conhecidas), Shodan (busca de dispositivos conectados), Maltego (relaciona informações públicas), FOCA (análise de metadados em documentos).

## 4. Redes: IP, portas e varredura

| Conceito | Explicação |
|---|---|
| IP | Endereço que identifica um dispositivo na rede |
| Porta | Ponto de comunicação associado a um serviço (ex: porta 21 = FTP) |
| Protocolo | Regras de comunicação (TCP, UDP) |
| Serviço | Programa que atende por uma porta (FTP, HTTP, SSH...) |

**Nmap** é a ferramenta usada para mapear hosts e portas. Estados possíveis de uma porta:

- **Open** — serviço aceitando conexões
- **Closed** — host responde, mas sem serviço na porta
- **Filtered** — um firewall impede saber se está aberta ou fechada

**Varredura x enumeração:** a varredura identifica a superfície (quais hosts/portas/serviços existem); a enumeração aprofunda, revelando detalhes específicos de cada serviço (usuários, grupos, configurações).

## 5. FTP (File Transfer Protocol)

Protocolo tradicional para transferência de arquivos, normalmente na porta TCP 21. **Não criptografa credenciais nem conteúdo por padrão** — por isso, em ambientes reais, prefere-se SFTP (sobre SSH) ou FTPS (sobre TLS).

Uma porta FTP aberta **não** prova que o serviço é vulnerável — é só um ponto de partida. A vulnerabilidade real depende da versão, configuração, autenticação e permissões do serviço.

## 6. Metasploit Framework

Plataforma que reúne módulos para apoiar testes de segurança — pense nela como uma caixa de ferramentas especializada.

| Termo | Explicação |
|---|---|
| Framework | Conjunto organizado de ferramentas e módulos |
| Módulo | Componente com uma finalidade específica |
| Exploit | Código/técnica que tenta aproveitar uma vulnerabilidade |
| Payload | Define a ação/tipo de sessão após uma exploração bem-sucedida |
| Handler | Componente que aguarda ou recebe uma conexão compatível |
| Sessão | Canal de comunicação ativo criado durante o exercício |

**Comandos principais do msfconsole:**

```
msfconsole        # abre o console
use <módulo>      # seleciona um módulo
show options      # mostra opções de configuração
set NOME valor    # define uma opção
show payloads     # lista payloads compatíveis
show targets      # exibe alvos suportados
exploit / run     # executa o módulo configurado
```

Importante: `exploit` **não garante sucesso** — apenas inicia a tentativa configurada. O resultado depende da vulnerabilidade, versão do alvo, rede e proteções existentes.

## 7. Conexão reversa, handler e Meterpreter (laboratório Windows)

Em vez do atacante se conectar diretamente ao alvo, a **conexão reversa** faz a máquina-alvo iniciar uma conexão de saída de volta ao computador do atacante, que fica aguardando (handler).

| Termo | Papel |
|---|---|
| LHOST | Endereço local onde o handler aguarda a conexão |
| LPORT | Porta local onde o handler aguarda |
| RHOSTS | Endereço do host remoto (alvo) a ser avaliado |
| multi/handler | Módulo que aguarda uma conexão compatível com o payload configurado |
| Meterpreter | Tipo de sessão interativa do Metasploit, aberta após uma conexão bem-sucedida |

Um ponto de atenção: **o handler não cria, sozinho, a conexão** — ele só espera. Ver a mensagem "aguardando conexão" não significa que uma sessão já foi aberta.

**Comandos de reconhecimento da sessão Meterpreter:**

| Comando | O que faz |
|---|---|
| `sysinfo` | Informações do sistema remoto (SO, arquitetura, nome) |
| `getuid` | Identidade/conta sob a qual a sessão roda |
| `getpid` | PID do processo associado à sessão |
| `migrate <PID>` | Move a sessão para outro processo |
| `shell` | Abre um shell do sistema operacional |
| `whoami` / `whoami /priv` | Identidade atual e privilégios do token |

## 8. Privilégios e escalonamento (Windows)

| Contexto | Significado |
|---|---|
| Usuário comum | Permissões limitadas para tarefas do dia a dia |
| Administrador | Permissões elevadas; o UAC pode exigir confirmação extra |
| NT AUTHORITY\SYSTEM | Identidade interna do Windows, com privilégios locais amplos |

**Escalonamento de privilégios** é a passagem de um nível de acesso para outro com mais permissões:

- **Vertical** — de usuário comum para administrador/SYSTEM
- **Horizontal** — acessar recursos de outra conta no mesmo nível de privilégio

**UAC (User Account Control):** mecanismo do Windows que evita ações administrativas sem elevação apropriada. O módulo `bypassuac` tenta contornar essas barreiras em condições específicas — **não é uma falha universal** e não garante sucesso.

O comando `getsystem` tenta obter um contexto SYSTEM, mas pode falhar. Importante: ter uma sessão Meterpreter aberta **não significa** que o sistema já está comprometido com privilégios máximos — é preciso verificar identidade (`getuid`) e privilégios (`whoami /priv`) antes de tirar qualquer conclusão.

## 9. Boas práticas de registro e relatório

Separar sempre três coisas ao documentar um teste:

1. **O que foi configurado** (comando executado)
2. **O que o sistema respondeu** (saída observada)
3. **O que a resposta permite concluir** (interpretação correta, sem presumir sucesso)

Uma recomendação de mitigação deve ser específica, nunca genérica — por exemplo: "atualizar o serviço FTP vulnerável" ou "desabilitar acesso anônimo", em vez de apenas "melhorar a segurança".

## 10. Fluxo-resumo do processo completo

```
Autorização e escopo
   → Reconhecimento / OSINT
   → Varredura de rede (Nmap)
   → Enumeração (usuários, serviços — ex: enum4linux)
   → Análise de vulnerabilidades
   → Validação controlada (Medusa / Metasploit)
   → Análise do impacto (privilégios, sessão)
   → Relatório e recomendações
```

## Aviso

Todo o conteúdo acima foi estudado e praticado **exclusivamente em ambiente de laboratório controlado e isolado** (máquinas virtuais próprias, rede host-only, sem acesso à internet), como parte de um exercício educacional. As técnicas descritas não devem ser aplicadas em sistemas ou redes sem autorização explícita.
