## 3. Melhores práticas de prompting (a referência central)

**Modelos cobertos:** Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6, Sonnet 5.5, Sonnet 5, Sonnet 4.6, Haiku 5.5 e Haiku 4.5.

**Organização da página (em três partes):**
1. Orientações específicas por modelo (onde um modelo se comporta diferente e o que mudar).
2. Técnicas para todos os modelos atuais.
3. Considerações de migração (para prompts vindos de gerações anteriores).

**Regra de uso:** leia primeiro a página do seu modelo, depois as técnicas gerais. Quando uma técnica cita um modelo específico, ela foi **medida naquele modelo** — revalide com suas próprias avaliações antes de aplicá-la a outro.

### 3.1 Princípios gerais

#### a) Seja claro e direto
- O Claude responde bem a instruções **claras e explícitas**. Se quiser que ele vá **além do mínimo**, peça isso explicitamente — não espere que ele infira de um prompt vago.
- **Metáfora central:** trate o Claude como um **funcionário brilhante, mas recém-contratado**, que não conhece suas normas e fluxos. Quanto mais preciso, melhor.
- **Teste-chave ("teste do colega"):** mostre o prompt a um colega com pouco contexto e peça que ele o siga. Se ele ficar confuso, o Claude também ficará.
- Seja específico sobre **formato de saída e restrições**.
- Use **listas numeradas ou marcadores** quando a **ordem ou a completude** das etapas importar.
- **Exemplo (painel de análise):**
  - Menos eficaz: pedir apenas "crie um painel de análise".
  - Mais eficaz: pedir o painel **e** acrescentar que inclua o máximo de recursos e interações relevantes e que vá além do básico, numa implementação completa.

#### b) Adicione contexto (o "porquê")
- Explicar a **motivação** de uma instrução ajuda o Claude a entender o objetivo e a dar respostas mais direcionadas.
- **Exemplo:** em vez de "NUNCA use reticências", explique que a resposta será lida por um motor de *text-to-speech* que não sabe pronunciá-las — por isso nada de reticências.
- **Por que funciona:** o Claude **generaliza a partir da explicação** (passa a evitar outras coisas que o TTS também não pronunciaria).

#### c) Use exemplos (few-shot / multishot)
- Exemplos são **uma das formas mais confiáveis** de controlar formato, tom e estrutura.
- Os exemplos devem ser:
  - **Relevantes** — espelham o caso real.
  - **Diversos** — cobrem casos extremos e variam o bastante para o Claude não captar padrões não intencionais.
  - **Estruturados** — dentro de tags `<example>` (vários dentro de `<examples>`), para separar exemplos de instruções.
- **Quantidade recomendada: 3 a 5 exemplos.**
- Dica extra: peça ao próprio Claude para **avaliar seus exemplos** (relevância e diversidade) ou para **gerar mais exemplos** a partir do seu conjunto inicial.

#### d) Estruture com tags XML
- Tags XML evitam ambiguidade quando o prompt mistura **instruções, contexto, exemplos e entradas variáveis**.
- Envolva cada tipo de conteúdo na sua tag (ex.: `<instructions>`, `<context>`, `<input>`).
- Boas práticas:
  - **Nomes de tags consistentes e descritivos** em todos os prompts.
  - **Aninhe** quando houver hierarquia natural (ex.: `<documents>` contendo vários `<document index="n">`).

#### e) Dê um papel (role prompting)
- Definir um papel no **system prompt** foca comportamento e tom. **Uma única frase já faz diferença** (ex.: "você é um assistente de programação especializado em Python").
- Implementação: parâmetro `system` da Messages API, separado das mensagens do usuário.

#### f) Prompting de contexto longo (entradas > ≈20 mil tokens)
- **Coloque os dados longos no topo** — documentos acima da pergunta, instruções e exemplos.
- **Pergunta no final** pode melhorar a qualidade da resposta **em até 30%** nos testes, sobretudo com vários documentos complexos.
- **Estruture documentos com XML:** cada documento em `<document>` com subtags `<document_content>` e `<source>` (e outros metadados).
  - Estrutura típica: `<documents>` → `<document index="1">` → `<source>nome_do_arquivo</source>` + `<document_content>{{VARIÁVEL}}</document_content>`; depois, a instrução da tarefa.
- **Fundamente em citações:** peça que o Claude **primeiro extraia trechos relevantes** (ex.: em `<quotes>`) e só depois execute a tarefa (ex.: em `<info>`). Isso o faz focar no relevante e ignorar o resto.
  - Exemplo da doc: assistente médico com três documentos (sintomas, prontuário, histórico de consultas) → extrair citações relevantes em `<quotes>` → listar informações diagnósticas em `<info>`.

#### g) Autoconhecimento do modelo
- Para o Claude se identificar corretamente, informe no prompt que ele é o Claude, criado pela Anthropic, e qual é o modelo atual.
- Para apps que escolhem modelos, informe o **modelo padrão e a string exata da API** (ex.: `claude-opus-5-5`).

### 3.2 Saída e formatação

#### a) Estilo de comunicação e verbosidade (modelos recentes)
- **Mais direto e fundamentado:** relatórios de progresso factuais, sem autocelebração.
- **Mais conversacional:** mais fluido, menos mecânico.
- **Menos verboso:** pode pular resumos após chamadas de ferramenta e ir direto para a próxima ação.
- Se quiser mais visibilidade: peça que, ao concluir uma tarefa com ferramentas, ele faça um **resumo rápido do que foi feito**.
- **Exceções:**
  - **Opus 5:** respostas padrão **mais longas**; mudar o *effort* **não** altera de forma confiável o comprimento — peça concisão explicitamente no prompt.
  - **Fable 5.1:** tendência oposta no trabalho agêntico — escreve **menos** atualizações entre ferramentas; peça texto de progresso explicitamente e remova instruções de "seja breve".
  - **Fable 5.2:** ver "Mantenha os usuários informados durante turnos longos" (seção 4.1).

#### b) Controle o formato
1. **Diga o que fazer, não o que não fazer.** Em vez de "não use markdown", diga "sua resposta deve ser em parágrafos de prosa fluida".
2. **Use indicadores de formato em XML.** Ex.: peça as seções em prosa dentro de uma tag como `<smoothly_flowing_prose_paragraphs>`.
3. **Espelhe no prompt o estilo da saída desejada.** O estilo do prompt influencia a resposta: **tirar markdown do prompt reduz markdown na saída.**
4. **Use instruções detalhadas** para preferências finas. A doc traz um bloco-modelo (`<avoid_excessive_markdown_and_bullet_points>`) cujos pontos são:
   - Em relatórios, documentos, explicações técnicas e textos longos, escrever em **prosa clara com parágrafos completos**.
   - Reservar markdown para **código inline, blocos de código e títulos simples** (## e ###); evitar negrito e itálico.
   - **Não usar listas** a menos que (a) os itens sejam realmente discretos e a lista seja o melhor formato, ou (b) o usuário peça lista/ranking.
   - Incorporar itens **dentro das frases**; **nunca** produzir uma série de bullets curtíssimos.
   - Objetivo: texto legível que guia o leitor, sem fragmentar a informação.
   - **Atenção:** no **Fable 5.1**, que já formata menos, esse bloco pode **suprimir estrutura necessária** — remova-o ou troque pela regra curta de "Formatação no chat" (ver 4.2).

#### c) LaTeX
- Modelos recentes usam **LaTeX por padrão** em matemática. Para texto puro: peça explicitamente texto simples, sem LaTeX/MathJax/marcações como `\( \)`, `$` ou `\frac{}{}`, escrevendo matemática com caracteres comuns ("/" para divisão, "*" para multiplicação, "^" para expoente).

#### d) Criação de documentos
- Modelos recentes criam **apresentações, animações e documentos visuais** com bom seguimento de instruções, geralmente utilizáveis de primeira.
- Modelo de pedido: apresentação profissional sobre [tema], com **elementos de design cuidadosos, hierarquia visual e animações** onde fizer sentido.

#### e) Fim das respostas pré-preenchidas (prefill)
- A partir dos **Claude 4.6 e Claude Mythos Preview**, **prefill no último turno do assistente não é suportado** → **erro 400**. Mensagens de assistente em outros pontos da conversa continuam ok; modelos antigos ainda aceitam prefill.
- **Como migrar cada uso de prefill:**

| Uso antigo do prefill | Alternativa atual |
|---|---|
| Forçar formato (JSON/YAML, classificação) | **Structured outputs** (saídas estruturadas) ou simplesmente pedir para seguir o esquema (com novas tentativas). Para classificação: **ferramenta com campo `enum`** contendo os rótulos válidos. |
| Eliminar preâmbulo ("Aqui está o resumo:") | Instrução direta no system prompt: responder sem preâmbulo, sem frases como "Aqui está…", "Com base em…". Ou saída dentro de tags XML, structured outputs ou tool calls. Se escapar, remover no pós-processamento. |
| Contornar recusas indevidas | Não é mais necessário: o Claude recusa de forma mais apropriada; um prompt claro na mensagem do usuário basta. |
| Continuar resposta interrompida | Levar para a mensagem do usuário: informar que a resposta anterior foi interrompida, colar o trecho final e pedir para continuar. Se for tratamento de erro sem impacto de UX, simplesmente repetir a requisição. |
| Hidratação de contexto / consistência de papel | Injetar lembretes no **turno do usuário**; em sistemas agênticos, hidratar via **ferramentas** (por heurística, ex.: nº de turnos) ou durante a **compactação de contexto**. |

### 3.3 Uso de ferramentas

#### a) Seja explícito sobre agir vs. sugerir
- Os modelos seguem instruções com precisão. "Você pode sugerir mudanças?" → ele **sugere** em vez de implementar.
- Para que ele **aja**: "Mude esta função para melhorar o desempenho" / "Faça estas edições no fluxo de autenticação".
- **Bloco para proatividade (`<default_to_action>`)** — ideia: por padrão, **implementar** em vez de só sugerir; se a intenção estiver ambígua, **inferir a ação mais útil** e seguir, usando ferramentas para descobrir detalhes em vez de adivinhar.
- **Bloco para cautela (`<do_not_act_before_instructions>`)** — ideia: não implementar nem alterar arquivos sem instrução clara; diante de ambiguidade, **informar, pesquisar e recomendar**; editar só quando explicitamente pedido.
- **Opus 4.5/4.6** são mais responsivos ao system prompt: linguagem agressiva antiga ("CRÍTICO: você DEVE usar esta ferramenta…") agora causa **acionamento excessivo**. Solução: **suavizar** ("Use esta ferramenta quando…").

#### b) Chamadas de ferramentas em paralelo
- Modelos recentes já paralelizam: buscas especulativas simultâneas, leitura de vários arquivos de uma vez, comandos bash em paralelo (o que pode até gerar gargalo no sistema).
- Com prompt, a taxa de paralelismo sobe para **≈100%**. Bloco `<use_parallel_tool_calls>` — ideia: se não houver dependência entre chamadas, fazer **todas em paralelo** (ex.: ler 3 arquivos = 3 chamadas simultâneas); se uma depender do resultado de outra, fazer **em sequência**; **nunca usar placeholders nem adivinhar parâmetros**.
- Para **reduzir** paralelismo: pedir execução **sequencial**, com pausas breves entre etapas, por estabilidade.
- **Fable 5.1 em loops longos:** enviar a instrução de paralelismo como **mensagem de sistema com escopo de turno** após cada rodada de resultados (ver 4.2).

### 3.4 Pensamento e raciocínio

#### a) Pensamento excessivo / minuciosidade excessiva
- **Opus 4.6** explora muito no início (sobretudo em *effort* alto) e pode coletar contexto demais sem ser pedido. Ajustes:
  - Trocar padrões genéricos ("use [ferramenta] por padrão") por orientação direcionada ("use [ferramenta] **quando** melhorar sua compreensão do problema").
  - **Remover excesso de prompting**: frases como "em caso de dúvida, use [ferramenta]" causam acionamento excessivo.
  - Usar **effort menor** como alternativa.
- Para conter raciocínio longo: instruir a **escolher uma abordagem e se comprometer**, só revisitando decisões diante de informação nova que contradiga o raciocínio; se estiver entre duas abordagens, escolher uma e ir até o fim (dá para corrigir depois).
- **Limite rígido de custo:** *extended thinking* com `budget_tokens` ainda funciona em Opus 4.6 e Sonnet 4.6, mas está **descontinuado**; em **Claude 4.7+**, `budget_tokens` → **erro 400**. Prefira **reduzir o effort** ou usar **`max_tokens`** como teto com pensamento adaptativo.

#### b) Pensamento adaptativo e intercalado
- **Claude 4.6+ e Mythos Preview:** *adaptive thinking* (`thinking: {type: "adaptive"}`) — o Claude decide **quando e quanto** pensar.
- **Pensamento sempre ativo (único modo adaptativo):** Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5 e Opus 5.5.
- A quantidade de pensamento depende de **dois fatores: o parâmetro `effort` e a complexidade da consulta**. Consultas fáceis → resposta direta.
  - **Exceção:** Fable 5.2 e Mythos 5.2, com effort **high ou superior**, pensam antes de quase todas as respostas.
- Nas avaliações internas, **adaptativo > estendido** de forma confiável — recomenda-se migrar.
- Use adaptativo para cargas **agênticas**: ferramentas em várias etapas, código complexo, loops longos.
- Orientação útil após ferramentas: pedir que ele **reflita sobre a qualidade dos resultados** e planeje o próximo passo antes de agir.
- Se ele pensa **demais** (comum com system prompts grandes): instruir que o pensamento adiciona latência e só deve ser usado quando melhora de verdade a resposta (problemas multietapas); **na dúvida, responder direto**.
  - **No Fable 5.2 isso não funciona** em medium+: **reduza o effort** em vez disso.
- **Migração de código:** antes `thinking={"type":"enabled","budget_tokens":10000}`; depois `thinking={"type":"adaptive"}` + `output_config={"effort":"high"}`.
- **Padrões quando o parâmetro `thinking` é omitido:**
  - Opus 4.6 a 4.8 e Sonnet 4.6 → pensamento **desativado**.
  - Opus 5, Sonnet 5.5, Sonnet 5, Haiku 5.5 → pensamento **ativado por padrão** (a resposta pode começar com blocos `thinking`: selecione blocos por **`type`**, não por posição, e reserve espaço em `max_tokens`).
  - Opus 5 e Haiku 5.5 → só dá para desativar com effort **high ou menor**.
  - Sonnet 5.5 → configuração mínima é **`between_tools`**, aceita com effort high ou menor.
  - Fable 5.x/Mythos 5.x e Opus 5.5 → **sempre ativo**, independentemente do parâmetro.

**Dicas de pensamento:**
- **Prefira instruções gerais a passos prescritivos.** "Pense minuciosamente" costuma render raciocínio melhor do que um plano passo a passo escrito à mão — o raciocínio do Claude frequentemente supera o que um humano prescreveria.
- **Multishot funciona com pensamento:** exemplos resolvidos moldam como ele raciocina. Estruture cada exemplo como **problema → método → resposta esperada**.
- **CoT manual como alternativa** (pensamento desligado): peça para pensar antes de responder e colocar a resposta final em `<answer>`.
  - **Mas:** em Fable 5.2, 5.1, 5, Opus 5.5, Opus 5 e Sonnet 5.5, **confie no pensamento nativo** (com effort menor se custo/latência importarem). Pedir para escrever o raciocínio na resposta (ex.: em `<thinking>`) **pode ser recusado** (categoria `reasoning_extraction`).
- **Peça autoverificação:** "Antes de terminar, verifique sua resposta contra [critérios]". Funciona bem em código e matemática.
  - **Exceção Opus 5:** já se verifica bem sozinho; instruções herdadas causam **verificação excessiva** → **remova-as**.
- **Opus 4.5 com pensamento desligado** é sensível à palavra "think": prefira "consider", "evaluate", "reason through".

