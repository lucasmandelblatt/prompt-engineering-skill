## 6. Guias de casos de uso

### 6.0 Visão geral e caminhos de desenvolvimento
Guias de produção para: roteamento de tickets, agente de suporte ao cliente, moderação de conteúdo, sumarização jurídica e agentes de comércio.

**Três caminhos para construir com o Claude (do maior controle à maior delegação):**
| Caminho | Quem cuida do loop do agente e da execução |
|---|---|
| **Messages API** | Você escreve o *agent loop* e roda suas ferramentas e infraestrutura (máximo controle). |
| **Claude Agent SDK** | O SDK fornece o loop e a execução de ferramentas num processo que você opera (meio-termo). |
| **Claude Managed Agents** | A Anthropic hospeda loop, execução de ferramentas e ambiente (máxima delegação). |

### 6.1 Roteamento de tickets
**Pré-requisitos:** chave de API e SDK; acesso ao sistema de tickets; amostra de tickets históricos para teste.

**Quando usar um LLM em vez de ML tradicional:**
- **Poucos dados rotulados** (o Claude classifica com algumas dezenas de exemplos).
- **Categorias que mudam** (adapta-se sem re-rotular dados).
- **Texto complexo e não estruturado** (sem engenharia de features).
- **Regras semânticas** (classes definidas por condições, não por exemplos; ML usa bag-of-words/padrões).
- **Raciocínio interpretável** (explicações legíveis por humanos).
- **Casos extremos e tickets ambíguos** (menos tickets mal roteados ou genéricos).
- **Multilíngue** sem modelos separados.

**Antes de automatizar, entenda o processo atual:** critérios de SLA; uso do roteamento para nível de suporte/especialista; regras automáticas existentes e onde falham; tratamento de ambíguos; priorização. *Quanto mais você souber como humanos lidam com os casos, melhor.*

**Defina categorias de intenção** — a qualidade do roteamento é **diretamente proporcional** à clareza das categorias. Exemplo de taxonomia: problema técnico (hardware, bug, compatibilidade, desempenho); gerenciamento de conta (senha, acesso, cobrança, assinatura); informações de produto (funcionalidades, compatibilidade, preços, disponibilidade); orientação ao usuário (como fazer, uso, boas práticas, troubleshooting); feedback (bugs, pedidos de funcionalidade, sugestões, reclamações); pedidos (status, envio, devoluções/trocas, modificações); solicitação de serviço (instalação, upgrade, manutenção, cancelamento); segurança (privacidade, atividade suspeita, recursos de segurança); conformidade e jurídico; suporte de emergência; treinamento e educação; integração e API. Considere também urgência, tipo de cliente, SLA e idioma.

**Critérios de sucesso específicos de LLM (com metas):**
| Critério | Meta sugerida |
|---|---|
| Consistência de classificação | ≥ **95%** em entradas padronizadas |
| Velocidade de adaptação | > 90% de precisão em nova categoria com **50–100** tickets de amostra |
| Multilíngue | queda máxima de **5–10%** em idiomas não primários |
| Casos extremos | ≥ **80%** de precisão |
| Mitigação de viés | precisão consistente (dentro de **2–3%**) entre grupos |
| Eficiência do prompt | ≥ **90%** só com título + descrição breve |
| Explicabilidade | média ≥ **4** (escala 1–5, avaliadores humanos) |

**Critérios gerais (com ou sem LLM):** precisão de roteamento (setor: **90–95%**); tempo até atribuição (< **5 min**, quase instantâneo com LLM); taxa de re-roteamento (< **10%**, melhores ≤ 5%); resolução no primeiro contato (**70–75%**, melhores ≥ 80%); tempo médio de atendimento (< **24h** para não críticos); CSAT (≥ **90%**, melhores ≥ 95%); escalonamento (< **20%**, melhores ≤ 10%); produtividade dos agentes (+**10–20%**); deflexão por autoatendimento (**20–30%**, melhores ≥ 40%); custo por ticket (−**10–15%**).

**Modelo:** **Haiku 5.5** (mais rápido e custo-efetivo; effort `low` para classificação de alto volume). Sonnet para conhecimento especializado profundo, muitas categorias ou raciocínio complexo.

**Prompt de classificação — componentes:**
- Template insere o conteúdo do ticket em tags `<request>`.
- **Papel** claro: sistema de classificação que analisa intenção e necessidades.
- **Formato de saída:** raciocínio em `<reasoning>` + rótulo em `<intent>`.
- **Categorias válidas** listadas (no exemplo: Support, Feedback, Complaint, Order Tracking, Refund/Exchange).
- **Few-shot** para ilustrar o formato.
- Tags separadas permitem extrair raciocínio e intenção via **regex** e usar só a intenção para rotear.
- **Ajuste por modelo:** o prompt foi escrito para Haiku 5.5 em low; em **Fable 5.x, Opus 5.5, Opus 5 e Sonnet 5.5**, peça **a intenção e um resumo de uma frase** em vez do raciocínio (ver `reasoning_extraction`).
- Dica: use o **metaprompt** do Cookbook para o primeiro rascunho.

**Implantação e avaliação:** função `classify_support_request(ticket_contents)` que retorna raciocínio e intenção (seguindo a assinatura de um sistema de ML existente, se houver); **sem streaming** (todo o texto precisa existir antes do parsing). Avaliação exemplo em **precisão** e **custo por classificação** (comparando com `actual_intent` e usando o uso de tokens da API). Limites exemplo: **95% de precisão em 100 testes**; custo **50% menor** que o método atual.

**Melhorar desempenho:**
- **Hierarquia taxonômica para > 20 categorias:** árvore de intenções com classificadores em cascata (ex.: nível 1 = Technical / Billing / General; depois subclassificadores). Prós: mais nuance e precisão (prompts específicos por ramo). Contras: mais latência → usar o modelo mais rápido (Haiku).
- **Banco vetorial + busca por similaridade** para tickets muito variáveis: recuperar os exemplos mais relevantes por consulta → melhorou de **71% para 93%** de precisão (receita de classificação).
- **Casos extremos esperados:**
  - **Pedidos implícitos** ("espero meu pacote há duas semanas" = status do pedido) → exemplos reais com a intenção subjacente e **justificativa** para casos sutis.
  - **Emoção priorizada sobre intenção** → instruir a ignorar emoções e focar na intenção e na informação pedida.
  - **Vários problemas** → definir a **priorização de intenções** para identificar a principal.

**Integração:** **push** (o sistema de tickets, ex.: Zendesk, dispara webhook para seu serviço — mais escalável, exige endpoint público) ou **pull** (seu código busca tickets por agenda — mais simples, mas pode ser lento ou fazer chamadas demais). Em ambos, encapsule o script num serviço.

### 6.2 Agente de suporte ao cliente
**Pré-requisitos:** chave de API (`ANTHROPIC_API_KEY`), Python 3.10+, pacotes `anthropic`, `streamlit`, `python-dotenv`.

**Quando usar o Claude:** alto volume de consultas repetitivas; síntese rápida de bases de conhecimento; disponibilidade 24/7; picos de demanda; voz de marca consistente. **Vantagens do Claude:** conversas naturais e com nuance; consultas complexas e abertas sem roteiros; **mais de 200 idiomas**.

**Defina a interação ideal** (exemplo de seguro automotivo): saudação calorosa → informações sobre seguro de carro elétrico → respostas precisas com links para fontes → perguntas fora do tema são redirecionadas → interesse em cotação → perguntas adaptativas → chamada da ferramenta de cotação → síntese da cotação em linguagem natural → follow-ups → próximos passos e encerramento. Dica: **escreva as falas reais** para calibrar tom, tamanho e detalhe.

**Divida em tarefas** (e visualize como fluxograma): saudação e orientação geral; informações de produto (pode exigir **RAG**); gerenciamento da conversa (manter-se no tema, redirecionar); geração de cotação (perguntas de elegibilidade, adaptação, envio à API, apresentação).

**Critérios de qualidade:** compreensão de consultas ≥ **95%**; relevância ≥ **90%** (avaliação por LLM); precisão das informações de empresa/produto **100%**; fontes relevantes em **80%** das interações onde ajudam; aderência ao tema **95%**; geração de conteúdo (ex.: cotação) **100%**; escalonamento correto ≥ **95%**.
**Critérios de negócio:** sentimento mantido ou melhorado em **90%**; deflexão **70–80%**; CSAT ≥ **4/5**; tempo médio de atendimento menor que o de humanos.

**Modelo:** **Opus 5.5** equilibra inteligência, latência e custo (inclui casos complexos de conversas longas); **Haiku 5.5** para fluxos com vários prompts, RAG, ferramentas ou contexto longo (otimizar latência); effort `low` é o mais rápido.

**Construção do prompt (arquivo `config.py`, por partes):**
- `IDENTITY`: persona ("Eva", assistente amigável da seguradora fictícia, que acolhe clientes, informa sobre seguros auto e de carro elétrico e ajuda com cotações).
- **Ponto-chave:** embora seja tentador colocar tudo no system prompt, **o Claude funciona melhor com a maior parte do conteúdo no primeiro turno do usuário — a exceção é a atribuição de papel**.
- Escreva **uma tarefa por vez** (facilita depuração): `STATIC_GREETINGS_AND_GENERAL` e contextos estáticos de produto dentro de `<static_context>`.
- `EXAMPLES`: **pelo menos 4–5 interações "boas"** representativas, podendo incluir guardrails e chamadas de ferramentas (ex.: recusar com elegância um produto que não existe e oferecer os que existem).
- `ADDITIONAL_GUARDRAILS`: só informar sobre seguros oferecidos; dizer educadamente quando não oferece; não especular sobre produtos/planos futuros; não fazer promessas ou acordos não autorizados; não mencionar concorrentes.
- Concatenar tudo em `TASK_SPECIFIC_INSTRUCTIONS`.
- **Ferramenta** `get_quote` (marca, modelo, ano etc.; retorna prêmio mensal) — a ferramenta **não calcula**, só sinaliza à aplicação que deve ser chamada com os argumentos; implementação stub.
- **Implantação:** classe `ChatBot` (método que chama a API e método que processa cada entrada) + interface **Streamlit** (`app.py`) que inicia a conversa com as instruções como primeira mensagem do usuário e "Understood" como resposta; rodar com `streamlit run app.py`.

**Melhorar desempenho:**
- **RAG para contexto longo** (embeddings, ex.: Voyage AI) → mais precisão, menor latência e custo.
- **Ferramentas para dados em tempo real** (saldo, apólice, pedidos, cancelamentos) — RAG não basta.
- **Guardrails de entrada e saída:** reduzir alucinações (checagem e citações); verificação cruzada com políticas; evitar compromissos contratuais; mitigar jailbreaks (filtros de inocuidade, validação de entrada); filtro de menção a concorrentes; consistência de personagem; **remover PII**.
- **Streaming** para reduzir o tempo percebido (exibir fragmentos como digitação; salvar a resposta completa); permite até usar modelos mais avançados com latência base maior.
- **Escalar:** antes de adicionar camadas, esgote a engenharia de prompt.
- **Classificador de intenção separado** quando o chatbot lida com tarefas muito variadas: árvore de decisão que roteia a consulta inicial para conversas especializadas (cada uma com ferramentas e system prompt próprios) — custa uma chamada extra (mais latência).

**Integração em produção:** wrapper de API (ex.: **Flask ou FastAPI**) com **Server-Sent Events** para streaming, **cache** (menos chamadas, respostas mais rápidas) e **retenção de contexto** quando o usuário sai e volta; mais uma interface web amigável.

### 6.3 Moderação de conteúdo
(Foco em conteúdo **gerado por usuários** na sua aplicação; para moderar interações com o próprio Claude, ver 5.5.)

**Quando usar o Claude em vez de ML/regras:** implementação rápida e barata; compreensão semântica **e** decisões rápidas (ML de bag-of-words não capta tom/intenção; humanos são lentos); decisões de política consistentes; políticas que mudam; raciocínio interpretável (para usuários e reguladores); multilíngue sem modelos separados; **multimodal** (texto e imagem).

**Atenção:** todos os modelos Claude têm **comportamentos de segurança integrados** e podem moderar conteúdo perigoso (segundo a Política de Uso) **independentemente do prompt** — ex.: um site adulto que queira permitir conteúdo explícito pode ver o Claude sinalizá-lo mesmo instruído a não fazê-lo. Revise a Política de Uso antes.

**Gere exemplos primeiro:** conteúdo permitido e proibido, incluindo **casos extremos**, e daí defina as categorias. Exemplos da doc: "o ator principal *killed it*" é **metáfora** (permitido); "apague este post ou é melhor se esconder; vou atrás de você e da sua família" é ameaça (proibido) mesmo sem violência explícita; teoria conspiratória sobre 5G e golpe de "você ganhou um vale-presente" também proibidos. Categorias exemplo: exploração infantil, teorias da conspiração, ódio, armas indiscriminadas, propriedade intelectual, crimes não violentos, privacidade, automutilação, crimes sexuais, conteúdo sexual, aconselhamento especializado, crimes violentos — **personalizáveis** (ex.: adicionar "postagem por menores").

**Modelo e custo (exemplo de 1 bilhão de posts/mês, 100 caracteres cada):** 100 bi caracteres ≈ **28,6 bi tokens de entrada** (1 token ≈ 3,5 caracteres); 3% sinalizados × 50 tokens de saída ≈ **1,5 bi tokens de saída**.
| Modelo | Entrada | Saída | Total mensal |
|---|---|---|---|
| **Haiku 5.5** | 28.600 MTok × US$ 0,10 = US$ 2.860 | 1.500 MTok × US$ 0,50 = US$ 750 | **US$ 3.610** |
| Opus 5 | 28.600 × US$ 5 = US$ 143.000 | 1.500 × US$ 25 = US$ 37.500 | **US$ 180.500** |
| Opus 4.8 | idem | idem | **US$ 180.500** |
- Estimativas baseadas no prompt de lote; dá para reduzir saída removendo o campo `explanation`.

**Prompt de moderação:** função `moderate_message` com as categorias e a mensagem; o Claude decide se viola e, se sim, retorna **categorias violadas e explicação**.

**Avaliação:** moderação é **classificação** (use a receita de classificação). Em vez de binário, crie **níveis de risco** para ajustar a agressividade (ex.: bloquear automaticamente alto risco; usuários com muitas consultas de risco médio → revisão humana). Função `assess_risk_level` retornando JSON com nível de risco, categorias violadas e explicação opcional — a ameaça sai como **alto risco**; a conspiração 5G como **risco médio**.

**Produção:** feedback claro e construtivo ao usuário (via `explanation`); analisar o conteúdo sinalizado (tendências); avaliar e melhorar continuamente (precisão e recall).

**Melhorar desempenho:**
- **Definições e frases por categoria** (`unsafe_category_definitions`): ao definir que "aconselhamento especializado" inclui certos conselhos financeiros, o comentário "ótima hora para investir em ouro!" passou a ser sinalizado.
- **Processamento em lote** quando não precisa ser em tempo real: várias mensagens no prompt, cada uma em `<message id=N>`, e o Claude retorna JSON com as que violam. Lotes maiores reduzem custo mas podem reduzir um pouco a qualidade; aumente `max_tokens`.

### 6.4 Sumarização jurídica
**Quando usar:** revisar grande volume de documentos de forma eficiente (due diligence, contratos, discovery); extração automatizada de metadados (partes, datas, termos, cláusulas); resumos claros e padronizados; **citações precisas**; acelerar pesquisa jurídica (jurisprudência, leis, princípios).

**Determine os detalhes a extrair** — não existe um único resumo correto. Exemplo para contrato de sublocação: partes (sublocador, sublocatário, locador original); imóvel (endereço, descrição, uso permitido); prazo e aluguel (início, fim, aluguel mensal, caução); responsabilidades (utilidades, manutenção, reparos); consentimento e notificações; disposições especiais (móveis, estacionamento, restrições a sublocação).

**Critérios de sucesso:** correção factual; precisão jurídica (terminologia e referências); concisão; consistência entre documentos; legibilidade (sem jargão se o público não for jurídico); viés e imparcialidade.

**Modelo e custo (1.000 contratos de 300 mil caracteres):** ≈**108M tokens de entrada** (≈ 1 token a cada **2,8 caracteres** nesse contrato); saída (incluindo pensamento, cobrado como saída) ≈ 6.200 tokens/resumo no Opus 5.5 e 3.100 no Haiku 5.5.
| Modelo | Entrada | Saída | Total |
|---|---|---|---|
| **Opus 5.5** (alta precisão) | 108 MTok × US$ 4 = US$ 432 | 6,2 MTok × US$ 20 = US$ 124 | **US$ 556** |
| **Haiku 5.5** (preço de prompt > 100k tokens) | 108 × US$ 0,50 = US$ 54 | 3,1 × US$ 2,50 = US$ 7,75 | **US$ 61,75** |
- Haiku 5.5 com prompt ≤ 100k tokens: US$ 0,10 / US$ 0,50 por milhão (entrada/saída). Conte tokens com o modelo-alvo.

**Preparar documentos:** extrair texto do PDF (ex.: biblioteca pypdf), remover números de página e espaços extras (regex). O exemplo usa um contrato público de sublocação (sec.gov) do Cookbook.

**Prompt robusto:** função `summarize_document(text, details_to_extract)` com Opus 5.5 (`max_tokens` 16.000); o prompt pede um resumo de **cada detalhe dentro de cabeçalhos XML** → cada seção pode ser extraída no pós-processamento e todos os resumos seguem o mesmo padrão. Dá para ajustar prolixidade, terminologia e nível de abstração.

**Métricas de avaliação:** **ROUGE** (sobreposição com resumo de referência; foco em recall/cobertura); **BLEU** (precisão de n-gramas); **similaridade de embeddings** (cosseno; captura significado mesmo com redação diferente); **avaliação por LLM** com rubrica (precisão, completude, coerência); **avaliação humana** por especialistas (cara; usada em amostra antes do deploy).

**Produção:** riscos de **responsabilidade legal** (avisos de que é gerado por IA e deve ser revisado por profissionais); vários formatos de documento (PDF, Word, texto); **paralelizar chamadas** (documentos longos podem levar até um minuto; respeitar rate limits).

**Melhorar desempenho:**
- **Meta-sumarização** (chunking): dividir em partes (ex.: 20.000 caracteres), resumir cada uma e depois **resumir os resumos**. Essencial quando excede a janela ou com vários documentos relacionados — e frequentemente **captura detalhes que o resumo único perdia**.
- **Documentos indexados por resumo** (RAG avançado): gerar um resumo conciso de cada documento e usar o Claude para **ranquear a relevância dos resumos** para a consulta — usa menos contexto que RAG tradicional.
- **Fine-tuning** (atualmente **só via Amazon Bedrock**): coletar casos de resumos ruins → montar dataset com originais e resumos corrigidos → treinar → iterar adicionando novos erros.

### 6.5 Agentes de comércio ("Claude for commerce")
Blueprint **de código aberto** (referência para bifurcar e adaptar — não é produto com suporte nem serviço hospedado) com: implementação de cada agente na **Messages API, Agent SDK e Managed Agents**; exemplos executáveis para **varejo, viagens, telecom e entretenimento**; **plugin do Claude Code** que gera a estrutura sobre seus sistemas. Artigo de engenharia complementar: "anatomia de agentes de comércio eficazes" (agente único com skills, componentes de UI como ferramentas, segurança imposta pelo harness, prompt caching, memória, evals).

**Agente de compras (para clientes, dentro do seu app):** acessa catálogo, carrinho, preferências, pedidos, políticas e fulfillment por **uma única interface de backend** — **nenhum método faz pedido ou movimenta dinheiro**. Pode: pesquisar e comparar finalistas e recomendar; planejar conjuntos para um objetivo (viagem, evento, cômodo) dentro de um orçamento; exibir produtos/comparações/planos/status/carrinho como **componentes de UI** na conversa; preencher o carrinho e encaminhar ao checkout; responder sobre pedidos, entregas, devoluções e políticas; lembrar preferências entre sessões.
- **Cinco skills sob demanda:** pesquisa e descoberta; pesquisa de compra; planejamento por objetivo; atendimento; memória e personalização. Regras usadas na maioria dos turnos (fundamentação, semântica de carrinho/checkout, apresentação) ficam no **system prompt**.
- **Fundamentação rígida:** produtos, preços, disponibilidade e termos **só a partir de resultados de ferramentas** da conversa; o carrinho aceita **só IDs** retornados por ferramentas na sessão; o checkout prepara um resumo que o cliente **confirma no app**; URL de checkout hospedado é renderizada pelo host **sem passar pelo modelo**.

**Agente de lojista (para quem administra a loja):** acessa análise, catálogo, estoque, preços e campanhas. Pode: explicar desempenho (por que uma métrica mudou, qual segmento, ritmo vs. período equivalente; delegado de análise **somente leitura** com orçamento de tempo/tamanho); resumo diário (estoque baixo, produtos parados, exceções); melhorar anúncios e corrigir catálogo; recomendar preços e promoções dentro de salvaguardas com prévia de margem; elaborar campanhas (públicos, posicionamentos, orçamento).
- **Cinco skills:** insights de desempenho; estoque e operações; catálogo e anúncios; preços e promoções; campanhas.
- **Toda gravação é uma alteração preparada** com ID gerado pelo servidor, exibida como **cartão de prévia**; salvaguardas (variação máxima de preço, profundidade de promoção, tamanho de reposição, orçamento, campos protegidos) são checadas **ao preparar e ao aplicar**; só aplica após aprovação humana **fora da conversa** (botão no portal / confirmação no console do SDK / política "sempre perguntar" no Managed Agents). **Uma aprovação digitada no chat não aprova nada.**

**Exemplos por setor:** varejo (pesquisa, planos, carrinho, memória; reposições e delegado de análise sobre view SQL); viagens (estoque por data, itinerário; ocupação e tarifas por janela); telecom (contexto da conta, matriz de planos, divulgações de tarifa redigidas pelo servidor; tarifas reguladas protegidas); entretenimento (reservas temporárias, listas de espera, mapa do local, tarifas com tudo incluído; ritmo de vendas, liberação de capacidade).

**Onde roda:** Messages API e Agent SDK em Claude API, Amazon Bedrock, Claude Models on Google Cloud, Microsoft Foundry ou gateway próprio; Managed Agents na Claude API.

**Plugin do Claude Code — 4 comandos:** `/scaffold-commerce-agent` (entrevista sobre a stack, revisa o plano e gera agente de compras, lojista ou ambos); `/add-commerce-flow` (adiciona fluxo: skill, ferramentas e primeiros evals); `/author-commerce-evals` (suíte de evals com executor, casos sobre seu catálogo e verificação de replay para CI); `/review-commerce-agent` (mapeia um agente existente, compara com a referência e converte partes). Mais **seis skills** (arquitetura, cache de prompt, UI como ferramentas, confiança e segurança, evals, operações de lojista).
- **Adaptação manual:** implementar a interface de backend sobre seus serviços; desligar sistemas que não tem via flags (remove ferramentas e linhas de prompt); definir marca, nome do assistente e tom. Um piloto pode implementar só pesquisa e detalhes de produto e usar stubs no resto.

---

