Mixture of Toolchains (MoTool)	Escolher o ferramental do ofício	"Corrija o build deste serviço"	Compilador, linter, testes e servidores MCP

Já existe o MoMA (Mixture of Models and Agents), que integra roteamento de LLMs e de agentes. Seu diferencial seria rotear também o ambiente e o ciclo de vida dele. arxiv

Dois pontos para o projeto:

Sobre o fork: o repositório kirodotdev/Kiro é só o rastreador público de issues, e o código-fonte do produto não está hospedado lá. Um fork dele não lhe dá a IDE. Você pode partir do Kiro Crew, apresentado como open source, ou estender o Kiro com hooks, agentes customizados e MCP. github
Sobre o venv: ele isola pacotes Python, mas não protege o sistema de arquivos, a rede ou as credenciais. No perfil Sandbox, use contêiner ou microVM.



Analise /home/week/Documentos/Essencial/Dissertacao UnDF-SEDF/openclaude/ e /home/week/Documentos/Essencial/Dissertacao UnDF-SEDF/NLWeb/ para saber como aprimorar o /home/week/Documentos/Essencial/Dissertacao UnDF-SEDF/fw/.

## Contexto da dissertação

A dissertação propõe o *framework* NL-Agent, que traduz mensagens entre MCP, A2A e ACP com LLMs no papel de oráculos epistêmicos, isto é, mediadores de ambiguidades de significado. O campo de estudo são dois protótipos da SEDF em Google Apps Script, ainda sem homologação nem piloto: o SGTE (transporte escolar) e o SGAE (alimentação escolar). O MoTool não aparece no texto. Ele se liga à pesquisa em três pontos:

- **Roteamento de modelos:** no experimento de laboratório, um orquestrador manda transformação e resumo para LLMs e reserva os modelos de raciocínio (LRMs) para planejamento, aritmética e verificação normativa (Seção 7.1.3). O MoTool estenderia essa escolha às ferramentas e ao ambiente de execução. Os sistemas da SEDF não têm esse roteamento: usam só o Gemini.
- **Isolamento:** o padrão IIFE, presente em 134 dos 386 módulos de backend, é tratado como analogia parcial ao isolamento de contexto do MCP (Seção 3.6). Ele separa escopos dentro do mesmo processo e não substitui controles de acesso nem um sandbox.
- **Autonomia supervisionada:** a pessoa define de antemão o que o agente pode fazer sem consulta e decide as ações de maior consequência ou de difícil reversão (Seção 4.5.1). No MoTool, isso vira um limite do roteador: ele escolhe o ferramental, mas não amplia as próprias permissões.

## Resumo

O que organiza os sistemas hoje é a orquestração de pipelines compostos, em que cada etapa roda em um ambiente isolado próprio. A ideia de "especialista" subiu de nível: ela deixou de ser uma camada de rede neural e virou um componente do sistema.

## MoE na arquitetura: três escalas

Um survey recente unifica três escalas do mesmo princípio, que é não usar tudo para toda entrada. As escalas são o gating de especialistas, as cascatas de modelos e a orquestração de agentes. [arxiv](https://arxiv.org/html/2611.34112v1)

- **Dentro do modelo:** o MoE troca a camada feed-forward de cada bloco transformer por vários especialistas paralelos e um roteador (gating). [gurusup](https://gurusup.com/blog/moe-vs-multi-agent-systems)
- **Entre modelos (query scale):** um router ou cascata manda consultas simples para modelos baratos e só escala as difíceis para modelos de ponta. [arxiv](https://arxiv.org/html/2611.34112v1)
- **Entre agentes (task scale):** um orquestrador decompõe objetivos em várias etapas e distribui subtarefas, papéis e turnos entre agentes especializados. [arxiv](https://arxiv.org/html/2611.34112v1)

Há também trabalhos que descrevem sistemas multiagente como MoE. Nesses casos, os agentes são os especialistas e o mecanismo de deliberação faz o papel de roteador. Ou seja, o conceito não sumiu. Ele mudou de camada. [arxiv](https://arxiv.org/html/2605.25929v2)

## Conceitos centrais dos pipelines

- **Compound AI systems:** orquestram vários modelos, algoritmos e ferramentas por meio de lógica de controle explícita, para atingir metas de nível de serviço (SLOs). [arxiv](https://arxiv.org/html/2606.14350)
- **Router:** avalia a dificuldade ou o domínio da entrada antes da inferência e despacha para o modelo adequado. [arxiv](https://arxiv.org/html/2606.14350)
- **Cascade:** tenta primeiro o modelo mais barato e só chama o maior se for necessário. Isso economiza computação, porque evita invocar o mesmo modelo para qualquer pedido. [arxiv](https://arxiv.org/html/2606.14350)
- **Orquestrador de ferramentas:** um modelo coordenador escolhe entre ferramentas e outros modelos. Esse é o tema da comparação entre ToolOrchestra e MoE. [dzone](https://dzone.com/articles/toolorchestra-vs-mixture-of-experts-routing-intelligence)
- **Gates aprendidos:** pesquisas recentes usam gates leves para decidir quais agentes chamar, a profundidade da hierarquia, a comunicação entre agentes e a poda de ramos. Outra linha treina o roteador e os agentes em conjunto, com aprendizado por reforço. [ar5iv.labs.arxiv](https://ar5iv.labs.arxiv.org/html/2607.10836)

A diferença prática entre MoE e multiagente é que o MoE roda dentro de um único modelo. Já a orquestração de agentes funciona como uma camada acima, que despacha tarefas completas e coordena os agentes. [gurusup](https://gurusup.com/blog/moe-vs-multi-agent-systems)

## Isolamento: um ambiente por processo

Aqui entra a sua ideia de venvs e VMs ativados por tipo de processo. Há uma escala de isolamento, que vai de um sandbox leve por comando até uma máquina virtual completa. [code.claude](https://code.claude.com/docs/en/sandbox-environments)

- **venv/container:** isola dependências e processos. A fronteira é fraca, porque o kernel é compartilhado.
- **microVM (Firecracker, Kata):** tem kernel próprio e fronteira de virtualização por hardware. É a fronteira mais forte. O boot fica abaixo de ~150 ms, então uma VM nova por tarefa é viável. [fly](https://www.fly.io/learn/agent-sandbox/)
- **Padrão por chamada:** cria-se um sandbox novo para cada tool call e destrói-se logo depois. [menuagentic](https://menuagentic.com/deep-dives/agent-security/sandbox-and-isolation-patterns)
- **Padrão por agente:** um desenho de referência roda as ferramentas de cada agente em uma microVM separada, numa rede interna. A única saída é um proxy de egress. [support.claude](https://support.claude.com/en/articles/17316105-agent-containment-best-practices-sandboxing-private-beta)
- **Serviços gerenciados:** o AWS Lambda MicroVMs oferece uma fronteira de execução por tarefa, sem acesso ao estado do agente. O estado persiste entre os passos de uma mesma tarefa. Há ainda abordagens de pool de tinyVMs sem disco persistente, com latência de milissegundos. [aws.amazon](https://aws.amazon.com/lambda/lambda-microvms/)

## Mapa do fluxo

| Etapa | Função | Isolamento típico |
|---|---|---|
| Router/gateway | Classifica a tarefa | Serviço leve, sem código não confiável |
| Modelo de linguagem | Respostas simples | Endpoint de inferência |
| Modelo de raciocínio | Tarefas difíceis, escalonadas pela cascata | Endpoint separado, de maior custo |
| Ferramentas e código | Shell, arquivos, execução | microVM por agente ou por chamada |
| Egress | Acesso à rede | Proxy controlado |

Essa tabela é uma síntese minha a partir dos padrões citados acima. Não é um padrão único publicado.

## Aplicação ao caso da SEDF

O quadro abaixo aplica o mapa acima ao caso da dissertação. A coluna da direita é proposta desta nota, ainda não implementada nem avaliada.

| Etapa | O que a dissertação registra | O que o MoTool acrescentaria |
|---|---|---|
| Router/gateway | Encaminhamento de ações por `Router.gs` e `ApiGateway.gs`, sem escolha de modelo (Seção 5.7.3.1) | Classificar a tarefa por tipo, risco e dados envolvidos |
| Modelo de linguagem | Gemini em relatórios, resumos e leitura de notas fiscais (Seção 4.3) | Manter nesse nível as tarefas de redação e triagem |
| Modelo de raciocínio | LRMs só no laboratório; nos sistemas, uso apenas discutido (Introdução e Seção 7.1.3) | Escalar rotas e verificação normativa, com conferência por regras determinísticas |
| Ferramentas e código | CLASP, testes em Node.js e `notebook.py` para gráficos (Seção 5.7.3.1) | Um ferramental por ofício, cada um em ambiente isolado e com dados sintéticos nos testes |
| Egress | Chamadas ao Gemini saem da infraestrutura da SEDF (Seção 1.7.4) | Proxy com lista de destinos autorizados e registro das chamadas |

Três condições da dissertação valem para qualquer versão do MoTool usada na rede (Seção 5.7.3.4):

- **Dados:** plataformas de IA generativa não contratadas pelo GDF só podem receber informações públicas, salvo autorização do órgão central (Decreto nº 48.901/2026). O roteador precisa checar isso antes de escolher o modelo.
- **Revisão humana:** a Resolução nº 9/2026 da SEEDF exige supervisão humana significativa antes do uso institucional de saídas de IA. Nos dois sistemas, o serviço de revisão existe, mas ainda não está ligado aos fluxos de geração.
- **Auditoria:** o registro deve dizer qual modelo, ferramenta e ambiente foram usados, sem guardar o *prompt* nem a resposta, como já faz a trilha do SGAE para as gerações de IA.
