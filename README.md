# Fênix SaaS: software autoevolutivo a partir de linguagem natural

> **Sistemas que nascem observáveis e se mantêm com o seu 👍.**
>
> Uma ideia de SaaS para **agências e software houses pequenas**: o cliente
> conversa com a IA para definir regras de negócio, um **juiz** questiona até a
> spec ficar sem ambiguidade, a **Bigorna** gera o sistema numa **stack fixa na
> AWS**, o dono do negócio **valida sem abrir o GitHub**, e a **Fênix**
> transforma erros de produção em correções aprovadas pelo canal da equipe.
>
> **Claude constrói, Qwen executa.** O Claude Code é o harness com que você
> constrói o produto. Dentro do produto, a IA é **Qwen** (self-hosted ou API
> barata), Bedrock ou a chave do cliente, com adapters fine-tunados para a stack.
>
> Documentos detalhados nesta pasta:
> [**Produto (SaaS)**](IDEIA-SAAS-FENIX.md) · [Fênix (autoevolutivo)](IDEIA-FENIX.md) ·
> [Forja (modelos e fine-tuning)](IDEIA-FORJA.md) · [Página interativa](index.html)

---

## 1. O produto

Detalhes completos em [IDEIA-SAAS-FENIX.md](IDEIA-SAAS-FENIX.md).

- **Proposta:** uma **casca instalável** que cria e mantém software autoevolutivo a partir de
  linguagem natural, numa **stack fixa** (serverless na AWS) que já nasce observável.
- **Para quem:** primeiro **agências e software houses pequenas** que atendem pequenos negócios
  (viram a mensalidade de "manutenção evolutiva"); depois empresas médias. O microempreendedor
  é alcançado pela agência.
- **Onde roda:** só AWS, em duas modalidades: **na conta do cliente** (BYOC, ele paga a AWS) ou
  **gerenciado, uma conta AWS por cliente** (transferível se ele sair). Azure só com demanda paga;
  on-premise só sob contrato.
- **Estúdio** (o app padrão): chat → spec com exemplos → atividades ↔ issues do GitHub → kanban
  quase só de leitura → **validação sem GitHub** (preview com dados fictícios, vídeo dos testes,
  ✅/❌). O negócio aprova o "o quê"; o dev aprova o "como".
- **Juiz de spec:** agente separado que só pergunta (≤3 por rodada, com opções), acha termos
  vagos, casos de borda, contradições com outras regras e lacunas; "não sei" vira suposição
  marcada. Aprende com 👍/👎 nas perguntas e com a **"pergunta que faltou"** de cada bug.
- **Bigorna:** harness de desenvolvimento próprio que implementa as features do cliente com
  vários modelos (Qwen padrão, Bedrock ou chave própria), gerador determinístico para a estrutura
  e guardrails embutidos. O Claude Code fica só para você construir o produto.
- **Canais de on-call plugáveis:** porta de eventos/decisões com adapters. MVP: Telegram, Slack,
  Discord (só botões), e-mail, webhook genérico e o próprio Estúdio. **Teams fica para depois do MVP.**
- **Operação contínua:** atualização da casca como PR (👍 + canário), telemetria só de metadados,
  e se o cliente cancelar o app continua no ar; só a autoevolução para.

---

## 2. Princípios

1. **Stack fixa.** Uma arquitetura só: é o que torna geração e correção confiáveis.
2. **Humano aprova.** Nada vai para produção sem 👍: o negócio aprova o "o quê", o dev aprova o "como".
3. **Custo mínimo.** Serverless por uso, free tier sempre que der, teto de IA e
   alarme de custo desde o primeiro dia.
4. **Observabilidade nasce junto.** Logs, métricas e traces vêm com o código de
   todo app gerado. Sem isso a Fênix não tem o que ler.
5. **Infra como código, sempre.** Nada criado no console. Toda instalação é Terraform.
6. **Claude constrói, Qwen executa.** Claude Code só no seu desenvolvimento; no
   produto, a Bigorna com Qwen e outros modelos via Catraca.
7. **Fine-tuning só quando ganha na Arena.** Primeiro prompt, depois contexto,
   depois treino. Cada degrau precisa provar que vale.
8. **Cliente não fica preso.** O código e a conta são do cliente.
9. **Medir antes de opinar.** Todo módulo tem critério de "pronto" com número.

---

## 3. Arquitetura dos módulos

Os módulos dentro de uma instalação, aqui no seu ambiente de desenvolvimento,
com o app de referência (Arquivo). No seu ambiente o Qwen roda local, puxando
filas; na instalação do cliente, a Catraca aponta para Qwen via API, Bedrock ou
um servidor do próprio cliente.

```
                         ┌───────────── AWS ────────────────────────────────────────────┐
                         │                                                              │
   usuário (web/celular)►│  App gerado / Arquivo (Lambda + DynamoDB + S3 + CloudFront)  │
                         │      │ logs, métricas, traces                                │
                         │      ▼                                                       │
                         │  Farol (observabilidade: CloudWatch, X-Ray, SLOs, alarmes)   │
                         │      │ erro novo                                             │
                         │      ▼                                                       │
                         │  Fênix (ciclo: detectar → spec → fix → canário → verificar)  │
                         │      │ SQS                       ▲ deploy via OIDC           │
                         └──────┼───────────────────────────┼──────────────────────────┘
                                ▼                           │
      ┌──────────── worker de IA / runner ──────────────────┴──────────┐
      │  worker SQS ──► Catraca ──► Qwen + adapters LoRA (Forja)       │
      │  runner do GitHub: Bigorna (agente com guardrails) → PR        │
      │  Forja (fine-tuning): dados → LoRA/DPO → Arena → adapters      │
      └──────────────────────────────┬─────────────────────────────────┘
                                     └──► Qwen via API / Bedrock / chave do cliente

      Estúdio + juiz: onde o cliente define e valida as regras
      Arena (evals): mede specs, fixes, modelos e versões da Bigorna
      Plantão: conversa com o incidente pelo canal escolhido
      Claude Code: o harness com que você constrói tudo isso (fora do produto)
```

| # | Módulo | Papel no produto | Onde roda |
|---|---|---|---|
| 0 | **Farol** | Fundação de conta AWS + observabilidade de fábrica | AWS (sua conta e a de cada cliente) |
| 1 | **Forja** ★ | Serve e faz fine-tuning dos modelos Qwen do produto | seu ambiente + GPU sob demanda |
| 2 | **Arquivo** | App teste de backoffice que você direciona: "paciente" da Fênix, conjunto de avaliação e demo de vendas | AWS + Qwen |
| 3 | **Fênix** ★ | Software autoevolutivo: erro → spec → correção → verificação | AWS + Qwen + runner |
| 4 | **Catraca** | Gateway de LLM: custo, teto, cache, guardrails, roteamento, canário de modelos, Balança (auditoria de custo) | em cada instalação |
| 5 | **Arena** | Evals: modelo, adapter, prompt e Bigorna só sobem com dados | GitHub Actions + AWS |
| 6 | **Mesa** | Ferramenta interna (opcional): painel dos seus agentes de código | seu ambiente |
| 7 | **Plantão** | Conversa com o incidente pelo canal escolhido; voz depois | AWS + Qwen |
| 8 | **Bigorna** | Harness de desenvolvimento do produto: agente multi-modelo com guardrails | runner do cliente + Catraca |

---

## 4. Software autoevolutivo: o núcleo

*Detalhes, spec de exemplo e arquitetura completa em [IDEIA-FENIX.md](IDEIA-FENIX.md).*

```
 erro em produção ─► fingerprint ─► contexto (stack, trace, deploy, código)
      ─► Qwen escreve SPEC ─► alerta no canal: "deu erro em X, vai ser feito Y"
      ─► 👍 ─► Bigorna (agente com Qwen Coder): teste + fix ─► PR ─► CI
      ─► nova mensagem com o diff ─► 👍 ─► merge + deploy canário
      ─► rollback se alarme ─► verificação 24h ─► fecha ou reabre
```

| Nível | O sistema faz sozinho |
|---|---|
| N0 Observa | agrupa erros, mede impacto, alerta |
| N1 Diagnostica | escreve a spec com evidência e hipótese |
| N2 Propõe | abre PR com teste + correção |
| N3 Entrega com rede | canário, rollback automático, verificação pós-deploy |
| N4 **Evolui** | propõe specs para o que faltou: logs, alarmes, testes, regressões de latência |
| N5 Autônomo | merge sem humano só para classes permitidas por política |

### Aprovação por reação (adapter do Telegram)

O Telegram é um dos canais plugáveis; os outros (Slack, Discord, e-mail,
webhook, Estúdio) seguem a mesma lógica com botões. O alarme chega já com o
diagnóstico e o plano, e a reação decide o que acontece:

```
🔴 Erro em POST /documentos (Arquivo)
KeyError: 'vencimento' · 37x em 2h · 12 usuários
🧠 Causa provável: commit 4e1b2d0 assume que todo documento tem vencimento
🛠 Vai ser feito: tornar o campo opcional + teste que reproduz
Reaja: 👍 corrigir · 👎 rejeitar · 🤔 segunda opinião · 😴 silenciar 24h
```

| Reação | Efeito |
|---|---|
| 👍 | roda a Bigorna (agente → PR); na 2ª mensagem, faz merge e deploy canário |
| 👎 | rejeita; vira exemplo negativo para o fine-tuning |
| 🤔 | refaz o diagnóstico com mais contexto ou com o Qwen grande |
| 😴 | silencia o fingerprint por 24h |
| 👀 | "estou vendo": para os lembretes |

O bot reage às próprias mensagens para mostrar o estado: ✍ diagnosticando,
👨‍💻 desenvolvendo, 🎉 PR pronto, 🏆 resolvido, 💔 falhou.

**Limitações do Telegram:** ✅ e ❌ **não estão** na lista de emojis permitidos
como reação na Bot API, por isso 👍/👎. Para ✅/❌, use **botões inline**. O bot
só recebe reações se for **administrador do chat**: use um grupo privado. Só
contas vinculadas aprovam, e o webhook é autenticado por `secret_token`.

Por dentro: Step Functions espera com `waitForTaskToken`; o webhook (Lambda
com Function URL) recebe a decisão, confere quem decidiu e retoma o fluxo com
`SendTaskSuccess`. Detalhes em [IDEIA-FENIX.md](IDEIA-FENIX.md#4-aprovação-por-reação-no-telegram).

**Duas camadas de evolução:**
1. **O software evolui**: no N4, quando falta dado para diagnosticar, a Fênix pede
   o log ou a métrica que faltou. A observabilidade melhora a cada incidente.
2. **O modelo evolui**: cada 👍/👎 e cada spec editada vira dado de treino. O
   escritor de spec é retreinado, testado na Arena e promovido em canário pela
   Catraca. O modelo que corrige o software também melhora.

---

## 5. Modelos e fine-tuning

*Detalhes em [IDEIA-FORJA.md](IDEIA-FORJA.md).*

### Política de modelos

| Papel | Quem |
|---|---|
| Construir o código do produto | **Claude Code** (seu harness de desenvolvimento) |
| IA dentro do produto | **Qwen** com adapters próprios (self-hosted no seu ambiente; API, Bedrock ou servidor do cliente nas instalações) |
| Fallback e professor (gerar dados, julgar) | **Qwen via API barata** (tiers Flash/Plus; centavos por milhão de tokens) |
| Modelo "premium" opcional | o que o cliente quiser, **com a chave dele** (inclusive Claude pela API) |

> Os termos da Anthropic restringem usar saídas do Claude para desenvolver
> outros modelos. Por padrão, **não use** o que o Claude gera como dado de
> treino. Os dados vêm do produto, de mutação de código e de um Qwen grande como professor.

### Catálogo por papel

As versões da Qwen mudam rápido. Escolha pelo **tipo e tamanho** e pegue a versão
atual na organização `Qwen` do Hugging Face.

| Papel | Modelo Qwen | Onde |
|---|---|---|
| Classificadores (roteador, triagem) | denso ~0,5–1B, fine-tunado | CPU |
| Embeddings e reranking | Qwen Embedding / Reranker pequenos | CPU |
| Chat, extração, escrita de spec, juiz | denso ~7–9B em Q4, fine-tunado | GPU ou API |
| Visão / OCR | multimodal pequeno | GPU ou API |
| Agente de código (Bigorna) | Qwen Coder / MoE com ~3B ativos | GPU ou API |
| Professor e juiz offline | Qwen grande | API barata |

### A escada do fine-tuning

| Degrau | Técnica | Tarefa |
|---|---|---|
| 1 | Prompt + few-shot (linha de base) | todas |
| 2 | Mais contexto / RAG | juiz, Fênix, Arquivo |
| 3 | **SFT com LoRA** em ~0,5–1B | roteador da Catraca, triagem da Fênix |
| 4 | **QLoRA** em ~7–9B | escritor de spec, juiz, extrator do Arquivo |
| 5 | **DPO** com correções humanas | escritor de spec, perguntas do juiz |
| 6 | **Destilação** Qwen grande → pequeno | uso de ferramentas no Plantão |
| 7 | **Rejection sampling** | Bigorna (só tentativas que passaram nos testes) |
| 8 | Quantização pós-treino (GGUF) | todos: quanto o Q4 estraga do treino |

### De onde vêm os dados (sem rotular na mão)

- **Fábrica de incidentes por mutação**: mutmut/Stryker cria milhares de
  versões quebradas do app de referência; cada erro vira um exemplo com a causa
  conhecida (o diff do mutante).
- **Correções humanas**: specs editadas, 👍/👎 nas aprovações e nas perguntas do
  juiz, a "pergunta que faltou" de cada bug (pares para DPO).
- **Resultados da Arena**: em quais tarefas o modelo pequeno acertou (rótulo do roteador).
- **Professor**: Qwen grande via API gera trajetórias, validadas automaticamente.
- **Nunca** dados de um cliente treinando modelo distribuído a outro sem consentimento.

### Onde treinar

Colab (GPU T4 grátis), Kaggle (cota semanal de GPU grátis), sua GPU, Mac com
MLX-LM; RunPod/Vast por hora para treinos maiores. Datasets e adapters no
Hugging Face Hub (privado). Ferramentas: **Unsloth**, **TRL + PEFT**, LLaMA-Factory, MLflow.

---

## 6. Observabilidade de fábrica

O **Farol** é a plataforma; todos os outros módulos e cada app gerado são
instrumentados por ele.

| Tema | Na prática | Serviço |
|---|---|---|
| Logs estruturados | JSON com `correlation_id`, `versao`, `user_hash`, sem PII | CloudWatch Logs + Powertools |
| Métricas | RED (rate, errors, duration) por endpoint; métricas de negócio | CloudWatch via EMF |
| Traces distribuídos | requisição → Lambda → DynamoDB → fila → worker | X-Ray via OpenTelemetry (ADOT) |
| Investigação | queries para "desde quando? quem? qual versão?" | CloudWatch Logs Insights |
| Dashboards | um por app + Fênix (MTTD, MTTR) + modelos (acerto por versão) | CloudWatch Dashboards |
| SLOs e error budget | disponibilidade e latência p95; alerta por burn rate | métricas + metric math + alarmes |
| Sintéticos | testar o fluxo principal a cada 5 min "por fora" | EventBridge Scheduler + Lambda |
| Agrupamento de erros | fingerprint de exceções | Lambda + DynamoDB |
| Observabilidade de LLM | tokens, custo, acerto e fallback por modelo/adapter; teto do cliente | Catraca |
| Custo | gasto por serviço, anomalias, previsão | Budgets, Cost Explorer, Cost Anomaly Detection |
| Auditoria | quem (ou qual agente) mudou o quê | CloudTrail |

---

## 7. AWS: custo mínimo, free tier sempre que der

O seu ambiente de desenvolvimento roda no free tier, e uma instalação pequena de
cliente fica perto disso. O free tier **mudou em julho de 2025**: contas novas
escolhem o plano Free (com créditos que expiram) ou o Paid, e ambos incluem
serviços **sempre grátis** dentro de limites. **Os limites abaixo são
aproximados: confira em https://aws.amazon.com/free.**

### Usar à vontade (sempre grátis, dentro do limite)

| Serviço | Limite aproximado / mês | Usado em |
|---|---|---|
| Lambda (inclui Function URL e response streaming) | 1M requisições + 400k GB-s | todos |
| DynamoDB | 25 GB + capacidade provisionada baixa | todos |
| SQS | 1M requisições | Fênix, Forja, Arquivo |
| SNS | 1M publicações | alertas |
| Step Functions (Standard) | 4.000 transições | Fênix |
| CloudWatch | poucas métricas custom e alarmes, alguns GB de logs, 3 dashboards | Farol |
| X-Ray | 100k traces | Farol |
| CloudFront | volume generoso de tráfego | front dos apps |
| Cognito | milhares de usuários ativos | login, papéis do Estúdio |
| EventBridge Scheduler | milhões de invocações | sintéticos, rotinas |
| SSM Parameter Store (standard) | grátis | config, kill switch |
| CodeBuild / CodeDeploy (Lambda) | minutos de build / deploy de Lambda grátis | Fênix, Bigorna |
| IAM, Organizations, CloudTrail (1 trilha), Budgets, Cost Anomaly Detection | grátis | Farol, modalidade gerenciada |

### Usar com cuidado

S3 (centavos, não é sempre grátis), API Gateway, EC2 micro e RDS micro (créditos
ou 12 meses). Prefira **Function URL em vez de API Gateway**, **DynamoDB em vez
de RDS**, **Lambda em vez de EC2**.

### Armadilhas que geram conta

| Armadilha | Por que | Como evitar |
|---|---|---|
| **NAT Gateway** | cobra por hora + por GB | Lambdas **fora de VPC** |
| IPv4 público | cobra por hora por IP | sem EC2/ALB; se usar, desligar |
| Interface VPC Endpoints | cobram por hora | não usar VPC |
| ALB, EKS, OpenSearch, Managed Grafana/Prometheus, ElastiCache, SageMaker com GPU | cobram por hora | CloudWatch + Lambda; treino fora da AWS |
| Secrets Manager, KMS com chave própria | cobram por segredo/chave | Parameter Store SecureString com chave gerenciada pela AWS |
| Logs sem retenção | o armazenamento acumula | retenção de 7–14 dias via Terraform |
| Métricas com alta cardinalidade | cada combinação de dimensões é uma métrica | dimensões fixas; detalhe vai para o log |
| EventBridge com eventos custom | cobra por evento | SQS/SNS ou Step Functions direto |
| Recurso esquecido | — | budget + tags obrigatórias + `terraform destroy` |

### Onde a IA roda

LLM não cabe no free tier (sem GPU). No seu ambiente: **Qwen na sua máquina,
puxando filas SQS** (nenhuma porta aberta) e a Bigorna num runner self-hosted.
Nas instalações: Qwen via API barata, Bedrock ou servidor do cliente, sempre
pela Catraca e com teto de gasto.

---

## 8. Tecnologias por módulo

| Tecnologia | Farol | Forja | Arquivo | Fênix | Catraca | Arena | Mesa | Plantão | Bigorna |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Infra como código (Terraform) | ● | ○ | ● | ● | ● | ○ | | ○ | |
| Serverless e event-driven | ○ | ○ | ● | ● | ● | ○ | | ● | |
| IAM, OIDC, segurança de conta | ● | ○ | ○ | ● | ○ | | ○ | | ○ |
| CI/CD e deploy progressivo | ○ | ○ | ● | ● | ○ | ● | | | ○ |
| Observabilidade (logs, métricas, traces) | ● | ○ | ● | ● | ● | | | ● | ○ |
| SLOs, alertas, incidentes | ● | | ○ | ● | | | | ● | |
| FinOps (custo de nuvem) | ● | ○ | ○ | ○ | ● | | | | ○ |
| Software autoevolutivo / spec-driven | | ○ | | ● | | ○ | ○ | ○ | ● |
| Inferência: tokens, contexto, quantização | | ● | | | ○ | ○ | | | ○ |
| Saída estruturada | | ● | ● | ● | | | | ○ | ○ |
| Embeddings e RAG | | ○ | ● | | ● | | | ● | ○ |
| Visão / OCR | | ○ | ● | | | | | ○ | |
| Agentes, tool use, MCP | | | ○ | ● | | ○ | ● | ● | ● |
| Guardrails e prompt injection | | | ○ | ● | ● | | ○ | ○ | ● |
| Evals | | ● | ● | ● | ○ | ● | | ● | ● |
| Roteamento de modelos | | ○ | | | ● | ● | | | ● |
| **Fine-tuning (LoRA, QLoRA, DPO, destilação)** | | ● | ● | ● | ● | ○ | | ● | ○ |
| **MLOps (dados, registro, deploy de modelo)** | | ● | ○ | ○ | ● | ● | | | ○ |
| Voz (ASR, TTS) | | | | | | | ○ | ● | |

● uso principal · ○ uso secundário

---

## 9. Os módulos

### 0. Farol: fundação de conta + observabilidade de fábrica

**Problema.** Conta AWS sem padrão vira bagunça: recurso esquecido,
conta-surpresa, nada versionado e nenhuma visibilidade. Sem observabilidade
padronizada, a Fênix não tem o que ler.

**Produto.**
- `infra/` em Terraform que monta a conta do zero (sua e de cada cliente):
  budgets, CloudTrail, OIDC para o GitHub, papéis IAM mínimos, estado em S3 com
  lock nativo, tags obrigatórias.
- **Módulos de observabilidade**: log group com retenção, alarmes padrão,
  dashboard por serviço, SLO com burn rate, sintético agendado.
- Kit de instrumentação: Powertools + OpenTelemetry com `correlation_id` de ponta a ponta.
- Alertas pelo canal escolhido na instalação, pelos mesmos adapters da Fênix.

**MVP.** Budget, CloudTrail, OIDC e uma Lambda com log JSON cujo alarme de erro
chega no canal.

**Pronto quando.** `apply` numa conta vazia monta tudo; `destroy` limpa tudo;
alerta chega em < 2 min; custo do mês no seu ambiente US$ 0,00.

---

### 1. Forja ★: servir e forjar os modelos do produto

*Documento completo: [IDEIA-FORJA.md](IDEIA-FORJA.md).*

**Problema.** Modelo grande genérico deixa o custo por cliente alto. O produto
precisa de modelos pequenos, especializados na stack fixa, que você treina,
avalia e distribui como adapters.

**Produto.**
- **Servir**: Ollama → llama.cpp → vLLM com modelos Qwen; benchmark próprio;
  **worker SQS**; vários **adapters LoRA** sobre uma base só.
- **Forjar**: fábrica de dados (mutação de código, correções, Arena), treino com
  Unsloth/TRL, export GGUF, registro de modelos, promoção por Arena + canário na
  Catraca, distribuição versionada para as instalações.

**Tecnologia.** Inferência (tokens, KV cache, quantização, MoE), LoRA, QLoRA, DPO,
destilação, rejection sampling, MLOps.

**MVP.** Ollama com Qwen + worker SQS; e um primeiro LoRA: roteador de ~1B que
ganha do few-shot.

**Pronto quando.** O escritor de spec fine-tunado (~7–9B) chega a 90% da nota do
Qwen grande via API, a uma fração do custo; um adapter novo vai de treino a
produção só com aprovação humana.

---

### 2. Arquivo: o app de referência

**Problema.** Para provar a casca e treinar os modelos, é preciso um app real na
stack fixa, com usuários e bugs de verdade, e do **mesmo tipo** que os clientes
vão pedir no MVP: backoffice.

**Produto.** Backoffice de contratos e documentos de uma empresa pequena:
cadastro de contratos, garantias e notas, **fluxo de aprovação**, linha do tempo
de vencimentos com **lembretes**, importação de planilha, relatórios. A IA entra
como extra: upload → extração de campos → chat com citação da página de origem.
A UI de revisão, onde o usuário corrige campos extraídos, **gera dataset** para o
fine-tuning do extrator.

**Papel no produto.** É o **app teste que você direciona**: você faz o papel do
cliente, pede features pelo Estúdio, valida e planta bugs, e a Fênix corrige.
Também é o **paciente da Fênix** (bugs plantados, base da fábrica de mutação), a
fonte do **conjunto de avaliação** da Arena e da Balança, o primeiro teste de cada
versão da casca e a **demo de vendas** para agências.

**MVP.** Cadastro + aprovação + vencimentos, instrumentado e deployado por
Terraform; depois PDF → texto → chunks → chat com citação.

**Pronto quando.** 85%+ de acerto em 50 perguntas com citação; extrator
fine-tunado ganha do base; SLO 99,5%; custo perto de zero.

---

### 3. Fênix ★: software autoevolutivo

*Documento completo: [IDEIA-FENIX.md](IDEIA-FENIX.md).*

**Produto.** CloudWatch Logs → coletor com fingerprint → DynamoDB → Step Functions
→ contexto (X-Ray, deploys, código) → **Qwen escreve a spec** → issue + **alerta
no canal** ("deu erro em X, vai ser feito Y") → **👍** → **Bigorna** escreve teste +
fix → PR → CI → nova mensagem com o diff → 👍 → canário com CodeDeploy → rollback
por alarme → verificação de 24h. As decisões viram rótulos para o fine-tuning, e
o escritor de spec é fine-tunado com incidentes por mutação e edições humanas (DPO).

**MVP (N0 + N1).** Coletor com fingerprint + spec gerada pelo Qwen, aberta como
issue e enviada no canal; a decisão 👍/👎 já fica registrada.

**Pronto quando.** Spec com causa correta em 80%+ dos bugs plantados **com Qwen
fine-tunado**; fix aceito em 60%+; nenhum fix ruim chega a 100% do tráfego.

---

### 4. Catraca: gateway de LLM

**Produto.** Proxy compatível com OpenAI (`/v1/chat/completions`), com streaming,
em cada instalação. Roteia entre **Qwen pequeno → Qwen maior → API/Bedrock/chave
do cliente**. Cache exato e semântico, guardrails de PII e segredos, **teto de gasto
do cliente**, custo por feature e por incidente, e **canário de modelos** (10% do
tráfego para um adapter novo).

**Balança (auditoria de custo).** Livro-razão imutável de toda chamada (atividade,
etapa, modelo, tokens, custo); chamada sem atividade é recusada; consolidação por
card, feature e incidente; **conciliação diária com a fatura** (alerta acima de
5% de divergência); estimativa × real; relatório mensal exportável. Detalhes em
[IDEIA-SAAS-FENIX.md](IDEIA-SAAS-FENIX.md#auditoria-de-custo-de-ia-a-balança).

**Fine-tuning.** O roteador começa com regras, passa para embeddings + regressão
logística e termina como um Qwen de ~1B fine-tunado com LoRA.

**Pronto quando.** Overhead < 50 ms no p95; nenhum segredo chega à API; o
livro da Balança bate com a fatura (divergência < 5%); o roteador fine-tunado
reduz chamadas a modelos grandes em 40%+ sem queda na nota da Arena.

---

### 5. Arena: evals

**Produto.** **Conjunto de avaliação** fixo: bugs plantados no app de referência e
tarefas da stack, cada um com spec, exemplos e testes que definem o resultado
esperado (nunca usados em treino). Cards resolvidos por dev no kanban de fallback
viram candidatos a itens novos. Mede: causa certa? fix aceito? custo? tempo? Compara
modelo base × fine-tunado, versões de prompt, versões da Bigorna e do juiz. O
juiz offline é um Qwen grande via API, com verificação de viés.

**Pronto quando.** Um PR que piora o prompt, um adapter que piora o modelo ou uma
versão da Bigorna que resolve menos tarefas **falha no CI**. Nenhuma release
chega aos clientes sem passar aqui.

---

### 6. Mesa: ferramenta interna (opcional)

**Produto.** Tarefa → `git worktree` → agente headless, com saída ao vivo,
aprovação pelo celular, diff e merge. É uma ferramenta **do seu desenvolvimento**,
não do cliente: orquestra o Claude Code e também a Bigorna, lado a lado, para
comparar.

**Pronto quando.** Você dispara três tarefas do celular e faz merge de duas ao chegar.

---

### 7. Plantão: conversa com o incidente

**Produto.** Estende a mensagem de aprovação da Fênix, em qualquer canal: além de
decidir, o dev de plantão **responde** ao alerta com perguntas ("desde quando?",
"qual deploy?", "mostra o trace") e o bot responde consultando logs, métricas e
traces via ferramentas (MCP). Rollback manual só com confirmação explícita.
Depois: áudio e voz. **Fine-tuning de tool calling**: um Qwen ~7–9B destilado de
um Qwen grande.

**Pronto quando.** Diagnóstico certo em 80%+ dos bugs plantados; toda resposta
cita a fonte; rollback só com confirmação (com teste automatizado).

---

### 8. Bigorna: harness de desenvolvimento do produto

*Detalhes em [IDEIA-SAAS-FENIX.md](IDEIA-SAAS-FENIX.md#8-bigorna-o-harness-de-desenvolvimento-do-produto).*

**Produto.** O agente que implementa as features do Estúdio e as correções da
Fênix sem depender do Claude: loop próprio (planejar → editar → testar →
corrigir) com teto de iterações e orçamento, **gerador determinístico** para a
estrutura da stack e IA só no miolo, ferramentas restritas em container sem rede,
modelos via Catraca (Qwen fine-tunado primeiro, maior se falhar) e registro
auditável. O Claude Code continua sendo **o seu** harness; a Bigorna é o harness
**do produto**.

**Pronto quando.** Resolve 70%+ do benchmark de tarefas da stack com Qwen, a
menos de 1/10 do custo de um modelo grande, sem nunca tocar em pasta proibida.

---

## 10. Ordem de construção

O núcleo do produto, construído e provado no seu ambiente com o app de
referência. Depois dele, o produto segue o roadmap de
[IDEIA-SAAS-FENIX.md](IDEIA-SAAS-FENIX.md#12-roadmap): casca, Estúdio, canais,
parceiros, gerenciado.

| Fase | Entrega | Módulos | Valida |
|---|---|---|---|
| 1 | Conta AWS sob controle, custo zero, alerta no canal | Farol (MVP) | Terraform, IAM, OIDC, budgets |
| 2 | App de referência no ar, instrumentado, com dashboard e SLO | Arquivo + Farol | stack fixa, observabilidade |
| 3 | Qwen atendendo a AWS por fila | Forja (servir) | inferência, arquitetura híbrida |
| 4 | **Primeiro fine-tune**: roteador de ~1B que ganha do few-shot | Forja + Catraca | SFT com LoRA, evals |
| 5 | Erro em produção vira spec no GitHub sozinho | Fênix N0–N1 | fingerprint, contexto para IA |
| 5b | Custo de IA medido, não estimado: livro-razão + conjunto de avaliação | Catraca (Balança) + Arena | auditoria, conciliação, evals |
| 6 | Spec vira PR, canário, rollback e verificação, no app teste que você direciona | Fênix N2–N3 + Bigorna + Arena | agentes, CI/CD, deploy progressivo |
| 7 | **Escritor de spec fine-tunado**: mutação → QLoRA → DPO | Forja + Fênix + Arena | QLoRA, DPO, MLOps |
| 8 | O sistema e o modelo evoluem sozinhos | Fênix N4 + flywheel | autoevolução |
| 9 | Conversar com o incidente; desenvolvimento em paralelo | Plantão / Mesa | agentes, MCP, destilação |

---

## 11. Stack comum

- **Desenvolvimento do produto:** Claude Code (seu harness).
- **Infra:** Terraform (estado em S3 com lock nativo), GitHub Actions com OIDC,
  `tflint` + `checkov`; runner self-hosted no seu ambiente para jobs com GPU.
- **Backend:** Python (FastAPI adaptado para Lambda) ou TypeScript; AWS Lambda Powertools.
- **Observabilidade:** CloudWatch (Logs, EMF, Alarms, Dashboards, Logs Insights), X-Ray via ADOT.
- **Dados:** DynamoDB; S3 para arquivos.
- **Front:** S3 + CloudFront, Cognito para login e papéis.
- **IA no produto:** Qwen com adapters LoRA (Ollama/llama.cpp/vLLM, API, Bedrock), sempre pela Catraca; Bigorna como harness.
- **Fine-tuning:** Unsloth, TRL + PEFT, mutmut/Stryker, MLflow, Hugging Face Hub; Colab/Kaggle.

## 12. Referências

- AWS Free Tier: https://aws.amazon.com/free · Powertools: https://docs.powertools.aws.dev · ADOT: https://aws-otel.github.io
- Qwen no Hugging Face: https://huggingface.co/Qwen · Qwen docs: https://qwen.readthedocs.io · preços da API: https://www.alibabacloud.com/help/en/model-studio/model-pricing
- Unsloth: https://unsloth.ai/docs · TRL: https://huggingface.co/docs/trl · PEFT: https://huggingface.co/docs/peft
- mutmut: https://github.com/boxed/mutmut · Stryker: https://stryker-mutator.io
- GitHub Spec Kit: https://github.com/github/spec-kit · Kiro: https://kiro.dev
- Ollama: https://ollama.com · llama.cpp: https://github.com/ggml-org/llama.cpp · vLLM: https://github.com/vllm-project/vllm
- T3 Code: https://github.com/pingdotgg/t3code · Orca: https://github.com/stablyai/orca
- Presidio: https://github.com/microsoft/presidio · MCP: https://modelcontextprotocol.io