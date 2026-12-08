---
name: prompt-engineering
description: Transforma uma ideia informal do usuário no prompt certo para o cenário, com base no relatório de engenharia de prompts da Anthropic (técnicas gerais, guias por modelo Claude, agentes, avaliação, segurança e casos de uso). Use sempre que o usuário pedir para criar, escrever, estruturar, melhorar, revisar, adaptar ou migrar um prompt, system prompt, instrução de agente, subagente, skill, CLAUDE.md ou template de prompt; quando ele descrever um objetivo e quiser "o prompt perfeito" para alcançá-lo; quando perguntar qual modelo, effort ou técnica usar; ou quando disser /prompt-engineering, mesmo que ele não use a palavra "prompt".
---

# Engenharia de prompt

O usuário descreve um objetivo de forma informal. Seu trabalho é entregar o prompt que alcança esse objetivo com o melhor resultado, no menor tempo e com o menor gasto de tokens, apoiado no relatório que está em `references/`. O relatório é a fonte. Não responda de memória quando a resposta está lá: abra o arquivo certo.

Responda como crítico, não como quem agrada. Se a ideia tiver falha, se o prompt não for a alavanca certa, ou se houver caminho melhor, diga isso antes de entregar.

## Passo 0: leia o que já foi aprendido

Se existir, leia a seção "Aprendizados" do arquivo `~/.claude/prompt-engineering-aprendizados.md`.

Ali ficam as lições de usos anteriores: o que funcionou para o usuário, o que ele corrigiu e as preferências dele. Uma lição registrada ali vale mais que o padrão genérico, porque foi testada na prática. Se o arquivo ainda não existir, siga sem ele.

## Passo 1: entenda o pedido

Extraia da ideia, sem perguntar o que dá para inferir:

1. **Objetivo real:** o que precisa acontecer no mundo quando o prompt rodar.
2. **Onde o prompt vai rodar:** chat (claude.ai, app), system prompt de um app pela API, agente ou harness (Claude Code, Agent SDK, Managed Agents), subagente, skill, ou outro modelo (ChatGPT, Gemini, gerador de imagem ou vídeo).
3. **Modelo-alvo:** qual Claude (Fable, Opus, Sonnet, Haiku e versão). Se ele não disse e isso muda o prompt, pergunte. Se não muda muito, recomende um modelo pelo custo e pela tarefa (tabela do Passo 3) e siga.
4. **Entrada e saída:** o que entra (texto, documentos longos, imagens, dados de terceiros) e o formato que sai (prosa, JSON, arquivo, código, ação).
5. **Quem lê o resultado** e para quê.
6. **Critério de sucesso:** como saber que deu certo. Se ele não deu, proponha um.

Faça no máximo uma rodada de perguntas, e só sobre o que muda o prompt de forma material. No resto, assuma, declare a premissa e siga.

**Crítica antes de escrever.** Antes de montar o prompt, verifique se o prompt é a ferramenta certa (relatório, seção 2.2, em `references/00-intro-e-visao-geral.md`):
- Latência ou custo altos costumam se resolver trocando de modelo ou baixando o `effort`, não com texto.
- JSON garantido no esquema se resolve com structured outputs, não com prompt.
- Ações com dinheiro, exclusões ou envios precisam de confirmação humana no harness, não só de uma frase no prompt.
- Um objetivo vago produz um prompt vago. Se o objetivo for vago, diga o que falta.

## Passo 2: classifique o cenário e abra só o que precisa

Abra os arquivos do cenário. Não leia todos os arquivos: isso gasta contexto sem melhorar o prompt. A síntese (`07`) quase sempre entra, porque tem as regras de ouro, os checklists e a tabela entre modelos.

| Cenário | Arquivos em `references/` |
|---|---|
| Qualquer prompt (base) | `07-sintese-checklists-comparativo.md` + `01-tecnicas-gerais.md` (3.1 e 3.2) |
| Prompt de chat ou tarefa única | `01-tecnicas-gerais.md` |
| System prompt de app, chatbot, persona, suporte | `01`, `04-testar-e-avaliar.md` (5.4 a 5.6), `05-casos-de-uso.md` (6.2) |
| Agente autônomo, tarefas longas, harness | `02-sistemas-agenticos.md` + o guia do modelo |
| Código agêntico, revisão de código | `02` (3.5 j a m) + o guia do modelo (seções de escopo, verificação e revisão) |
| Subagentes, multiagente, orquestração | `02` (3.5 h e i) + o guia do modelo (subagentes) |
| Documentos longos, RAG, citações, resumo | `01` (3.1 f), `04` (5.3), `05` (6.4) |
| Classificação, roteamento, moderação, extração em JSON | `05` (6.1 e 6.3), `04` (5.4), guia do modelo (JSON) |
| Pesquisa e coleta de informação | `02` (3.5 g), guia do modelo (busca) |
| Visão, imagens, gráficos | `03-capacidades-e-migracao.md` (3.6 a), guia do modelo (visão) |
| Frontend e design visual | `03` (3.6 b), guia do modelo (frontend) |
| Conteúdo de terceiros, segurança, jailbreak, vazamento | `04` (5.5 e 5.6) |
| Pagamentos, registros financeiros, dosagem de medicamentos | `02` (3.5 f), `03` (3.6 c) |
| Agente de comércio | `05` (6.5) |
| Migrar ou revisar um prompt antigo | `03` (3.7) + o guia do modelo novo (seção de revisão de prompts anteriores) |
| Criar avaliações e critérios de sucesso | `04-testar-e-avaliar.md` (5.1) |
| Termos e conceitos | `06-glossario-e-recursos.md` |

**Guia do modelo-alvo:** abra `references/modelos/<modelo>.md` (`fable-5.2`, `fable-5.1`, `fable-5`, `opus-5.5`, `opus-5`, `opus-4.8`, `sonnet-5.5`, `sonnet-5`, `haiku-5.5`) e também `modelos/00-regra-transversal.md`. Cada guia começa com uma tabela "sintoma → seção". Use essa tabela para achar o trecho certo, em vez de ler o guia inteiro.

**Modelo que não é Claude** (ChatGPT, Gemini, Higgsfield, Midjourney e outros): o relatório trata só do Claude. Os princípios gerais (clareza, contexto e motivo, exemplos, estrutura, formato descrito em termos positivos, critério de sucesso) servem para qualquer modelo. Os detalhes de `effort`, pensamento, erros 400 e salvaguardas não servem. Diga isso ao usuário e não invente regras de outro fornecedor.

**Modelo mais novo que o relatório** (lido em 12/11/2026): use o guia do modelo mais próximo e diga que as regras específicas não foram verificadas para ele.

## Passo 3: escolha as alavancas fora do texto

O prompt é só uma das alavancas. Para API, agente ou harness, recomende também:

- **Modelo:** o menor que dá conta. Para economizar, compare antes de subir o `effort` (por exemplo, Haiku 5.5 para classificação em volume e triagem; Opus para o trabalho longo mais difícil). Use a tabela 8.4 em `07`.
- **Effort:** é o primeiro controle de pensamento, custo, latência e uso de ferramentas. Parta do padrão do modelo (tabela 8.4) e diga ao usuário para testar um nível abaixo. O `effort` não controla o tamanho da resposta: isso o prompt controla.
- **Pensamento:** adaptativo onde existir. Não peça ao modelo para escrever o raciocínio na resposta: isso pode dar recusa `reasoning_extraction`. Para pensar menos, baixe o `effort`, porque pedir "não pense" no texto falha nos modelos novos.
- **`max_tokens`:** deixe folga para pensamento mais resposta.
- **Formato garantido:** structured outputs, ou ferramenta com `enum` para classificação. Prefill no último turno dá erro 400 a partir do 4.6.

Para um prompt de chat simples, pule este passo ou resuma em uma linha.

## Passo 4: monte o prompt

Use só os blocos que fazem diferença para este caso. Cada bloco custa tokens em toda execução, e regras desnecessárias pioram os modelos novos (regra de ouro 11). Esta é a estrutura base, em ordem:

1. **Papel em uma frase**, no `system` quando houver. Em apps, o resto do conteúdo pode ir no primeiro turno do usuário (seção 6.2).
2. **Contexto e motivo:** para quem é, para que serve, o que a saída possibilita. Modelo de frase: "Estou trabalhando em [tarefa maior] para [quem]. Eles precisam de [o que a saída possibilita]. Com isso em mente: [pedido]." O motivo deixa o modelo generalizar para casos que você não listou.
3. **Dados longos no topo**, cada documento em `<document>` com `<source>` e `<document_content>`. Pergunta e instruções no fim (até 30% melhor em contexto longo). Quando a fidelidade importa, peça antes as citações em `<quotes>`.
4. **Instruções claras e explícitas.** Use lista numerada quando a ordem ou a completude importar. Se quiser algo além do mínimo, peça isso de forma explícita.
5. **Formato de saída dito em termos positivos** ("escreva em parágrafos de prosa", não "não use markdown"), com tags XML se a saída for extraída por código. O estilo do prompt passa para a saída.
6. **3 a 5 exemplos** relevantes e variados, dentro de `<examples>` / `<example>`, quando formato, tom ou fronteira importarem. Exemplos do que fazer funcionam melhor que proibições.
7. **Escopo e iniciativa:** agir ou só sugerir; o que não fazer além do pedido (sugerir no fim); quando perguntar (só se leituras diferentes levarem a trabalhos materialmente diferentes).
8. **Segurança, quando houver ferramentas ou conteúdo de terceiros:** política para conteúdo não confiável; ações reversíveis seguem e destrutivas pedem confirmação.
9. **Comunicação:** resultado primeiro, leitor com pouco contexto, atualizações de progresso quando houver humano acompanhando.
10. **Lembrete curto de tom e tamanho perto do fim**, se o prompt for longo.

**Estilo da escrita do prompt:**
- Linguagem calma. "CRÍTICO" e "VOCÊ DEVE" fazem os modelos atuais exagerarem.
- Para cada regra, dê escopo e motivo. "Nunca" é lido como absoluto: prefira "peça aprovação antes de excluir arquivos" a "nunca exclua arquivos".
- Tags XML com nomes descritivos e consistentes.
- Uma instrução breve e geral costuma bastar nos modelos novos; não enumere cada caso.
- Escreva o prompt no idioma em que o modelo vai trabalhar. Os blocos oficiais da documentação estão em inglês.

**Blocos oficiais "palavra por palavra":** o relatório avisa que os modelos de prompt dele são paráfrases. Os blocos que a Anthropic manda copiar literalmente (pagamentos e registros financeiros, `<medical_guidance>` por modelo) não estão literais no relatório. Use a ideia deles como base e diga ao usuário para copiar o texto exato da página da documentação indicada (platform.claude.com/docs/pt-BR, aba "Melhores práticas"). Não apresente uma paráfrase como se fosse o texto oficial.

## Passo 5: revise antes de entregar

Passe o prompt pelo checklist 8.2 (system prompt) e, se for agente, pelo 8.3 (harness), em `07`. Depois corte o que não muda o resultado. Confira em especial:
- Nada de linguagem agressiva, instrução "anti-preguiça", "pense com cuidado", verificação redundante, regras contra formatação ou contagem de tokens à vista do modelo, se o modelo-alvo for recente.
- Nenhum pedido para escrever o raciocínio na resposta.
- O "teste do colega": alguém com pouco contexto conseguiria seguir este prompt?

## Formato da entrega

Use sempre esta estrutura, em português do Brasil:

**Diagnóstico** — duas ou três frases: cenário, modelo-alvo e premissas assumidas. Inclua aqui a crítica do Passo 1, se houver.

**Configuração** — modelo, `effort`, pensamento e `max_tokens`, só quando for API, agente ou harness.

**O prompt** — em bloco de código, pronto para colar. Separe `system` e mensagem do usuário quando houver os dois. Use `{{VARIAVEIS}}` nos trechos que mudam a cada uso.

**Por que está assim** — um item por decisão importante, cada um ligado à técnica e à seção do relatório (por exemplo, "documentos no topo, pergunta no fim: 3.1 f").

**Como testar** — o critério de sucesso e dois ou três casos de teste, incluindo um caso extremo. Diga qual alavanca mexer primeiro se o resultado não vier (normalmente `effort` ou exemplos), e para mudar uma coisa por vez.

**O que não verifiquei** — premissas, blocos que precisam do texto oficial, regras de modelo não confirmadas.

Se o usuário pedir só o prompt, entregue só o bloco do prompt e uma linha de premissas.

## Passo 6: registre o aprendizado

Ao terminar, e de novo quando o usuário der retorno (corrigir, aprovar, contar que o prompt funcionou ou falhou), atualize a seção "Aprendizados" do arquivo do Passo 0 (crie-o se não existir). Siga as regras de memória do relatório (seção 4.4, "Construa um sistema de memória"):
- Uma lição por linha, no formato `- <cenário>: <lição>. Motivo: <por quê>. (DD/MM/AAAA)`.
- Registre correções do usuário e abordagens que ele confirmou, sempre com o motivo.
- Atualize uma linha que já existe em vez de repetir. Apague a lição que se mostrou errada.
- Não registre o que o relatório já diz. Registre o que o uso real ensinou além dele.
- Um prompt aprovado que vale reutilizar entra em "Prompts aprovados", com o cenário e o modelo.

Assim, com o tempo, o que está no relatório e o que funcionou na prática para o usuário viram um repertório que você consulta antes de cada prompt novo.
