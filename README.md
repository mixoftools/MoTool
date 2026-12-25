# MoTool

> IDE com agentes que escolhe, para cada tarefa, o modelo, as ferramentas e o ambiente isolado em que elas rodam.

**Estado: pré-compilação.** Ainda não há binário, instalador nem repositório próprio. Este README descreve o produto previsto e separa o que já existe do que falta fazer.

[O que é](#o-que-é) · [Como funciona](#como-funciona) · [Estado atual](#estado-atual) · [Compilar](#compilar) · [Configuração](#configuração) · [Segurança](#segurança) · [Roteiro](#roteiro) · [Licenças](#licenças)

## O que é

MoTool vem de *Mixture of Toolchains*, ou mistura de ferramentais. Um pedido como "corrija o build deste serviço" precisa de compilador, linter e testes; um pedido de resumo só precisa de um modelo barato. A IDE identifica o ofício da tarefa e monta o ferramental correspondente.

O MoMA (*Mixture of Models and Agents*) já integra o roteamento de modelos e de agentes. O diferencial pretendido aqui é rotear também o ambiente de execução e cuidar do seu ciclo de vida: criar, usar, registrar e destruir.

## Como funciona

```mermaid
flowchart TD
    U["Interface: editor, chat, terminal e aprovações"] --> R["Roteador MoTool"]
    R --> P{"Política: negar, perguntar ou permitir"}
    P -->|negar| X["Recusa registrada"]
    P -->|perguntar| H["Decisão da pessoa"]
    H -->|recusa| X
    H -->|aprova| A["Ambiente isolado com o ferramental"]
    P -->|permitir| A
    A --> E["Proxy de saída"]
    A --> V["Diff e resultado dos testes"]
    V --> U
```

1. O roteador classifica o pedido por ofício, risco e tipo de dado.
2. A política decide se a ação é negada, depende de aprovação ou pode seguir.
3. O ambiente sobe só com as ferramentas do perfil escolhido.
4. O resultado volta como diff, com a saída dos testes, para revisão.

O roteador escolhe entre perfis já autorizados. Ele não pode ampliar as próprias permissões.

### Perfis previstos

| Perfil | Exemplo de pedido | Ferramental | Ambiente | Rede |
|---|---|---|---|---|
| Conversa | "Explique este erro" | Modelo de linguagem | Nenhum | Só o modelo |
| Raciocínio | "Planeje esta migração" | Modelo de raciocínio, leitura do projeto | Somente leitura | Só o modelo |
| Python | "Corrija este teste" | pytest, ruff, mypy | Contêiner com venv | Índice de pacotes |
| Web | "Ajuste esta tela" | Node.js, tsc, eslint | Contêiner | Registro npm |
| Apps Script | "Revise este módulo do SGTE" | Node.js, CLASP | Contêiner | Fechada; publicar exige aprovação |
| Sandbox | "Rode este código desconhecido" | Mínimo | microVM, ou contêiner restrito | Fechada |

O venv só separa pacotes Python. Ele não protege arquivos, rede nem credenciais, por isso aparece sempre dentro de um contêiner.

## Estado atual

| Parte | Base provável | Situação |
|---|---|---|
| Janela, painel web, sessões e aprovações | Kiro Crew: gateway em Python e app Electron | Existe no projeto de origem; falta adaptar |
| Terminal | xterm.js, usado no Kiro Crew | Existe no projeto de origem |
| Edição de código | Editor incorporado, provavelmente o Monaco | A fazer |
| Permissões e regras | `gateway.py` e `policy.ts`, do NL-Agent (`fw/`) | Código existe; falta integrar |
| Tradução entre MCP, A2A e ACP | NL-Agent (`fw/`) | Código existe; falta testar com modelo real |
| Conexão com modelos | `endpoints.py`, do NL-Agent: APIs compatíveis com a da OpenAI, inclusive locais | Código existe; falta integrar |
| Roteador de ferramentais | Código próprio | A fazer |
| Ciclo de vida dos ambientes | Contêiner primeiro, microVM depois | A fazer |
| Proxy de saída | Código próprio ou proxy existente | A fazer |

O ponto de partida é o Kiro Crew, e não a IDE Kiro: o repositório público `kirodotdev/Kiro` só recebe issues e não traz o código do produto.

## Compilar

**Ainda não há o que compilar com o nome MoTool.** Hoje dá para compilar as duas bases separadamente. Os comandos abaixo vêm da documentação e dos scripts de cada uma e não foram testados para este README.

Requisitos: Python 3.12 ou 3.13, Node.js 22.12 ou mais novo, npm e make. Contêineres vão exigir Docker ou Podman.

Kiro Crew, a base da interface:

```bash
make -C KiroCrew build
```

Pacotes de desktop do Kiro Crew (no Linux: AppImage, deb e rpm):

```bash
make -C KiroCrew desktop
```

NL-Agent, a base das permissões e da tradução:

```bash
npm --prefix fw install
```

```bash
npm --prefix fw run build:smoke
```

Quando houver uma primeira versão, o provável é um único `make desktop`, com pacotes para Linux antes de macOS e Windows.

## Configuração

Formato proposto para um arquivo `motool.yaml` na raiz do projeto. Nenhum programa o lê ainda.

```yaml
version: 1

models:
  fast:
    base_url: http://localhost:11434/v1
    model: nome-do-modelo-local
  reasoning:
    base_url: https://servidor.example/v1
    model: nome-do-modelo-de-raciocinio
    api_key_env: MOTOOL_REASONING_KEY   # nome da variável, nunca a chave

profiles:
  python:
    model: fast
    escalate_to: reasoning
    environment: container
    tools: [pytest, ruff, mypy]
    network: [pypi.org, files.pythonhosted.org]
  sandbox:
    model: fast
    environment: microvm
    network: []

permissions:              # negar vence perguntar, que vence permitir
  allow: [ler_arquivo, rodar_testes]
  ask: [editar_arquivo, instalar_pacote, publicar]
  deny: [ler_credenciais]
```

## Segurança

Regras de projeto, a verificar em testes antes da primeira versão:

- Código de terceiros não roda direto na máquina da pessoa.
- Um ambiente recebe só a pasta do projeto, sem acesso à pasta pessoal nem ao socket do Docker.
- Chaves ficam fora do ambiente isolado e são usadas pelo proxy.
- Ações irreversíveis pedem aprovação, salvo liberação pelo nome exato.
- O registro guarda modelo, ferramenta, ambiente e duração, sem o *prompt* nem a resposta.
- Sem isolamento disponível, a tarefa para. A IDE não troca por um ambiente mais fraco em silêncio.

Um contêiner compartilha o kernel com a máquina e é uma fronteira mais fraca que a microVM.

## Roteiro

| Versão | Entrega | Pronta quando |
|---|---|---|
| 0.1 | Roteador por regras, no terminal, com o perfil Python em contêiner | Corrige um teste quebrado de exemplo e destrói o ambiente ao final |
| 0.2 | Integração ao painel do Kiro Crew, com aprovações e diff | A pessoa aprova ou recusa cada ação pela interface |
| 0.3 | Editor, perfis Web e Apps Script e proxy de saída | Um destino fora da lista é bloqueado e registrado |
| 0.4 | App de desktop para Linux | Instala e abre em uma máquina limpa |
| Depois | microVM, roteador aprendido, macOS e Windows | A definir com dados de uso |

O roteador começa por regras porque elas são auditáveis e ainda não há dados para treinar outro.

## Origem e uso previsto

O MoTool nasce como ferramenta de apoio à pesquisa sobre o *framework* NL-Agent e a autonomia supervisionada na gestão educacional da SEDF. A dissertação não o descreve nem o avalia.

O primeiro caso de uso provável é a manutenção do SGTE e do SGAE, protótipos em Google Apps Script ainda sem homologação. Os testes devem usar dados sintéticos. O envio de dados não públicos a uma IA generativa não contratada pelo GDF depende de autorização (Decreto nº 48.901/2026, citado na dissertação).

As notas de pesquisa, com os conceitos e as fontes, estão em [MoTool-notas.md](MoTool-notas.md).

## Licenças

A licença do MoTool ainda não foi definida. As bases têm as suas:

- **Kiro Crew:** Apache 2.0. Uma versão derivada precisa manter a licença e os avisos do `NOTICE`, indicar os arquivos alterados e usar nome e marca próprios.
- **NL-Agent (`fw/`):** MIT.
- **OpenClaude:** serve só como referência de ideias. O próprio arquivo de licença declara que há código derivado do Claude Code, que é proprietário, então nada dele deve ser copiado.
