# Fênix SaaS: sistemas que nascem observáveis e se mantêm com o seu 👍

> Uma ideia de SaaS: transformar a [Fênix](IDEIA-FENIX.md) numa **casca instalável** que cria e mantém software autoevolutivo a partir de linguagem natural.
> A infraestrutura roda **na conta AWS do cliente**, e ele paga por ela. Você vende a casca.

**Resumo em uma frase:** uma agência conversa com a IA para definir regras de negócio, um **juiz** questiona até a spec ficar sem ambiguidade, a **Bigorna** (harness próprio, multi-modelo) gera o sistema numa **stack fixa** e já instrumentada, o dono do negócio **valida sem abrir o GitHub**, e a Fênix corrige os erros de produção com aprovação pelo canal que a equipe já usa (Slack, Discord, Telegram, e-mail...).

---

## 1. O que é (e o que não é)

| É | Não é |
|---|---|
| Uma casca opinativa: **uma stack fixa**, observável de fábrica, onde a IA gera e corrige código | "Qualquer software em qualquer stack" (isso é ferramenta genérica de agente de código, com concorrência enorme) |
| Um fluxo de **especificação → construção → validação → operação** com humano aprovando cada etapa | IA que mexe na produção sozinha |
| Software que roda na conta do cliente e continua funcionando se ele cancelar | Plataforma que prende o cliente |
| A spec (regras de negócio com exemplos) como fonte de verdade | O código como fonte de verdade para o negócio |

O produto se resume em: **"sistemas que nascem já observáveis e se mantêm com o seu 👍"**.

### Escopo do MVP: só apps novos, de backoffice

O MVP entrega **o ecossistema inteiro para o cliente** (Estúdio, juiz, Bigorna, Fênix, canais), mas num recorte de apps em que a IA acerta com frequência e o erro custa pouco.

- **Só apps novos.** Nada de migrar ou adotar sistemas existentes (WordPress, Laravel, Node em VPS). Para a agência, o argumento é "o próximo sistema que vocês fizerem".
- **Foco em backoffice:** o tipo de trabalho que o time de dev faria, mas não tem tempo ou o lead time é longo demais.

| ✅ Cabe no MVP | ❌ Fora do MVP |
|---|---|
| Cadastros com regras de negócio (clientes, produtos, contratos) | **Integração de pagamento** (gateway, split, conciliação) |
| Fluxos de aprovação (compras, reembolso, férias, descontos) | **Integração com ERP** (SAP, TOTVS, Omie...) |
| Agendamentos e tarefas recorrentes (lembretes, rotinas noturnas) | Tempo real (chat, colaboração ao vivo, jogos) |
| Formulários internos e portais simples para clientes | Integrações pesadas ou bidirecionais com sistemas legados |
| Relatórios e painéis a partir dos dados do próprio app | Cálculo fiscal e emissão de nota |
| Importação e exportação de planilhas (CSV/XLSX) | Apps mobile nativos |
| Notificações por e-mail e pelos canais da casca | Requisitos regulatórios pesados (saúde, financeiro regulado) |

O juiz conhece esse recorte: uma spec que pede algo da coluna da direita recebe um 🔴 explicando que está fora do escopo, com a sugestão de direcionar para um dev (ver [kanban de fallback](#kanban-de-fallback-quando-a-ia-não-consegue)).

---

## 2. Para quem

**O primeiro cliente é a agência que atende o pequeno empreendedor, não o empreendedor direto.**

| Segmento | Tem conta na nuvem? | Paga? | Suporte | Veredito |
|---|---|---|---|---|
| Microempreendedor direto | Não, e não quer ter | Pouco, e cancela fácil | Alto | ❌ Não comece por aqui |
| **Software houses, agências e freelancers (2 a 30 devs)** | Sim, ou criam fácil | Sim: vira receita recorrente para eles | Médio (são técnicos) | ✅ **Cliente inicial** |
| **Empresa média** (sistemas internos, backoffice) | Sim, com TI | Bem, contratos maiores | Médio, mais exigente | ✅ Segunda onda |
| Grande empresa ou setor regulado | Sim, muito exigente | Muito, ciclo de meses | Alto | ⏳ Bem depois |

**O argumento para a agência:** ela entrega sistemas para pequenos negócios e **perde dinheiro na manutenção**. Com a casca:
- o cliente final (dono do negócio) conversa, é questionado pelo juiz e valida no Estúdio;
- a agência cobra uma **mensalidade de "manutenção evolutiva"** com pouco esforço do dev, porque a Fênix faz o grosso;
- a casca **se adapta ao jeito da agência** (canal de on-call, quem aprova o quê), em vez de impor um processo novo.

**Quem tem pouco dinheiro para infraestrutura:** a stack fixa é serverless e cobra **por uso**, então um app pequeno custa muito pouco (estimativa grosseira: de poucos a algumas dezenas de dólares por mês, quase zero com free tier ou créditos). O custo que mais varia é o de IA, e por isso a instalação já vem com teto de gasto e custo visível por feature e por incidente.

---

## 3. Onde roda: duas modalidades, uma nuvem

### As duas modalidades

| | **1. Na conta do cliente (BYOC)** | **2. Gerenciado, uma conta por cliente** |
|---|---|---|
| Para quem | Agências e empresas médias que já têm AWS | Clientes das agências que não têm AWS |
| Quem paga a AWS | O cliente, direto | Você, repassando com margem |
| Seu acesso | Nenhum permanente; a instalação cria uma *role* mínima | Você administra pela AWS Organizations |
| Isolamento | Conta separada | Conta separada (nunca multi-tenant no mesmo banco) |
| Saída | O cliente já é dono de tudo | Você **transfere a conta inteira** para o cliente, funcionando |

O mesmo Terraform instala nos dois casos; só muda de quem é a conta.

### Por que só AWS (por um bom tempo)

- **A stack fixa é o diferencial.** Ela usa recursos específicos (Lambda, DynamoDB, Step Functions). Outra nuvem significa outro template, outros testes, outros dados de fine-tuning e outro suporte: o dobro de trabalho com metade da qualidade.
- **Abstrair a nuvem nivela por baixo** e tira justamente o que torna a autocorreção confiável.
- **Azure:** só quando um cliente pagante exigir. Prepare o terreno barato: a lógica do app separada da infraestrutura (portas e adaptadores) e a camada de IA independente de provedor (a [Catraca](README.md#4-catraca-gateway-de-llm)).
- **On-premise:** evite. Sem serverless, GPU na casa do cliente, suporte caríssimo. Na prática é **outro produto** (containers e Kubernetes), que só faz sentido com contrato grande pagando o desenvolvimento.

---

## 4. Arquitetura: o seu plano de controle × a instalação do cliente

```
SEU (pequeno, barato)                CONTA AWS DO CLIENTE (ele paga)
─────────────────────                ─────────────────────────────────────────────
Plano de controle                    Instalação da casca (Terraform)
 • licença e versões        ──────▶   • Estúdio: chat, juiz, atividades, kanban,
 • templates da stack fixa              validação, catálogo de regras
 • adapters LoRA e prompts            • Bigorna: harness próprio (gerador + agente)
 • telemetria opt-in        ◀──────   • app gerado (Lambda, DynamoDB, Cognito...)
   (só metadados)                     • Farol: logs, métricas, traces, SLOs
                                      • Fênix: erro → spec → 👍 → PR → canário
                                      • adapters de canal (Slack, Discord, ...)
                                      • IA: Bedrock ou chave própria (Qwen etc.)
                                      • repositório do cliente (GitHub)
```

### A stack fixa (o "Rails para IA")

Toda instalação gera software na **mesma arquitetura**: Lambda + DynamoDB + S3/CloudFront + Cognito + Step Functions + os módulos de observabilidade do Farol.

O que isso garante:
- **Correção confiável:** a IA sempre conhece a estrutura do projeto.
- **Observabilidade de fábrica:** logs, métricas e traces saem padronizados, e a autoevolução depende disso.
- **Fine-tuning que serve a todos:** um adapter especializado nessa stack ([Forja](IDEIA-FORJA.md)) funciona para todos os clientes e melhora com o tempo. É o diferencial técnico.
- **Atualizações simples:** atualizar N instalações vira atualizar um template versionado.

### IA dentro da conta do cliente

- Padrão: modelos via **Bedrock** na conta do cliente, ou **chave de API própria** (Qwen barato), roteados pela Catraca.
- Você distribui **adapters e prompts versionados**, nunca dados de outros clientes.
- **Teto de gasto mensal de IA** configurável, com alarme, e custo por feature e por incidente no painel, auditado pela [Balança](#auditoria-de-custo-de-ia-a-balança).

### Instalação com Terraform

**Terraform** (mantendo compatibilidade com o OpenTofu) em vez de CDK ou CloudFormation puro:

| Por quê | Na prática |
|---|---|
| `terraform plan` mostra exatamente o que vai ser criado, alterado ou destruído | O cliente BYOC revisa o plano antes de aplicar, e isso gera confiança. Para quem está aprendendo infra, o plano também é o melhor professor |
| Declarativo e legível, sem programação | Mais fácil de revisar num PR do que CDK, e mais enxuto que YAML de CloudFormation |
| Ecossistema maduro | Módulos prontos (`terraform-aws-modules`), `checkov` e `tflint` na CI, muito material de estudo |
| Serve para mais de uma nuvem | Se o Azure vier com demanda paga, a ferramenta é a mesma |
| OpenTofu como saída | A licença do Terraform (BSL) não impede o uso no produto; manter compatível com o OpenTofu (MPL) tira o risco se isso mudar |

**Como reduzir o risco de quem não domina infra:**
- **Módulos próprios pequenos e fixos** (`fenix-app`, `fenix-estudio`, `fenix-observabilidade`, `fenix-canais`), cada um com testes (`terraform test`). O cliente não escreve Terraform; ele preenche um arquivo de variáveis.
- **Estado remoto em S3** com versionamento e trava nativa (sem precisar de tabela DynamoDB nas versões recentes), um estado por ambiente.
- **Bootstrap em dois passos:** um módulo mínimo cria o bucket de estado e a *role* da instalação; o resto roda pelo GitHub Actions com OIDC (sem chave de acesso guardada).
- **A IA nunca mexe em `infra/`** (guardrail da Bigorna). Mudança de infraestrutura só vem como atualização da casca, revisada por humano.
- **Aprenda fazendo na fase 1:** instalar e destruir numa conta vazia sua, várias vezes, até sair sem console.

---

## 5. O Estúdio: a janela do negócio

O Estúdio é o app padrão de toda instalação. Ele é o **primeiro app gerado e mantido pela própria casca**: você usa o próprio produto, e isso prova que a stack fixa aguenta um app real.

### Duas pessoas, duas telas, uma fonte de verdade

```
Usuário de negócio (não técnico)          Usuário técnico (dev/agência)
──────────────────────────────            ─────────────────────────────
ESTÚDIO                                    GITHUB
 • Chat: conversa sobre regras  ─────┐      • Issues  ← espelho das atividades
 • Juiz: perguntas para refinar      │      • PRs     ← código e revisão
 • Kanban: acompanha o andamento     ├──▶   • Actions ← CI e testes
 • Validação: testa e aprova         │
 • Regras: catálogo em português ────┘
              ▲                                     │
              └────── sincronização (GitHub App) ───┘
```

**Regra do produto:** o negócio aprova o **"o quê"** (spec e validação); o dev aprova o **"como"** (PR). Nada vai para produção sem as duas aprovações (configurável: num projeto simples, o dono aprova sozinho).

### As peças

**1. Chat → spec em português**
- O **redator** transforma a conversa numa história com **exemplos concretos**: "Dado cliente VIP desde 2024, quando compra R$ 100 com cupom de 15%, então paga R$ 85 (vale o maior desconto)".
- Cada exemplo vira um **teste automatizado**. É isso que liga linguagem natural à autoevolução.
- O **juiz** (seção 6) questiona a spec antes de ela seguir.

**2. Atividades geradas**
- A spec aprovada vira atividades pequenas, cada uma ligada aos exemplos que precisa satisfazer.
- O negócio vê a atividade em linguagem simples; o dev vê a issue com os detalhes técnicos.

**3. Kanban quase só de leitura**

```
Ideia → Spec (aguardando você) → Em construção → Para validar (você) → Em produção → Monitorando
```

- Quem move os cards é o sistema. O usuário só age nas colunas marcadas "você". É um painel com botões de ação, não um Trello inteiro.
- Incidentes da Fênix entram como cards também.
- Cada card mostra o **custo de IA acumulado** (da Balança).

#### Kanban de fallback: quando a IA não consegue

Quando a Bigorna esgota as tentativas ou o orçamento da atividade, ou quando o juiz marca a spec como fora do escopo, o card sai do fluxo normal e vai para um quadro separado, visível para o **gestor** (papel `admin`):

```
Precisa de decisão → Refazendo (modelo robusto) → Com dev → Resolvido / Descartado
```

O card chega com o diagnóstico em linguagem simples: o que foi tentado, por que falhou (teste que não passou, diff grande demais, fora do escopo) e quanto já foi gasto. O gestor escolhe:

| Opção | O que acontece | Custo |
|---|---|---|
| 🔁 **Refazer com modelo mais robusto** | A Bigorna roda de novo com um modelo maior (ex.: Bedrock ou a chave premium do cliente), com o histórico das tentativas como contexto | O Estúdio mostra a **estimativa (faixa p50–p90)** antes; o gestor confirma o valor, que vira teto rígido da tentativa |
| 🧑‍💻 **Direcionar para um dev** | Vira issue atribuída a um dev da agência (ou a quem o gestor indicar), com spec, exemplos, testes e o branch da última tentativa | Hora de dev, fora da IA |
| ✂️ **Quebrar em atividades menores** | O redator propõe a divisão; cada parte volta ao fluxo normal | Baixo |
| 💬 **Rever a spec** | Volta ao chat com o juiz, com o motivo da falha | Baixo |
| 🗑️ **Descartar** | Fecha com o motivo registrado | — |

Regras:
- **A escalada automática tem limite:** modelo pequeno → (2 falhas) modelo maior → para e manda para o fallback. Qualquer coisa acima disso é decisão humana com preço visível.
- **O dev recebe o trabalho adiantado:** testes dos exemplos já escritos e a tentativa mais próxima de passar. O dev termina o miolo, não começa do zero.
- **Tudo vira dado:** o que foi para o fallback, por quê, e o que o dev ou o modelo robusto fez de diferente alimenta a [Forja](IDEIA-FORJA.md) e o conjunto de avaliação da Arena.
- Incidentes da Fênix que falharam na correção automática caem no mesmo quadro.

**4. Validação sem GitHub (o diferencial)**
- **Preview por atividade:** uma URL temporária com o sistema alterado e **dados fictícios** gerados a partir da spec (nunca dados de produção).
- **Checklist de aceite** gerado dos exemplos. Cada item mostra:
  - **vídeo ou screenshots do teste automático** (Playwright) executando o cenário;
  - um "antes × depois" em linguagem simples;
  - botões **✅ Funciona / ❌ Não é isso** com comentário.
- **Suposições** feitas pelo juiz (quando o cliente respondeu "não sei") aparecem em destaque e precisam de confirmação explícita.
- O ❌ com comentário **volta para o chat** como nova rodada da spec. O usuário nunca vê código.

**5. Catálogo de regras**
- Cada regra em português, com exemplos e histórico de versões.
- Quando a Fênix detecta um erro em produção, o alerta aponta **qual regra** quebrou, em termos que o dono do negócio entende.

### Detalhes técnicos

| Peça | Como |
|---|---|
| Login e papéis | Cognito com grupos `negócio` (chat, validação, regras), `dev` (tudo + revisão) e `admin`/gestor (custos, fallback, integrações) |
| Chat | Streaming via Lambda Function URL; estado em DynamoDB |
| Sincronização | GitHub App (webhooks): atividade ↔ issue, PR ↔ card |
| Preview | Versão/alias de Lambda + tabela de teste por atividade, não uma stack inteira |
| Vídeos dos testes | S3 com expiração automática (lifecycle) |
| Kanban | Visualização de estados que já existem no DynamoDB |

---

## 6. O juiz de spec

Um agente **separado do redator** que lê a spec e **só faz perguntas**. Ele nunca inventa regra de negócio nem responde pelo cliente. Prompts (e, se possível, modelos) diferentes evitam o agente concordar com ele mesmo.

### O que ele verifica

| Verificação | Exemplo de pergunta | Como detecta |
|---|---|---|
| Termo vago | "Você disse 'cliente VIP'. VIP é quem gastou quanto, em que período?" | LLM |
| Caso de borda | "E se o carrinho tiver valor zero? E se o cupom vencer durante o pagamento?" | LLM + checklist por tipo de regra |
| Contradição | "A regra *Cupom de boas-vindas* diz que acumula com tudo. Esta diz que não. Qual vale?" | RAG no catálogo de regras |
| Lacuna ou sobreposição | "Desconto até R$ 100 e acima de R$ 500. E entre R$ 100 e R$ 500?" | **Código determinístico** sobre a tabela de decisão |
| Dados existentes | "Os pedidos já feitos mudam ou só os novos?" | LLM |
| Erro visível | "Se o pagamento falhar, o que o cliente vê? O pedido fica salvo?" | LLM |
| Permissão | "Quem pode mudar esse desconto?" | LLM |
| Bug já visto | "Um erro parecido aconteceu em *Frete grátis* (fuso horário). Aqui a data é do Brasil ou do servidor?" | RAG no histórico de incidentes da Fênix |

### Como o cliente não técnico interage

- **No máximo 3 perguntas por rodada**, ordenadas por risco.
- **Perguntas por cenário, com opções** (mais fácil que pergunta aberta):
  > 🧑‍⚖️ Se um cliente VIP usar um cupom de 15%, o que acontece?
  > `[Só 10% VIP]` `[Só 15% do cupom]` `[O maior dos dois]` `[Soma: 25%]` `[Não sei, decida você]`
- Cada resposta vira **exemplo** na spec, e cada exemplo vira **teste**.
- **"Não sei, decida você"** gera uma **suposição marcada**, que volta como item obrigatório na validação.
- **Classificação:** 🔴 bloqueante (contradição, lacuna, dinheiro, dado pessoal) impede a construção · 🟡 importante pode virar suposição · ⚪ sugestão pode ser dispensada.
- **Maturidade da spec:** `Rascunho → Clara → Testável → Pronta`. Só vai para construção sem bloqueantes pendentes, ou com o cliente **aceitando o risco explicitamente** (registrado).

### O juiz aprende

1. **Feedback direto:** cada pergunta tem 👍 útil / 👎 irrelevante, que vira dado de **DPO**.
2. **A "pergunta que faltou":** quando um bug chega à produção, a Fênix gera, junto com a correção, a pergunta que teria evitado o bug. Ela vira exemplo de treino e entra no checklist das próximas specs parecidas.
3. **Avaliação na [Arena](README.md#5-arena-evals):** um modelo maior avalia offline se o juiz deixou passar algo, antes de promover um adapter novo.

**O argumento central do produto:** o sistema aprende com os próprios bugs a fazer perguntas melhores antes do próximo.

---

## 7. Canais de on-call plugáveis

Cada agência já tem a sua ferramenta. Na instalação, ela escolhe onde ficam os alertas e as aprovações. O Telegram desenhado na [Fênix](IDEIA-FENIX.md#4-aprovação-por-reação-no-telegram) vira **um adapter entre vários**.

### A porta

O núcleo nunca fala "Slack" ou "Telegram". Ele fala em **eventos** e **decisões**:

```
NÚCLEO (não conhece plataforma)              ADAPTERS
──────────────────────────────               ─────────────────────────────
Eventos que saem:                            ┌─ Telegram  (botões + reação 👍)
 • incidente detectado                       ├─ Slack     (botões + reação)
 • spec aguardando aprovação     ─ porta ─▶  ├─ Discord   (botões)
 • validação aguardando o negócio            ├─ E-mail    (link assinado)
 • status mudou (diagnosticando…)            ├─ Webhook genérico ("outro")
 • PR aguardando merge                       ├─ Estúdio   (sempre ativo)
 • resolvido / falhou / expirou              └─ Teams     (pós-MVP)

Decisões que entram:
 • aprovar · rejeitar · segunda opinião  ◀─ porta ─ cada adapter traduz clique,
 • silenciar · estou vendo                          reação ou link numa Decisão
```

Cada adapter faz quatro coisas:
1. **Monta a mensagem** a partir de um modelo único (título, causa, plano, impacto, opções) no formato da plataforma.
2. **Atualiza a mesma mensagem** com o status.
3. **Recebe a resposta e verifica a assinatura** da plataforma.
4. **Converte numa Decisão padrão:** `{incidente, opção, usuário, canal, horário}`.

Depois disso, tudo é comum a qualquer canal: idempotência, conferência de permissão e o `SendTaskSuccess` que retoma o Step Functions.

**Botões são o mínimo comum** entre as plataformas. Reação de emoji é um recurso extra onde a plataforma permite.

### Matriz de recursos

| Canal | Botões | Reação | Editar mensagem | Verificação | Status |
|---|---|---|---|---|---|
| Telegram | ✅ | ✅ (bot precisa ser admin) | ✅ | header `secret_token` | MVP |
| Slack | ✅ | ✅ | ✅ | assinatura HMAC (signing secret) | MVP |
| Discord | ✅ | ⚠️ exige conexão permanente (gateway) | ✅ | assinatura Ed25519 | MVP, só botões |
| E-mail | link | ❌ | ❌ | link de uso único, assinado e com validade | MVP |
| Webhook genérico | link de retorno | — | — | HMAC com segredo da instalação | MVP |
| Estúdio | ✅ | — | ✅ | sessão Cognito | Sempre ativo |
| **Teams** | ✅ (Adaptive Cards) | ⚠️ | ✅ | token JWT do Bot Framework | **Pós-MVP** |

**Teams fica para depois do MVP:** exige registrar um bot no Azure (Bot Framework) e tem o modelo de interação mais trabalhoso. Entra quando um cliente pagante pedir. Confira os detalhes de cada plataforma na hora de implementar; mudam com frequência.

### Decisões de desenho

1. **O Estúdio é a fonte de verdade; os chats são janelas.** Toda aprovação também pode ser feita no Estúdio. Se o Slack cair, nada trava.
2. **Identidade unificada.** Cada pessoa vincula as contas dela (Slack, Telegram...) por um código enviado em mensagem direta. A lista de quem pode aprovar e os papéis valem em qualquer canal; reação de conta não vinculada é ignorada.
3. **Roteamento por regra:**
   - incidente crítico → canal de on-call dos devs;
   - validação de spec → o dono do negócio, onde ele estiver;
   - sem resposta em X minutos → escala para a próxima pessoa ou outro canal.
4. **Vários canais ao mesmo tempo: o primeiro que decide vence.** Os outros são atualizados com "✅ aprovado por Ana no Slack"; cliques depois disso não fazem nada.
5. **Sem reinventar on-call completo.** Uma tabela simples de "quem está de plantão esta semana" basta para agências pequenas. Quem já usa ferramenta de on-call recebe um adapter para ela.
6. **Bibliotecas de notificação** (Apprise, Novu) resolvem o envio, não a parte difícil (receber a decisão com segurança e retomar o fluxo). Porta própria e enxuta; bibliotecas no máximo para canais só de aviso.

### Ordem de implementação

1. Porta + adapter falso (testes locais e de contrato)
2. Telegram (já desenhado)
3. Slack
4. E-mail e webhook genérico (o "outro" atendido desde o começo)
5. Discord (só botões)
6. **Teams (pós-MVP)**

---

## 8. Bigorna: o harness de desenvolvimento do produto

**O Claude é o seu harness; a Bigorna é o do cliente.** Você usa o Claude Code para construir a casca, o Estúdio, a própria Bigorna e os templates. As features que o cliente pede são implementadas pela **Bigorna**: um harness próprio, enxuto, que roda **na conta do cliente**, funciona com **vários modelos** (via Catraca) e tem os **guardrails de desenvolvimento embutidos**. Assim o custo de IA do cliente fica baixo e previsível, e o seu custo com Claude fica fixo.

```
VOCÊ (constrói o produto)              CLIENTE (usa o produto)
─────────────────────────              ──────────────────────────────────────────
Claude Code                            Bigorna (harness próprio, na conta do cliente)
 • escreve a casca, o Estúdio,          • recebe a spec aprovada + exemplos
   a Bigorna, os templates              • gera o código dentro da stack fixa
 • custo seu, fixo                      • qualquer modelo via Catraca:
                                          Qwen (padrão), Bedrock, chave própria
                                        • guardrails de desenvolvimento embutidos
                                        • custo do cliente, com teto
```

### O que mais barateia: menos LLM, não um LLM mais barato

Como a stack é fixa, boa parte do código **não precisa de IA**:

| Etapa | Quem faz | Custo |
|---|---|---|
| Estrutura do recurso (rota, handler, tabela, permissão, log, métrica, alarme) | **Gerador determinístico** (templates, como um `rails generate`) | ~0 |
| Testes a partir dos exemplos da spec (Dado/Quando/Então) | **Gerador determinístico** + ajuste pequeno da IA | Baixo |
| Regra de negócio em si (o "miolo") | **LLM**, com contexto mínimo e focado | Onde está o custo |
| Correção quando o teste falha | LLM, com limite de tentativas | Controlado |

A IA escreve o miolo e preenche lacunas, não o projeto inteiro. Um modelo pequeno, de preferência um Qwen fine-tunado na stack, dá conta.

### As peças

1. **Loop do agente:** planejar → editar → rodar testes → ler o erro → corrigir, com teto de iterações.
2. **Ferramentas restritas:** ler e editar arquivos (só nas pastas permitidas), buscar no repositório, rodar testes, lint e typecheck, consultar o mapa da stack. **Sem** shell livre e sem internet.
3. **Montador de contexto:** spec + exemplos + mapa do projeto + só os arquivos relevantes. Contexto pequeno = modelo barato e menos erro.
4. **Roteamento pela Catraca:** tarefa simples → modelo pequeno ou fine-tunado; falhou 2 vezes → modelo maior; estourou o orçamento → para e vai para o [kanban de fallback](#kanban-de-fallback-quando-a-ia-não-consegue).
5. **Benchmark na Arena:** um conjunto fixo de tarefas da stack, com testes, roda a cada versão da Bigorna e a cada modelo novo. Mede % de tarefas resolvidas e custo por tarefa. Só promove o que ganha.

### Guardrails de desenvolvimento

| Momento | Guardrail |
|---|---|
| **Antes** | Só roda com spec aprovada (sem 👍 não há tarefa) · orçamento por tarefa (tokens, tempo, dinheiro) |
| **Durante** | Container descartável, sem rede (exceto a API do modelo) e sem credenciais AWS · lista de pastas permitidas; `infra/`, `.github/`, IAM, segredos e a própria casca são proibidos · nenhuma dependência nova sem aprovação do dev · teste primeiro: o teste do exemplo precisa falhar antes e passar depois · limite de tamanho do diff (passou, quebra em atividades menores) |
| **Depois** | Mesma CI de um PR humano (lint, typecheck, testes, `checkov`, varredura de segredos e vulnerabilidades) · verificação de escopo: o diff só toca o que a atividade pediu · registro auditável (prompt, modelo, custo, tentativas, diff) visível no Estúdio · duas aprovações: negócio valida, dev revisa o PR |

### Onde roda (custo do cliente)

- **Execução:** GitHub Actions no repositório do cliente (minutos dele), ou CodeBuild/Fargate na conta dele. Nunca na sua infraestrutura.
- **Modelo:** Qwen barato via API como padrão; Bedrock ou **chave própria** do cliente como opção. Quem quiser pode usar Claude pela API com a própria chave, como modelo "premium". O que não dá é embutir o **Claude Code** no produto.
- **Não treine com saídas do Claude:** os adapters da Bigorna são treinados com tarefas geradas por mutação, PRs aprovados e dados sintéticos de modelos abertos (ver [Forja](IDEIA-FORJA.md)).

### Construir do zero ou partir de um harness aberto?

Existem harnesses open source que funcionam com vários modelos (OpenCode, Aider, OpenHands, Goose, entre outros).

1. **Protótipo:** use um deles por baixo para validar o fluxo rápido. Confira a licença antes de distribuir.
2. **Produto:** escreva o seu. Com a stack fixa você precisa de poucas ferramentas, e o loop próprio deixa guardrails, medição de custo e auditoria **dentro** do harness.

### Por que isso é vantagem competitiva

Quem usa agente genérico paga por modelo grande e contexto enorme. A Bigorna usa **gerador determinístico + contexto pequeno + modelo pequeno fine-tunado**. É isso que torna o preço viável para agência pequena.

---

## 9. Operação contínua

O que vende é a instalação; o que segura o cliente é o que acontece depois.

| Tema | Como |
|---|---|
| **Atualizações da casca** | Canais `estável` e `beta`; a atualização chega como PR na instalação e passa pelo mesmo fluxo (👍 + canário + rollback); você suporta as últimas N versões |
| **Saúde das instalações** | Sinal periódico só com metadados (versão, se o loop funciona, taxa de 👍). Você sabe que uma instalação quebrou antes do cliente reclamar, sem ver dado dele |
| **Diagnóstico** | Comando que gera um pacote de diagnóstico sem dados de negócio, que o cliente decide enviar |
| **Cancelamento** | O app continua no ar; o código está no repositório do cliente. Só a autoevolução para. Derruba a objeção "e se a sua empresa acabar?" |
| **Cobrança** | Modelo provável: agências com licença por app ativo por mês (revendem com margem); gerenciado com licença + infraestrutura repassada; empresas médias com plano anual; opção de AWS Marketplace. **Valores só depois do MVP**, com o custo real medido pela Balança |
| **Proteção** | Open-core: casca básica aberta (marketing e confiança); a parte paga (adapters fine-tunados, templates, Estúdio completo, juiz) sob licença |
| **Responsabilidade** | Na conta do cliente: SLA só da casca, não da infraestrutura dele. Gerenciado: SLA modesto e limitado em contrato. Sempre: nada vai para produção sem aprovação humana, testes verdes e canário com rollback |

---

## 10. Segurança e guardrails

Tudo da [Fênix](IDEIA-FENIX.md#7-guardrails-não-negociáveis) continua valendo (kill switch, scrub de PII, escopo do agente, prompt injection via log, limites diários). O SaaS acrescenta:

- **Isolamento por conta AWS**, sempre. Nunca dados de dois clientes no mesmo banco.
- **Sem acesso permanente** à conta do cliente (BYOC). Suporte só com acesso temporário que o cliente concede.
- **Dados do cliente nunca treinam modelo de outro cliente** sem consentimento explícito. Os adapters distribuídos são treinados com dados sintéticos, mutação e projetos seus.
- **LGPD:** dados pessoais não vão para prompts sem scrub; logs com retenção definida; tudo apagável quando o cliente sai.
- **Webhooks de canal** sempre com verificação de assinatura, idempotência e lista de quem pode aprovar.
- **Prompt injection pelo chat:** o que o cliente escreve é dado da spec, não instrução para o gerador. O juiz e o redator operam com entrada delimitada e testes automatizados de injeção.
- **Código gerado** passa pela mesma CI, linters, `checkov` e testes de qualquer PR humano.

---

## 11. Custos (estimativa grosseira, confira antes de vender)

| Item | Quem paga | Ordem de grandeza |
|---|---|---|
| Infra de um app pequeno (serverless, pouco tráfego) | Cliente | Poucos a algumas dezenas de US$/mês; ~0 com free tier ou créditos |
| IA (juiz, redator, diagnóstico, correção) | Cliente | Varia com o uso; teto mensal configurável |
| Seu plano de controle (licenças, versões, telemetria) | Você | Cabe em serverless, poucos US$/mês no início |
| Seu tempo de suporte | Você | O maior custo real. Por isso: agências técnicas, stack fixa e diagnóstico automático |

A tabela acima é chute. O custo de IA precisa ser **medido**, e é para isso que serve a Balança.

### Auditoria de custo de IA: a Balança

A Balança é a parte da [Catraca](README.md#4-catraca-gateway-de-llm) que registra, confere e explica cada centavo gasto com IA. Três perguntas que ela responde a qualquer momento: **quanto custou, em quê, e se o número bate com a fatura.**

**1. Livro-razão: toda chamada registrada**

Toda chamada de LLM passa pela Catraca e grava uma linha imutável (DynamoDB, com cópia diária em S3):

```
{ horário, instalação, atividade_ou_incidente, etapa (juiz | redator | bigorna | fênix),
  tentativa, modelo, provedor, tokens_entrada, tokens_saída, tokens_cache,
  versão_da_tabela_de_preço, custo_calculado, latência, resultado }
```

- **Chamada sem atividade ou incidente é recusada.** Não existe gasto "órfão".
- A **tabela de preços é versionada** no repositório, com data. O custo é calculado na hora com a versão vigente, então dá para recalcular o passado se o preço estiver errado.

**2. Consolidação: o custo onde ele faz sentido**

- Por **card** (aparece no kanban), por **feature**, por **incidente**, por **etapa** e por **mês**.
- **Desperdício separado:** tentativas que falharam, rodadas descartadas, refazer com modelo robusto. É o número que mostra onde a Bigorna precisa melhorar.
- O **teto mensal** e o **teto por atividade** leem daqui.

**3. Conciliação: o livro bate com a fatura?**

- **Diária:** soma do livro × custo real do provedor (Bedrock pelo Cost Explorer com tags de alocação; APIs externas pela API de uso ou pela fatura mensal).
- **Divergência acima de 5%** abre um alerta e um card: chamada que escapou da Catraca, preço desatualizado ou bug de contagem.

**4. Estimativa × real**

- Antes de rodar, a Balança estima a faixa de custo (p50–p90) com base em atividades parecidas (tamanho da spec, número de exemplos, etapa). É essa estimativa que o gestor vê ao escolher **refazer com modelo robusto**.
- Depois, compara com o real. O erro da estimativa é uma métrica: se ela erra muito, o preço mostrado ao cliente não é confiável.

**5. Relatório de auditoria (mensal, no Estúdio, exportável em CSV)**

- Total por app, etapa e modelo, e custo por **atividade resolvida** (não por chamada).
- As 10 atividades mais caras, com o porquê.
- Quanto foi desperdício e quanto foi fallback.
- Estimativa × real e resultado da conciliação.

**6. Conjunto de avaliação: o custo medido antes de vender**

O livro-razão mede o uso real; o conjunto de avaliação mede **antes**, em condições controladas:
- Um banco fixo de atividades e bugs do [Arquivo](README.md#2-arquivo-o-app-de-referência) (o app teste), cada um com spec, exemplos e testes que definem o resultado esperado.
- Roda na [Arena](README.md#5-arena-evals) a cada versão da Bigorna, do juiz ou da Fênix e a cada modelo novo. Mede **% resolvido sem humano** e **US$ por atividade resolvida**.
- **Regra de promoção:** versão ou modelo novo só entra se não piorar nenhum dos dois além da margem combinada.
- Todo card que vai para o fallback e é resolvido por um dev vira candidato a item novo do banco.

---

## 12. Roadmap

| Fase | O que | Pronto quando |
|---|---|---|
| **0. Núcleo** | [Ordem de construção](README.md#10-ordem-de-construção): Farol, Forja, Arquivo (backoffice), Fênix até N3, Bigorna, **Balança + conjunto de avaliação** | Você direciona o Arquivo como cliente: a Fênix corrige bugs reais com seu 👍 e o custo de IA por atividade está medido |
| **1. Casca** | Separar casca e app; instalar numa **conta AWS vazia** com Terraform, gerando um app exemplo na stack fixa | Uma segunda conta sua (simulando cliente) instalada, atualizada e destruída sem console |
| **2. Estúdio** | Chat → spec com exemplos → juiz (≤3 perguntas, conhece o recorte de escopo) → aprovação; atividades ↔ issues; **Bigorna** implementa (protótipo sobre harness aberto, depois loop próprio); CI roda os testes dos exemplos; validação com preview + checklist + ✅/❌; **kanban de fallback**; custo por card | Um dono de negócio (amigo, familiar) define e valida uma regra sem ver código, e um card que a IA não resolve chega ao dev pelo fallback |
| **3. Canais** | Porta + Telegram, Slack, e-mail, webhook genérico, Discord | A agência escolhe o canal na instalação |
| **4. Parceiros** | 3 a 5 agências parceiras, de graça ou com desconto, em troca de feedback | Uma agência cobra manutenção de um cliente dela usando a casca |
| **5. Gerenciado** | Uma conta AWS por cliente na sua Organization, com transferência de conta | Cliente sem AWS rodando e uma transferência de conta testada |
| **6. Escala** | Empresas médias, plano anual, AWS Marketplace, **Teams**, Azure só com demanda paga | Receita recorrente cobrindo o seu tempo |

**O MVP são as fases 0 a 3:** o ecossistema inteiro do ponto de vista do cliente (instalação, Estúdio, juiz, Bigorna, fallback, Fênix, canais, Balança), restrito a **apps novos de backoffice**. Teams, Azure, modo gerenciado e preço ficam para depois; os valores de cobrança saem do custo medido no MVP.

Dentro da fase 2, a ordem importa: **validação antes do kanban** (o kanban só visualiza estados que já existem; sem validação o ciclo não fecha para o usuário não técnico).

---

## 13. Riscos

| Risco | Mitigação |
|---|---|
| **Escopo grande para um dev sozinho** | Seguir a ordem do roadmap e não paralelizar; uma stack fixa; Teams e Azure fora do MVP |
| Spec ambígua vira bug | Juiz + exemplos como testes + suposições marcadas na validação |
| Preview com dados fictícios realistas | Gerar os dados de teste a partir dos próprios exemplos da spec |
| Testes instáveis tornam os vídeos inúteis | Investir em estabilidade de testes (Playwright com seletores estáveis, dados determinísticos) |
| Custo de IA assusta o cliente | Teto mensal, custo por feature visível, modelo pequeno fine-tunado nas tarefas repetitivas |
| Custo de IA de um agente genérico inviabiliza o preço | Bigorna: gerador determinístico + contexto pequeno + modelo pequeno fine-tunado |
| Concorrência de ferramentas grandes de agentes de código | Diferencial não é o modelo: é stack fixa + validação para não técnico + juiz que aprende com bugs + nicho de agências |
| Responsabilidade por bug em produção | Duas aprovações, canário com rollback, contrato claro |
| IA trava numa atividade e o cliente fica sem resposta | Kanban de fallback: refazer com modelo robusto (preço visível) ou direcionar para um dev, com o trabalho adiantado |
| Cliente pede algo fora do recorte (pagamento, ERP) | O juiz marca 🔴 fora do escopo e sugere o fallback para dev |
| Custo de IA estimado errado vira preço errado | Balança: livro-razão, conciliação com a fatura e conjunto de avaliação antes de definir preço |
| Infra é ponto fraco de quem constrói | Terraform com módulos pequenos e testados, `plan` revisado, IA proibida em `infra/` |
| Suporte às cegas no BYOC | Telemetria opt-in de metadados e pacote de diagnóstico |

---

## 14. Métricas de produto (no Farol)

- **Bugs que escaparam por spec** (a métrica principal do juiz)
- % de atividades que a Bigorna resolve sem humano e custo de IA por atividade
- Perguntas do juiz por spec e taxa de 👎 nelas
- % de suposições que o cliente corrigiu depois
- Tempo de "ideia" até "em produção" por atividade
- % de validações aprovadas na primeira rodada
- MTTR dos incidentes e % de correções que se mantêm por 7 dias
- Custo de IA por feature e por incidente
- % de cards que vão para o fallback, e como saem (modelo robusto × dev × descarte)
- Divergência da Balança com a fatura; erro da estimativa × real; % de desperdício
- Instalações saudáveis × total; versão média atrás da última

---

## 15. Módulos do produto

| Módulo | Papel no SaaS |
|---|---|
| [Farol](README.md#0-farol-fundação-de-conta--observabilidade-de-fábrica) | Módulos de observabilidade da stack fixa e métricas de produto |
| [Forja](IDEIA-FORJA.md) | Adapters fine-tunados para a stack fixa, para a Bigorna e para o juiz |
| Bigorna | O harness que implementa as features do Estúdio e as correções da Fênix |
| [Fênix](IDEIA-FENIX.md) | O ciclo de autocorreção dentro de cada instalação |
| [Catraca](README.md#4-catraca-gateway-de-llm) | Roteamento de modelos, teto de custo e a **Balança** (auditoria de custo de IA) |
| [Arena](README.md#5-arena-evals) | Avaliação do juiz, do redator, da Bigorna e dos adapters antes de cada release |
| [Plantão](README.md#7-plantão-conversa-com-o-incidente) | Conversa com o incidente pelo canal escolhido ("desde quando?") |
| [Arquivo](README.md#2-arquivo-o-app-de-referência) | App teste de backoffice que você direciona: primeiro "cliente", paciente da Fênix, fonte do conjunto de avaliação e demo de vendas |

Por cima desses módulos ficam o Estúdio, o juiz e os canais, que formam a experiência do cliente.