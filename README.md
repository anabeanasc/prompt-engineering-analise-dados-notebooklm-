# Prompt Engineering para Análise de Dados: da Planilha ao Insight sem Código

> Desafio de Projeto — Bootcamp Bradesco (GenAI, Dados & Cyber) | DIO
> Caderno Temático construído no **NotebookLM**, documentado neste repositório.

---

## 📌 Contexto e Objetivos

Este projeto nasceu do módulo de **Engenharia de Prompt** do bootcamp e foi pensado para resolver um problema real e recorrente em pequenos e médios negócios: **a falta de um analista de dados dedicado**.

Muitos empreendedores têm planilhas de vendas, estoque ou clientes, mas não sabem como extrair insights delas — e, quando tentam usar IA generativa para isso, esbarram em respostas genéricas, números inventados (alucinações) ou conclusões pouco confiáveis para embasar decisões de negócio.

O objetivo deste caderno temático foi **entender, testar e documentar técnicas de prompt engineering aplicadas especificamente à análise de dados**, respondendo a três perguntas centrais:

1. Como estruturar um prompt para que a IA analise dados de negócio de forma útil e não genérica?
2. Quais técnicas reduzem alucinações quando a IA trabalha com números?
3. Como transformar isso em um processo replicável, que qualquer pessoa sem conhecimento técnico consiga aplicar?

**Objetivos de estudo:**
- Compreender frameworks de estruturação de prompt (PACIF, R-A-I-N, PIVO)
- Entender e aplicar técnicas de mitigação de alucinação (Chain of Thought, Few-Shot, Tree of Thoughts)
- Consolidar tudo em um template de prompt reutilizável para análise de planilhas, sem necessidade de programação

---

## 📚 Curadoria de Fontes

Foram selecionadas e carregadas no NotebookLM 5 fontes abertas, combinando documentação técnica oficial sobre prompt engineering com fontes em português sobre riscos e limitações de LLMs em contextos analíticos:

| # | Fonte | Tipo | Foco |
|---|-------|------|------|
| 1 | [Prompt Engineering Overview — Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) | Documentação oficial | Técnicas e critérios de sucesso em prompt engineering |
| 2 | [Interactive Prompt Engineering Tutorial — Anthropic (GitHub)](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Tutorial prático | Exercícios guiados de estruturação de prompt |
| 3 | [Effective Context Engineering for AI Agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Artigo técnico | Curadoria de contexto e exemplos para tarefas complexas |
| 4 | [Modelos Determinísticos e Estocásticos em IA — Data Science Academy](https://blog.dsacademy.com.br/modelos-deterministicos-e-estocasticos-em-ia-entendendo-diferencas-e-riscos-dos-llms-parte-2/) | Artigo (PT-BR) | Por que LLMs alucinam e riscos em decisões críticas |
| 5 | [Desafios e Estratégias para Mitigação de Alucinações em LLMs — DIO](https://www.dio.me/articles/desafios-e-estrategias-para-mitigacao-de-alucinacoes-em-llms-locais-offline-39599fbb6b00) | Artigo (PT-BR) | RAG, engenharia de prompt e validação humana como mitigação |

### 🔎 Fonte adicional via NotebookLM Discover Sources

Além da curadoria manual, explorei o recurso **Discover Sources** do NotebookLM, que usa IA para buscar e sugerir fontes na web a partir da descrição de um tema — uma forma de usar a própria IA como ferramenta ativa de curadoria, e não só de resposta.

**Prompt utilizado no campo "Descreva algo que você gostaria de aprender":**
```
Prompt engineering aplicado à análise de dados para profissionais
sem experiência em programação: técnicas de estruturação de prompts
para extrair insights de planilhas e dados de negócio usando IA
generativa, incluindo boas práticas para reduzir alucinações e
respostas incorretas em contextos analíticos.
```

**Observação crítica:** o Discover Sources sugere até 10 fontes da web que **não passam por curadoria prévia minha** antes de aparecerem — diferente das fontes que eu escolho manualmente. Isso reforça que, mesmo usando IA para descobrir conteúdo, a validação crítica humana continua sendo indispensável antes de incorporar qualquer fonte ao caderno.

---

## 🔧 Engenharia de Prompts e "Cicatrizes"

Esta seção documenta as perguntas estratégicas testadas no NotebookLM, as respostas obtidas (com base nas 5 fontes carregadas) e as dificuldades/aprendizados de cada teste — o chamado *troubleshooting*.

### Pergunta 1 — Prompt aberto (linha de base)

**Prompt testado:**
> "Como usar IA para analisar dados?"

**Resposta obtida (resumo):** o NotebookLM apontou que o passo fundamental é transformar raciocínio analítico em instruções estruturadas, e não fazer perguntas genéricas. Trouxe três frameworks de estruturação de prompt — **PACIF** (Papel, Ação, Contexto, Intenção, Formato), **R-A-I-N** (Role, Aim, Input, Numeric Target, Format) e **P-I-V-O** — além de técnicas de mitigação de erro como Few-Shot, Chain of Thought, ajuste de temperatura e Tree of Thoughts.

**Cicatriz:** essa pergunta ampla serviu como mapa geral do assunto, mas a resposta ainda era teórica demais para aplicação imediata — confirmando a hipótese de que perguntas vagas geram respostas genéricas, mesmo com boas fontes.

---

### Pergunta 2 — Prompt com contexto de negócio real

**Prompt testado:**
> "Sou dono de um pequeno negócio sem analista de dados. Tenho uma planilha de vendas mensais com colunas de produto, quantidade, valor e região. Como devo estruturar um prompt para pedir à IA que identifique padrões de queda ou crescimento nas vendas?"

**Resposta obtida (resumo):** a IA recomendou aplicar o framework **PACIF** na prática, entregando um modelo completo com Papel ("Analista de Vendas Sênior"), Ação, Contexto, Intenção e Formato de saída (tabela + bullet points). Reforçou o uso de **delimitadores** (aspas triplas ou tags XML como `<dados>`) para separar instrução de dado bruto, e recomendou cuidado com dados sensíveis (LGPD) ao usar IA pública.

**Cicatriz:** comparado à Pergunta 1, a diferença de utilidade foi enorme — dar contexto específico (tipo de negócio, colunas da planilha, ausência de analista) fez a IA sair do genérico e entregar um prompt pronto para copiar. Confirma que **contexto > pergunta ampla**.

---

### Pergunta 3 — Foco em redução de alucinação

**Prompt testado:**
> "Quais técnicas de prompt engineering as fontes recomendam especificamente para reduzir alucinações quando a IA está analisando dados numéricos ou gerando insights de negócio? Cite pelo menos 3 práticas concretas."

**Resposta obtida (resumo):** três técnicas centrais foram detalhadas — **Chain of Thought** (força raciocínio deliberado, "Sistema 2" em vez de "Sistema 1" automático), **Few-Shot Prompting** (exemplos de entrada/saída como âncoras lógicas) e **Tree of Thoughts** (exploração de múltiplos caminhos de raciocínio com backtracking). Como práticas complementares, apareceram Role Prompting, ajuste de Temperatura próximo de zero e uso de delimitadores de contexto.

**Cicatriz:** a dificuldade aqui foi perceber que simplesmente *pedir* para a IA "não alucinar" não é uma técnica — é preciso uma estrutura (como o Chain of Thought) que force a exposição do raciocínio, permitindo *validar* onde o erro entrou, caso exista.

---

### Pergunta 4 — Chain of Thought aplicado a decisão de negócio

**Prompt testado:**
> "Como posso estruturar um prompt que peça à IA para 'pensar passo a passo' antes de recomendar uma ação de negócio baseada em dados, em vez de dar direto uma conclusão?"

**Resposta obtida (resumo):** a IA sugeriu incluir a instrução explícita de raciocínio passo a passo dentro do campo "Ação" do PACIF, além de usar tags como `<raciocinio>` e `<recomendacao>` para separar processo de conclusão. Para casos mais críticos, indicou a técnica avançada de **Tree of Thoughts**, pedindo múltiplas hipóteses de interpretação antes de escolher a linha de raciocínio mais robusta.

**Cicatriz:** o principal aprendizado foi que "pedir para a IA mostrar o trabalho" não é só sobre transparência — é uma ferramenta de **validação**: se o raciocínio exposto tiver um erro lógico, isso fica visível antes da conclusão final, mesmo que a resposta pareça convincente.

---

### Pergunta 5 — Consolidação em template reutilizável

**Prompt testado:**
> "Com base em tudo que discutimos, crie um template de prompt genérico e reutilizável que qualquer pequeno empresário sem conhecimento técnico possa usar para analisar uma planilha nova, incluindo instruções para reduzir alucinação e pedir explicação do raciocínio."

**Resposta obtida:** um template completo estruturado em Papel, Contexto, Dados (com delimitadores), Ação com regras de Chain of Thought, Intenção e Formato de saída — incluindo a instrução crítica de que a IA deve dizer "não tenho dados suficientes" em vez de inventar números quando houver incerteza.

**Cicatriz:** essa foi a pergunta mais valiosa do processo — forçar a IA a **sintetizar** tudo o que foi discutido nas perguntas anteriores em um artefato prático testou se ela realmente "aprendeu" o contexto acumulado da conversa, e não só respondeu a perguntas isoladas.

---

### 📋 Tabela-resumo dos testes

| # | Prompt testado | O que esperava | O que a IA respondeu | Dificuldade / Cicatriz | Ajuste feito |
|---|---|---|---|---|---|
| 1 | "Como usar IA para analisar dados?" | Visão geral prática | Visão teórica ampla (frameworks + técnicas) | Resposta genérica demais para aplicar direto | Adicionar contexto de negócio real (Pergunta 2) |
| 2 | Prompt com cenário de planilha de vendas | Prompt pronto para copiar | Modelo completo no framework PACIF | Nenhuma — validou a hipótese de que contexto específico gera resposta acionável | Usar esse padrão como base para os próximos testes |
| 3 | Técnicas para reduzir alucinação | Lista de práticas concretas | CoT, Few-Shot, Tree of Thoughts + práticas complementares | Perceber que "pedir para não alucinar" não é técnica suficiente | Buscar técnicas estruturais (CoT) na próxima pergunta |
| 4 | Estruturar CoT para decisão de negócio | Prompt que force raciocínio antes da conclusão | Instrução explícita + uso de tags `<raciocinio>`/`<recomendacao>` | Entender que expor raciocínio serve para validação, não só transparência | Incorporar tags de separação no template final |
| 5 | Consolidar tudo em template reutilizável | Prompt genérico e replicável | Template completo com regras anti-alucinação | Testar se a IA sintetiza contexto acumulado da conversa | Usar este template como entregável do miniguia |

---

## 🎓 Miniguia de Estudo

### 📝 Resumo Estruturado

Analisar dados de negócio com IA generativa deixou de exigir conhecimento em programação — mas exige **engenharia de prompt**. O processo eficaz segue três camadas:

1. **Estruturação do pedido:** usar frameworks como **PACIF** (Papel, Ação, Contexto, Intenção, Formato) transforma perguntas vagas em instruções acionáveis. Definir um papel ("Analista de Vendas Sênior") reduz respostas genéricas; definir formato de saída (tabela, bullet points) economiza retrabalho.

2. **Controle de qualidade e redução de alucinação:** como os modelos de IA são probabilísticos, eles podem gerar números ou conclusões que não existem nos dados originais. As técnicas mais eficazes para mitigar isso são:
   - **Chain of Thought** — forçar a IA a expor o raciocínio passo a passo antes da conclusão
   - **Few-Shot Prompting** — fornecer exemplos reais de entrada/saída como âncora
   - **Tree of Thoughts** — para decisões complexas, explorar múltiplas hipóteses antes de concluir
   - **Delimitadores** (`<dados>`, aspas triplas) — separar claramente instrução de dado bruto
   - **Temperatura baixa** — quando disponível, deixa a resposta mais determinística

3. **Validação humana:** nenhuma dessas técnicas substitui a checagem final por uma pessoa. A IA amplia a capacidade analítica, mas decisões de negócio críticas devem sempre confirmar os números principais na fonte original.

---

### 📖 Glossário

| Termo | Definição |
|---|---|
| **Prompt Engineering** | Prática de estruturar instruções para IA generativa de forma a obter respostas mais precisas, relevantes e confiáveis |
| **Alucinação** | Quando a IA gera informações ou números que parecem plausíveis, mas não existem nos dados fornecidos |
| **Chain of Thought (CoT)** | Técnica que instrui a IA a expor o raciocínio passo a passo antes de dar a conclusão final |
| **Few-Shot Prompting** | Fornecer exemplos de entrada e saída desejada dentro do prompt, para "ensinar" o padrão esperado à IA |
| **Tree of Thoughts (ToT)** | Técnica avançada em que a IA explora múltiplos caminhos de raciocínio e descarta os inconsistentes (backtracking) |
| **PACIF** | Framework de estruturação de prompt: Papel, Ação, Contexto, Intenção, Formato |
| **R-A-I-N** | Framework de estruturação de prompt: Role, Aim, Input, Numeric Target, Format |
| **Delimitadores** | Marcadores (como tags XML ou aspas triplas) usados para separar instruções de dados brutos dentro de um prompt |
| **Temperatura** | Parâmetro que controla o grau de aleatoriedade da resposta da IA; valores baixos geram respostas mais determinísticas |
| **RFV (Recência, Frequência, Valor)** | Técnica de segmentação de clientes com base no comportamento de compra |
| **Discover Sources** | Recurso do NotebookLM que usa IA para buscar e sugerir fontes da web a partir da descrição de um tema |

---

### 🔁 Prompts Reutilizáveis

#### 1. Template principal — Análise de planilha (uso geral)

```
Papel: Atue como um Analista de Dados Sênior especializado em
estratégia para pequenos negócios.

Contexto: Sou proprietário de uma empresa no setor de [Descreva
seu ramo, ex: Pet Shop]. Preciso que você analise os dados da
planilha abaixo, que contém as seguintes colunas: [Liste os nomes
das colunas, ex: Data, Produto, Valor, Região].

Dados: <dados> [Cole aqui os dados da sua planilha ou faça o
upload do arquivo] </dados>

Ação e Regras de Raciocínio (Chain of Thought): Antes de apresentar
as conclusões, você deve pensar passo a passo expondo sua lógica
de análise. Siga estas etapas obrigatoriamente:
1. Verifique a integridade dos dados e aponte se houver anomalias
   ou valores que pareçam erros.
2. Realize os cálculos intermediários necessários (médias, somas,
   variações percentuais).
3. Identifique os 3 padrões mais relevantes de crescimento ou queda.

Atenção: Se houver qualquer dúvida sobre a precisão de um dado ou
se a informação não estiver clara, não invente números. Diga
explicitamente "Não tenho dados suficientes para afirmar X".

Intenção: O objetivo final é identificar oportunidades de aumento
de lucro e riscos de perda de vendas para o próximo mês.

Formato de Saída: Estruture sua resposta em:
- Resumo do Raciocínio: breve explicação de como você chegou aos números
- Tabela de Insights: colunas "Padrão Identificado", "Impacto no
  Negócio" e "Ação Recomendada"
- Lista de Próximos Passos: sugestões práticas para implementar amanhã
```

#### 2. Prompt rápido — Identificar padrões de venda

```
Atue como meu analista de vendas. Analise estes dados mensais:
[cole aqui seus dados ou descreva colunas + primeiras 5 linhas].
Identifique quais produtos e regiões tiveram maior crescimento e
quais tiveram as quedas mais acentuadas. Pense passo a passo na
sua análise e me entregue um relatório executivo curto, focando em
decisões de negócio. Se algum dado parecer inconsistente, me avise.
```

#### 3. Prompt de verificação anti-alucinação

```
Antes de responder, verifique se cada número que você vai citar
está literalmente presente nos dados fornecidos entre as tags
<dados></dados>. Se não estiver, não o mencione — diga que não há
informação suficiente. Ao final, liste separadamente quais
conclusões são fatos extraídos diretamente dos dados e quais são
interpretações ou hipóteses suas.
```

---

## Cuidados Importantes (aprendizados transversais)

- **LGPD:** nunca insira dados sensíveis (CPF, nomes completos de clientes, endereços) em ferramentas de IA pública sem anonimizar antes.
- **Validação humana:** trate a IA como um assistente que amplia a análise, não como substituto de decisão — sempre confira os números principais na fonte original antes de agir sobre eles.
- **Curadoria crítica:** mesmo fontes descobertas via IA (como o Discover Sources do NotebookLM) precisam de validação humana antes de serem incorporadas como referência.

---

## 🛠️ Ferramentas utilizadas

- [NotebookLM](https://notebooklm.google.com) — construção do caderno temático e testes de prompt
- [GitHub](https://github.com) — documentação e portfólio deste projeto

---

*Projeto desenvolvido como parte do Bootcamp Bradesco (GenAI, Dados & Cyber) na plataforma DIO.*
