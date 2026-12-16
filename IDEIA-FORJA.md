# Forja: onde os modelos são servidos e forjados

> A IA que **o produto usa** é Qwen com adapters próprios: self-hosted no seu
> ambiente e, nas instalações, via API barata, Bedrock ou servidor do cliente. O
> Claude é o **seu harness de desenvolvimento** (é com ele que você escreve o
> produto), mas não roda dentro dele.
>
> A Forja tem duas metades:
> - **Servir**: rodar modelos Qwen localmente com API compatível com OpenAI.
> - **Forjar**: fine-tuning de modelos Qwen pequenos para as tarefas dos outros
>   módulos (Fênix, juiz, Bigorna, Catraca), distribuídos às instalações como adapters.

## 1. Política de modelos

| Papel | Quem | Por quê |
|---|---|---|
| **Construir o código** do produto | Claude Code (harness de desenvolvimento) | É sua ferramenta de trabalho |
| **IA dentro do produto** (runtime) | Qwen com adapters próprios | Barato, privado e especializado na stack fixa |
| **Fallback e professor** | Qwen via API barata (tiers "Flash"/"Plus"; centavos por milhão de tokens) | Quando o local não dá conta, e para gerar dados de treino e julgar |
| **Dados de treino** | O próprio produto (mutação, decisões humanas) + Qwen grande como professor | Ver a observação abaixo |

> **Atenção com dados de treino.** Os termos da Anthropic restringem usar saídas
> do Claude para desenvolver outros modelos. Por padrão, **não use** o que o
> Claude gera como dado de treino. Os dados vêm dos projetos (mutações, suas
> correções, resultados da Arena) e de um Qwen grande como professor. Os
> modelos abertos da Qwen são, na maioria, Apache 2.0; os maiores têm licença
> própria. Confira a licença de cada modelo.

Toda chamada de IA passa pela **Catraca**, que escolhe entre: Qwen pequeno local
→ Qwen maior local → Qwen via API. A Catraca mede custo e acerto de cada um.

## 2. Catálogo por papel

As versões da Qwen mudam rápido (Qwen3.5, 3.6, 3.8, 4…) e as fontes divergem
sobre nomes e tamanhos. A tabela fala em **tamanho e tipo**. Escolha a versão
atual na organização `Qwen` do Hugging Face no dia em que começar.

| Papel | Tipo de modelo Qwen | Onde roda | Usado em |
|---|---|---|---|
| Classificadores (roteador, triagem) | denso pequeno, ~0,5–1B, fine-tunado | CPU local | Catraca, Fênix |
| Embeddings e reranking | Qwen Embedding / Reranker pequenos | CPU local | Arquivo, Catraca, Plantão |
| Chat, extração, escrita de spec | denso ~7–9B em Q4, fine-tunado | GPU local (8 GB+) ou CPU lenta | Arquivo, Fênix, Plantão |
| Visão / OCR | multimodal pequeno | GPU local | Arquivo |
| Agente de código (fix) | Qwen Coder / MoE com poucos parâmetros ativos (~3B ativos) | GPU local se couber; senão API | Fênix |
| Professor e juiz | Qwen grande (tier Max/Plus) | API barata | Arena, geração de dados |
| Fallback | Qwen tier Flash | API barata | Catraca |

Modelos **MoE com poucos parâmetros ativos** (ex.: 35B no total, 3B ativos) são
ótimos para máquina local: a velocidade é próxima de um modelo de 3B, mas eles
precisam de RAM/VRAM para os 35B. Esse trade-off pesa na escolha do hardware.

## 3. Metade 1: Servir

| Etapa | O que fazer | O que valida |
|---|---|---|
| 1 | Ollama com 2–3 modelos Qwen + Open WebUI | o básico funcionando |
| 2 | Página de benchmark: tokens/s, tempo até o primeiro token, memória, acerto | medir antes de opinar |
| 3 | llama.cpp direto: quantizações GGUF (Q4, Q5, Q8), contexto, KV cache, saída com gramática/JSON schema | o que o Ollama esconde |
| 4 | **Worker SQS**: consome as filas da AWS, chama o modelo, devolve o resultado | arquitetura híbrida sem porta aberta |
| 5 | **Adapters LoRA servidos**: uma base Qwen, vários adapters (llama.cpp `--lora`, vLLM com LoRA) | servir vários modelos fine-tunados com a memória de um |
| 6 | vLLM (GPU própria ou alugada por hora) com 10 clientes simultâneos | batching e throughput |

## 4. Metade 2: Forjar (fine-tuning)

### A escada

Cada degrau só vale se ganhar do anterior **na Arena**. Começar pelo degrau 1 é
obrigatório: é a linha de base.

| Degrau | Técnica | Onde aparece | Lição |
|---|---|---|---|
| 1 | Prompt + few-shot | todas as tarefas | a linha de base que o fine-tuning precisa superar |
| 2 | Mais contexto / RAG | Arquivo, Fênix | muitas vezes resolve sem treinar nada |
| 3 | **SFT com LoRA** em modelo de ~0,5–1B | roteador da Catraca, triagem da Fênix | primeiro fine-tune; barato e roda em CPU |
| 4 | **QLoRA** em modelo de ~7–9B | extrator do Arquivo, escritor de spec | fine-tune "de verdade" numa GPU grátis |
| 5 | **DPO** com suas correções | escritor de spec | aprender preferência: "a spec que eu editei é melhor que a original" |
| 6 | **Destilação** Qwen grande → Qwen pequeno | ferramentas do Plantão | um modelo pequeno imitando um grande numa tarefa estreita |
| 7 | **Rejection sampling** | agente de fix | treinar só com as tentativas que passaram nos testes |
| 8 | Quantização pós-treino | todos | quanto o Q4 estraga do que você treinou |

### As tarefas

| # | Tarefa | Projeto | Base | Técnica | De onde vêm os dados | Métrica na Arena |
|---|---|---|---|---|---|---|
| 1 | Roteador "o pequeno dá conta?" | Catraca | ~0,5–1B | SFT LoRA (classificação) | Arena: em quais prompts o modelo pequeno acertou | acurácia + % de economia |
| 2 | Triagem de erro (severidade, componente) | Fênix | ~0,5–1B | SFT LoRA | incidentes gerados por mutação (rótulo conhecido) | F1 |
| 3 | Extrator de documentos | Arquivo | multimodal pequeno | QLoRA com visão | correções feitas na UI de revisão | acerto por campo |
| 4 | Escritor de spec | Fênix | ~7–9B | QLoRA SFT → DPO | incidentes por mutação (causa conhecida) + suas edições nas specs | % de specs com causa correta |
| 5 | Uso de ferramentas | Plantão | ~7–9B | SFT de tool calling (destilação) | trajetórias do Qwen grande, validadas automaticamente | % de chamadas corretas |
| 6 | Agente de fix (avançado) | Fênix | Coder | SFT com rejection sampling | rodadas da Arena que passaram nos testes | % de fix aceito |

### A fábrica de dados: incidentes por mutação

O maior problema de fine-tuning é ter dados rotulados. Aqui eles saem de graça:

```
código do Arquivo ──► mutmut (Python) / Stryker (JS) gera milhares de mutantes
        │               (troca > por >=, remove um if, apaga um campo…)
        ▼
para cada mutante: roda os testes + um replay de requisições reais (anonimizadas)
        │
        ├── não quebrou nada observável → descarta
        └── quebrou → captura stack, logs e trace do erro
                       │
                       ▼
       exemplo de treino: (contexto do erro) → (causa = o diff do mutante,
                                                 fix = o diff reverso, spec esperada)
```

Cuidados:
- **Separe treino e teste por módulo**, senão o modelo decora o arquivo.
- Os **bugs plantados à mão** (catálogo da Arena) nunca entram no treino: são a prova final.
- Mutantes são bugs "fáceis". Misture com bugs reais que a Fênix encontrar e você corrigir.

### O flywheel: o modelo também evolui

É aqui que a ideia de software autoevolutivo chega ao modelo:

```
Fênix escreve spec ──► você aprova ou edita ──► par (original, editada) vai para o dataset
        ▲                                                   │
        │                                                   ▼
Catraca promove o adapter ◄── Arena aprova ◄── retreino mensal (SFT + DPO)
   (canário de 10% do tráfego, rollback se a nota cair)
```

O modelo é tratado como código: versão, teste (Arena), deploy progressivo
(Catraca) e rollback.

### Onde treinar (sem gastar)

| Opção | Serve para | Custo |
|---|---|---|
| Google Colab (GPU T4 grátis, ~15 GB) | SFT/QLoRA até ~9B com Unsloth | grátis, com limites de sessão |
| Kaggle (cota semanal de GPU grátis, 2×T4) | QLoRA de modelos maiores, sessões mais longas | grátis |
| Sua GPU | tudo que couber; iteração rápida | grátis |
| Mac com MLX-LM | LoRA em modelos pequenos e médios | grátis |
| RunPod / Vast por hora | modelos grandes, vLLM, testes de throughput | alguns dólares por experimento |

A AWS free tier **não** tem GPU para treino. Os datasets e adapters ficam no
Hugging Face Hub (repositório privado, grátis) ou no S3 (centavos).

### Ferramentas

- **Unsloth**: fine-tuning rápido com pouca memória, notebooks prontos para Qwen, exporta GGUF e LoRA.
- **Hugging Face TRL + PEFT**: `SFTTrainer`, `DPOTrainer`, LoRA/QLoRA "na mão" (vale fazer uma vez sem Unsloth para entender).
- **LLaMA-Factory / Axolotl**: treino por arquivo de configuração.
- **MLflow** (self-hosted) ou **Weights & Biases** (plano pessoal): acompanhar experimentos.
- **mutmut / Stryker**: gerar os mutantes.

## 5. MLOps: o modelo em produção

| Peça | Implementação | AWS free tier |
|---|---|---|
| Dataset versionado | Hugging Face datasets (privado) ou DVC | — |
| Experimentos | MLflow local ou W&B | — |
| Registro de modelos | tabela `modelos`: base, adapter, versão, nota na Arena, status | DynamoDB |
| Gate de qualidade | Arena roda no CI; só promove se ganhar da versão atual | GitHub Actions |
| Deploy progressivo | Catraca manda 10% do tráfego para o adapter novo e compara | Lambda + DynamoDB |
| Observabilidade do modelo | acerto, latência, tokens/s e taxa de fallback para a API, por versão | CloudWatch (EMF) |

## 6. Critérios de "ficou bom"

- Tabela própria: melhor Qwen para a sua máquina, por papel, com tokens/s e acerto.
- **Roteador fine-tunado** (~1B) ganha do few-shot e reduz chamadas de API em 40%+.
- **Escritor de spec fine-tunado** (~7–9B local) chega a pelo menos 90% da nota do Qwen grande via API na Arena, a custo zero.
- DPO com suas correções melhora a nota em relação ao SFT puro (ou você sabe explicar por que não melhorou).
- Um adapter novo passa por Arena → canário → promoção sem você mexer em nada além de aprovar.