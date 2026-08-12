# Agent 04 — Agente de Organização de Tarefas com Trello

**Bootcamp:** CI&T — Do Prompt ao Agente
**Data da implementação:** 07/08/2026
**Tutorial de origem:** [digitalinnovationone/agent-carbon-footprint — agent04](https://github.com/digitalinnovationone/agent-carbon-footprint/blob/main/agents/agent04/readme.md)

### Estrutura

```
.
├── README.md                       # esta documentação
└── agent-task-manager-trello/
    ├── agenttaskmanager/
    │   ├── __init__.py
    │   ├── agent.py                # agente e as 4 ferramentas
    │   └── .env.exemplo            # variáveis exigidas (sem valores reais)
    ├── docs/                       # capturas de tela da validação
    ├── requirements.txt
    └── .gitignore
```

---

## 1. Objetivo

Configurar e executar um agente conversacional construído com o **Google Agent Development Kit (ADK)** que gerencia tarefas diretamente em um quadro do **Trello**. O agente inicia a conversa perguntando as atividades do dia e, a partir de linguagem natural, cria cartões, lista tarefas por status e move cartões entre colunas.

---

## 2. Arquitetura

```
Usuário  ──►  ADK Dev UI (http://127.0.0.1:8000)
                    │
                    ▼
              root_agent  (LLM Gemini)
                    │
       ┌────────────┼────────────┬─────────────────┐
       ▼            ▼            ▼                 ▼
get_temporal   adicionar    listar_tarefas   mudar_status
  _context      _tarefa                        _tarefa
                    │            │                 │
                    └────────────┴─────────────────┘
                                 │
                          py-trello (REST API)
                                 │
                                 ▼
                        Quadro Trello "DIO"
```

### Ferramentas expostas ao modelo

| Ferramenta | Assinatura | Função |
|---|---|---|
| `get_temporal_context` | `() -> str` | Retorna data/hora atual no formato `YYYY/MM/DD HH:MM:SS` |
| `adicionar_tarefa` | `(nome_da_task, descricao_da_task, due_date)` | Cria cartão na lista "A fazer" |
| `listar_tarefas` | `(status="todas")` | Lista cartões, opcionalmente filtrados por status |
| `mudar_status_tarefa` | `(nome_da_task, novo_status) -> str` | Move cartão entre listas |

### Stack

| Componente | Versão / valor |
|---|---|
| Python | 3.14.3 |
| Google ADK | 2.6.3 |
| Modelo LLM | `gemini-3.5-flash-lite` |
| Cliente Trello | `py-trello` |
| Gestão de segredos | `python-dotenv` |

---

## 3. Pré-requisitos

- Conta ativa no Trello
- Conta Google com acesso ao [Google AI Studio](https://aistudio.google.com/)
- Python 3.7 ou superior
- pip
- Navegador web

---

## 4. Configuração do ambiente

### 4.1 Clone do repositório

```bash
git clone https://github.com/mathewsph2/Do-Prompt-ao-Agente.git
cd Do-Prompt-ao-Agente/agent-task-manager-trello
```

### 4.2 Ambiente virtual

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

> **Nota (Windows/PowerShell):** o VS Code às vezes sugere caminhos no formato URI (`/c:/Users/...`), que o PowerShell não reconhece. Use `C:\Users\...` ou, com o venv ativo, simplesmente `python` e `pip`.

### 4.3 Dependências

`requirements.txt`:

```
google-adk
py-trello
datetime
dotenv
```

```bash
pip install -r requirements.txt
```

---

## 5. Registro e autorização do app no Trello

### Passo 1 — Criar o Power-Up

1. Acessar https://trello.com/power-ups/admin/
2. Fazer login e clicar em **New**
3. Preencher: nome da aplicação, workspace, e-mail, contato de suporte e autor
4. **Iframe connector URL** pode ficar vazio — só é necessário para Power-Ups com interface visual; aqui o uso é exclusivamente REST API

### Passo 2 — Obter a API Key

Na página de gestão do Power-Up, aba **API Key**. Anotar dois valores:

- **API Key** → variável `TRELLO_API_KEY` (32 caracteres)
- **Secret** → variável `TRELLO_API_SECRET` (64 caracteres)

### Passo 3 — Montar a URL de autorização

```
https://trello.com/1/authorize?expiration=never&name=AppDio&scope=read,write&response_type=token&key=SUA_API_KEY
```

| Parâmetro | Valores possíveis | Uso neste projeto |
|---|---|---|
| `expiration` | `1hour`, `1day`, `30days`, `never` | `never` |
| `scope` | `read`, `write`, `account` | `read,write` (o agente cria e move cartões) |
| `name` | texto livre | nome exibido na tela de permissão |
| `response_type` | `token` | fixo |

### Passo 4 — Autorizar

Abrir a URL no navegador, revisar as permissões solicitadas e clicar em **Allow**.

### Passo 5 — Copiar o token

O token exibido (prefixo `ATTA...`, ~76 caracteres) corresponde à variável `TRELLO_TOKEN`. Ele **não é exibido novamente** — deve ser guardado no momento da geração.

---

## 6. Chave da API do Google (Gemini)

1. Acessar https://aistudio.google.com/apikey
2. **Create API key**
3. Selecionar um projeto existente ou criar um novo
4. Copiar a chave gerada (formato atual: prefixo `AQ.A...`)

---

## 7. Arquivo `.env`

Criado a partir de `.env.exemplo`, em `agenttaskmanager/.env`:

```
GOOGLE_GENAI_USE_VERTEXAI=0
GOOGLE_API_KEY=<chave do Google AI Studio>
TRELLO_API_KEY=<API Key do Power-Up>
TRELLO_API_SECRET=<Secret do Power-Up>
TRELLO_TOKEN=<token gerado no Passo 5>
```

Regras de formatação:

- Sem aspas em volta dos valores
- Sem espaços antes ou depois do `=`
- `GOOGLE_GENAI_USE_VERTEXAI=0` indica autenticação por API key (AI Studio) em vez de Vertex AI

---

## 8. Preparação do quadro no Trello

O código referencia o quadro e as listas **por nome**, não por ID. A estrutura precisa existir antes da primeira execução:

| Elemento | Nome exigido | Sensível a maiúsculas? |
|---|---|---|
| Quadro | `DIO` | **Sim** — comparação `b.name == 'DIO'` |
| Lista 1 | `A fazer` | Não — comparação via `.name.upper()` |
| Lista 2 | `Em andamento` | Não |
| Lista 3 | `Concluído` | Não, mas o **acento é obrigatório** |

> Um quadro recém-criado no Trello recebe o nome padrão do workspace. Renomear para `DIO` clicando no título na barra superior.

Estado final do quadro após os testes:

![Quadro DIO no Trello](agent-task-manager-trello/docs/trello.jpg)

---

## 9. Execução

Na pasta `agent-task-manager-trello` (um nível **acima** de `agenttaskmanager`), com o venv ativo:

```bash
adk web
```

Acessar http://127.0.0.1:8000/dev-ui/?app=agenttaskmanager e selecionar o agente **agenttaskmanager**.

![ADK Dev UI iniciada](agent-task-manager-trello/docs/pagina1.jpg)

Log de inicialização bem-sucedida:

```
INFO - envs.py:83 - Loaded .env file for agenttaskmanager at ...\agenttaskmanager\.env
INFO - agent_loader.py:175 - Found root_agent in agenttaskmanager.agent
```

---

## 10. Ajustes necessários no código

### 10.1 Substituição do modelo LLM

O repositório original define `model='gemini-2.5-flash'` em `agent.py`. Na primeira execução, a API retornou:

```
ClientError: 404 NOT_FOUND
'This model models/gemini-2.5-flash is no longer available to new users.
 Please update your code to use a newer model.'
```

**Causa:** o `gemini-2.5-flash` foi descontinuado para contas criadas recentemente. O tutorial foi escrito quando o modelo ainda era aberto a novos usuários.

**Diagnóstico:** consulta ao endpoint `GET /v1beta/models` para levantar os modelos disponíveis, seguida de um teste real de `generateContent` em cada candidato — o endpoint de listagem ainda exibe modelos que a geração recusa.

| Modelo testado | Resultado |
|---|---|
| `gemini-2.5-flash` | 404 — bloqueado para contas novas |
| `gemini-2.5-flash-lite` | 404 — bloqueado para contas novas |
| `gemini-2.0-flash` | 429 — sem cota |
| `gemini-2.0-flash-lite` | 429 — sem cota |
| `gemini-3.6-flash` | 200 — funcional, cota baixa (20 req/dia) |
| `gemini-3.1-flash-lite` | 200 — funcional |
| `gemini-3.5-flash-lite` | 200 — **adotado** |
| `gemini-3-flash-preview` | 200 — funcional |

**Alteração aplicada** em `agenttaskmanager/agent.py`:

```diff
  root_agent = Agent(
-     model='gemini-2.5-flash',
+     model='gemini-3.5-flash-lite',
      name='root_agent',
```

### 10.2 Estouro de cota (429)

Após alguns testes com `gemini-3.6-flash`:

```
429 RESOURCE_EXHAUSTED
Quota exceeded for metric: generate_content_free_tier_requests
quotaId: GenerateRequestsPerDayPerProjectPerModel-FreeTier
quotaValue: 20
```

**Causa:** o tier gratuito concede 20 requisições **por dia** para esse modelo, e o agente consome no mínimo 2 requisições por mensagem do usuário — uma para decidir qual ferramenta chamar e outra para redigir a resposta com o retorno da ferramenta.

**Mitigações adotadas:**

- Migração para um modelo *lite*, com cota diária maior
- Agrupamento de pedidos em uma única mensagem sempre que possível

A cota diária é reiniciada à meia-noite no horário do Pacífico (por volta das 4h–5h no horário de Brasília). O campo `retryDelay: 51s` presente na resposta de erro é enganoso: a violação reportada é de cota diária, não por minuto.

---

## 11. Testes de validação

### 11.1 Início de conversa e criação de tarefa

Sequência: `get_temporal_context` → resposta com a data → `adicionar_tarefa`.

![Criação de tarefa](agent-task-manager-trello/docs/pagina2.jpg)

Resultado: cartão "Terminar o bootcamp CI&T - Do prompt ao Agente" criado na lista **A fazer**.

### 11.2 Listagem completa

Entrada: `liste todas as minhas tarefas`
Chamada gerada: `listar_tarefas("todas")`

![Listagem de tarefas](agent-task-manager-trello/docs/listar_tarefas.jpg)

Retorno com nome, descrição, status e data de vencimento de cada cartão.

### 11.3 Listagem filtrada por status

Entrada: `o que está em andamento?`
Chamada gerada: `listar_tarefas("Em andamento")`

![Filtro por status](agent-task-manager-trello/docs/pesquisar_andamento.jpg)

Resultado correto: nenhuma tarefa em andamento naquele momento, com o agente listando as tarefas existentes e oferecendo a mudança de status.

### 11.4 Mudança de status

Entrada: `mova a tarefa "Implementar Swagger no projeto da API inteligente" para em andamento`
Chamada gerada: `mudar_status_tarefa`

![Mudança de status](agent-task-manager-trello/docs/mover_tarefa.jpg)

Cartão movido de **A fazer** para **Em andamento**.

### 11.5 Tratamento de erro — tarefa inexistente

Entrada: `mova a tarefa "comprar pão" para concluido`

![Tarefa inexistente](agent-task-manager-trello/docs/tarefa_que_nao_existe.jpg)

A função retornou `❌ Card 'comprar pão' não encontrado` (tratamento previsto no `try/except` da função). O modelo interpretou o retorno, informou o usuário em linguagem natural e ofereceu alternativas, sem quebrar a execução.

Observação: os eventos #24–#27 mostram **duas** chamadas consecutivas de `mudar_status_tarefa` — o modelo tentou novamente antes de concluir que o cartão não existia.

### 11.6 Vencimento explícito

Entrada: `adicione a tarefa "Testar prazo" com vencimento para 10 de agosto`

![Teste de prazo](agent-task-manager-trello/docs/testar_prazo.jpg)

O agente confirmou "vencimento para 10/08/2026", mas o cartão foi gravado no Trello com **9 de ago.** (ver seção 12.1).

### Resumo

| # | Cenário | Ferramenta | Resultado |
|---|---|---|---|
| 1 | Início de conversa | `get_temporal_context` | Aprovado |
| 2 | Criação de tarefa | `adicionar_tarefa` | Aprovado |
| 3 | Listagem completa | `listar_tarefas("todas")` | Aprovado |
| 4 | Listagem filtrada | `listar_tarefas("Em andamento")` | Aprovado |
| 5 | Mudança de status | `mudar_status_tarefa` | Aprovado |
| 6 | Tarefa inexistente | `mudar_status_tarefa` | Aprovado (erro tratado) |
| 7 | Vencimento explícito | `adicionar_tarefa` | Aprovado com ressalva |

As quatro ferramentas foram exercitadas com sucesso, incluindo o ciclo completo **A fazer → Em andamento → Concluído**.

---

## 12. Problemas identificados no código original

### 12.1 Desvio de um dia na data de vencimento

**Sintoma:** todas as datas gravadas no Trello ficam um dia antes da data informada pelo agente.

| Data informada pelo agente | Data gravada no Trello |
|---|---|
| 07/08/2026 | 6 de ago. |
| 10/08/2026 | 9 de ago. |

**Análise:** o modelo chama `get_temporal_context`, recebe a data correta e a repassa para `adicionar_tarefa`. A perda ocorre na conversão do parâmetro `due` para o formato esperado pela API do Trello, que trabalha em UTC. Como o Brasil está em UTC−3, um horário na madrugada retrocede para o dia anterior.

**Correção sugerida:** normalizar `due_date` para um datetime com fuso explícito antes de enviar ao Trello, em vez de repassar a string crua.

### 12.2 Nome do quadro sensível a maiúsculas

`agent.py` compara `b.name == 'DIO'` diretamente, enquanto as listas usam `.name.upper()`. A inconsistência faz o agente falhar com `IndexError` se o quadro estiver nomeado como `Dio` ou `dio`.

**Correção sugerida:** aplicar `.upper()` também na comparação do quadro.

### 12.3 Acento na chave de status

O dicionário `status_map` usa a chave `"concluido"` (sem acento) enquanto o valor de destino é `"CONCLUÍDO"` (com acento). Se o modelo enviar `novo_status="concluído"`, a busca falha e retorna `❌ Status inválido`. Nos testes o modelo enviou a forma sem acento e o fluxo funcionou, mas o comportamento não é garantido.

**Correção sugerida:** normalizar `novo_status` removendo acentos antes da consulta ao dicionário.

### 12.4 Cliente Trello reinstanciado a cada chamada

Cada uma das três funções cria um novo `TrelloClient` e refaz `list_boards()`. Isso gera requisições HTTP redundantes a cada operação.

**Correção sugerida:** instanciar o cliente uma única vez em escopo de módulo.

---

## 13. Segurança

- O arquivo `.env` contém quatro credenciais sensíveis: chave do Google AI Studio, API Key, Secret e token do Trello
- **Verificar se o `.env` está coberto pelo `.gitignore` antes de qualquer commit:**

```bash
git check-ignore -v agenttaskmanager/.env
```

Se o comando não retornar nada, o arquivo **não** está ignorado e um `git add .` publicaria as credenciais no repositório remoto.

- O token do Trello foi gerado com `expiration=never` e `scope=read,write`. Para revogar, acessar as configurações da conta Trello em **Account → Applications**
- O `.env.exemplo` deve permanecer versionado apenas com placeholders

---

## 14. Conclusão

O agente foi configurado, executado e validado com sucesso. As quatro ferramentas operam corretamente contra a API real do Trello, incluindo o tratamento de erro para tarefas inexistentes.

Duas correções foram necessárias em relação ao tutorial original, ambas decorrentes da evolução da plataforma Gemini após a publicação do material: a substituição do modelo descontinuado e a escolha de um modelo compatível com os limites do tier gratuito.

Quatro oportunidades de melhoria foram identificadas no código-fonte, documentadas na seção 12, sendo o desvio de data de vencimento a mais relevante por afetar diretamente o dado gravado no Trello.
