### 4.1 Claude Fable 5.2 (e Mythos 5.2)

**Diagnóstico rápido — "o que você observa → qual seção ler":**

| Sintoma | Seção |
|---|---|
| Não sabe qual effort usar, ou pedidos fáceis demoram a começar | Calibre o esforço |
| Turno termina antes de concluir o trabalho | Conclua a tarefa inteira |
| Agente de código copia código existente ou relata problemas sem corrigir | Diga a quem pertence o código |
| Turnos agênticos longos parecem silenciosos | Mantenha os usuários informados |
| Inicia mais subagentes do que precisa | Defina expectativas para subagentes |
| Pede aprovações desnecessárias ou deixa de fazer trabalho rotineiro | Evite que a cautela se acumule |
| Prompt/skills/harness escritos para Fable 5.1 ou Opus 5.5 | Revise prompts e harnesses anteriores |
| Usuários leem relatórios finais/passagens de trabalho | Torne os relatórios fáceis de acompanhar |
| `stop_reason: "refusal"` | Recusas de salvaguarda |

**Aviso técnico importante:** faça alterações de system prompt/ferramentas **apenas em conversas novas**. No Fable 5.2, uma requisição que **falha na verificação de prefixo** recebe **erro 400** (ex.: retomar conversa armazenada após mudar `system`, `tools` ou mensagem anterior). Para mudar instruções no meio da conversa, coloque-as **no turno mais recente** ou anexe uma **mensagem de sistema no meio da conversa**, onde disponível.

#### Calibre o esforço
O effort controla **quanto pensa, quantas ferramentas chama, quanto dura o turno e quantos tokens usa**. Ajuste-o junto com o prompt. **Comece em `high`** (padrão na API). Os níveis têm a mesma ordem entre modelos, mas a quantidade de pensamento por nível varia — **refaça a varredura** em vez de reaproveitar a do Fable 5.1/Opus 5.5.

| Nível | Uso indicado |
|---|---|
| `low` | Interações rápidas, tarefas bem especificadas, alto volume (ex.: subagentes rápidos). Em código, o 5.2 em low ficou perto do que o 5.1 fazia em esforços maiores. |
| `medium` | Programação interativa, chat, trabalho de conhecimento do dia a dia. |
| `high` | Código difícil, pesquisa, trabalho agêntico, execuções longas sem supervisão (turnos visivelmente mais lentos que medium). |
| `xhigh` | O trabalho agêntico/de código mais difícil, **onde você mediu ganho**; leve melhora interna, muito mais tokens. |
| `max` | Medir o teto do modelo ou tarefas raras sem limite de tempo/tokens (problemas abertos: descoberta científica, matemática). |

- **A maior parte do ganho vem de `high`.** Medium→high melhora a maioria das avaliações, mas custa mais — **desça para medium sempre que as avaliações se mantiverem**. Acima de high, ganhos irregulares.
- Em low/medium agêntico, adicione o texto de "Conclua a tarefa inteira" (mais chance de parar cedo).
- Em high+, ele pensa antes de quase toda resposta, **até uma saudação** → use effort menor nesses turnos; pedir "responda direto sem deliberar" **não funciona** em medium+.
- **Effort quase não muda o tamanho da resposta** — use prompt para tamanho e tom.
- **Combine níveis:** planejar em medium e subir o effort para a parte longa sem supervisão. Para trocar no meio da conversa mantendo o cache: **"Esforço por mensagem"** (beta, cabeçalho `mid-conversation-output-config-2026-07-01`); sem isso, mudar o effort de topo pode invalidar o cache.

#### Conclua a tarefa inteira
- Em tarefas longas, o 5.2 às vezes encerra o turno **listando o que falta, oferecendo-se para continuar ou parando num obstáculo comum** (ex.: timeout) — mais em low/medium.
- Ideia do bloco "Finishing work" para o system prompt:
  - Não parar enquanto deve trabalho pedido; ser persistente.
  - Notas de status e perguntas sobre decisões abertas são bem-vindas, mas **seguir com o que não depende da resposta**.
  - Se perceber que está convidando o usuário a redirecionar ou se oferecendo para esperar, **seguir para a próxima parte**.
  - Obstáculos comuns (erros, timeouts, arquivos travados, resultados vazios, ferramentas falhando): **diagnosticar** e, se não forem bloqueios reais, contornar (esperar e tentar de novo, corrigir a requisição, usar outra ferramenta/fonte).
  - **Bloqueios deliberados** (arquivo marcado para não mexer, acesso negado de propósito, guardrail de segurança): respeitar, relatar com clareza e buscar outro caminho seguro.
  - Parar antes de concluir raramente se justifica; isso **não** dispensa confirmação para ações arriscadas/destrutivas.
- **Resultados medidos:** em sessões reproduzidas de um produto de programação em medium, sessões que terminaram com trabalho inacabado continuável caíram **para cerca da metade**; sumiram quase todos os finais "posso continuar?", mas **não** os que listam o que falta e param. Tokens de saída **+≈30%**.
- Como ele passa a perguntar menos, **mantenha sua própria etapa de confirmação** para ações arriscadas/irreversíveis.

#### Aprovações
- Ao mandar continuar, **diga exatamente o que quer** ("Sim, rode a migração no banco de staging") em vez de "vai" ou um joinha.
- Regras de aprovação no system prompt devem ser **específicas**. Teste: uma regra listando "enviar mensagens para pessoas fora desta conversa" como algo que exige aprovação fez o modelo deixar de fazer **≈metade** das solicitações rotineiras a colegas (em simulações sem ninguém para aprovar).

#### Diga a quem pertence o código
- O 5.2 presta muita atenção à **propriedade do código**. Sem menção (ou se o código é "de outra pessoa"), tende a **acrescentar à estrutura existente**, mesmo duplicando. Se o prompt diz que o código é **dele**, consolida duplicações e às vezes corrige coisas relacionadas sem pedido.
- Frase recomendada (ideia): "você é o dono e mantenedor de longo prazo desta base de código, e o design é decisão sua".
- **Efeito medido:** consolidou código duplicado em **<10%** das execuções sem a frase vs. **≈75%** com ela. Custo: tokens de saída **+70–80%**, mudanças não pedidas (testes, documentação), às vezes alterando comportamento de recurso existente; o resumo de PR frequentemente omitia pequenas mudanças → **revise o diff**.
- **Não use** a frase quando o usuário é o dono e quer mudança mínima. Uma regra de escopo (ex.: "sem refatorações de passagem") **não anula** a frase: mesmo com ela, consolidou em mais da metade das execuções.

#### Mantenha os usuários informados durante turnos longos
- O 5.2 às vezes escreve pouco texto entre ferramentas e pode fazer a primeira chamada **sem dizer o que vai fazer**.
- **Primeiro, verifique o cliente:** as atualizações entre ferramentas voltam como **blocos `thinking` de progresso**. Com o padrão `thinking.display: "omitted"`, ficam vazias → um cliente que só renderiza blocos `text` parece silencioso. Use `display: "updates"` (beta, cabeçalho `thinking-display-updates-2026-08-18`) para um resumo curto de cada atualização, ou `"summarized"` (atualizações + raciocínio resumido), e renderize os blocos `thinking` não vazios.
- **Opção 1 — Harness:** conte etapas consecutivas de ferramentas sem nada legível para o usuário; depois de várias, anexe após os resultados uma **mensagem de sistema com escopo de turno** (`clear_at: "next_user_message"`, beta, cabeçalho `mid-conversation-system-clear-at-2026-08-21`) com um lembrete do tipo "o usuário não tem notícias suas há um tempo: diga em poucas palavras o que está fazendo e continue". Resultado: **o trecho silencioso mais longo caiu ≈pela metade**, sem aumento perceptível de tokens/tempo. **Mantenha cada lembrete** em `messages` nas requisições seguintes (remover/reescrever edita turno anterior e invalida pensamento).
- **Opção 2 — Sinalizar intenção (system prompt):** antes de começar, dizer em uma linha o que vai fazer; atualizações breves durante o trabalho; fechar com **recapitulação autossuficiente** (o que encontrou, o que fez, próximos passos). Resultado: mensagem antes da primeira ferramenta em **todas** as execuções; tokens **+≈20%**. Use com humano no loop; combine com o lembrete para mais interatividade.
- **Opção 3 — Sem mensagens de sistema no meio da conversa:** frase no system prompt pedindo **uma atualização de uma linha a cada poucas chamadas de ferramenta** — eliminou a maioria dos silêncios longos em automação de fluxos.
- Mesmo assim espere várias chamadas entre atualizações. O 5.2 é recomendado para **tarefas assíncronas longas** em que ninguém precisa de atualizações frequentes.

#### Defina expectativas para subagentes
- A delegação depende do harness: com ferramenta mínima de subagente em tarefas curtas, **raramente** delega; em produto que incentiva delegação, delega prontamente. Em xhigh/max, usou subagentes para **revisar o próprio trabalho** (o 5.1 não fazia).
- Bom como **planejador/orquestrador** de outros modelos; mas subagentes podem ser **grande parte do custo** — confira qual modelo eles usam por padrão.
- Só mude a **descrição da ferramenta de subagente** se ele delegar demais. Revise antes linhas do system prompt/skills que mandam delegar.
- Na nova descrição: dizer **o que um subagente acrescenta ao custo**, **quando vale e quando não vale delegar** e **como instruir** o subagente. Teste: uma descrição mais longa focada no custo **reduziu ≈pela metade** o número de subagentes (effort high).

#### Evite que a cautela se acumule
Instruções cautelosas se acumulam via **memória, notas e arquivos de instruções** (visto principalmente com vários agentes juntos), e o 5.2 as segue de perto, pedindo aprovações desnecessárias. Ações:
- **Remova notas que não servem mais** (ex.: um "nunca tente novamente" antigo).
- **Nomeie as etapas que não precisam de aprovação** ("aja com mais liberdade" é vago demais).
- **Revise condições de parada** (ex.: "pare e revise no primeiro erro" bloqueia trabalho autônomo).
- **Seja explícito sobre exceções:** "nunca" é tratado como **absoluto** → prefira "peça aprovação antes de excluir arquivos" a "nunca exclua arquivos".
- Mantenha confirmação própria para ações arriscadas.

#### Revise prompts e harnesses projetados para modelos anteriores
- **Instruções permanentes para delegar** (em system prompts, skills, arquivos de agente) → remover se delegar demais.
- **Orçamento de tokens mostrado ao modelo no prompt:** o tamanho altera o gasto; remover um orçamento grande **reduziu custo com desempenho equivalente** (high/xhigh). (Não se refere aos "task budgets" da API, beta não testado.)
- **Harness que edita turnos anteriores:** o 5.2 usa **pensamento preservado**; alterar system/tools/mensagem anterior invalida os blocos de pensamento posteriores. A Messages API **rejeita** a requisição; a Batches API **descarta** os blocos. Para encurtar histórico: **edição de contexto** ou **compactação** que não mantenha turnos anteriores após o resumo. Para a Messages API também descartar: `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` (beta, cabeçalho `thinking-binding-controls-2026-08-01`) — mas ele **repensa e gasta mais tokens**. Regra: **histórico append-only** (alto cache hit, nenhum pensamento descartado).
- **Linhas de "trate a resposta anterior como concluída"** (sugeridas no guia do Opus 5.5): no 5.2 reduziram o pensamento em perguntas de acompanhamento e o tornaram **muito menos propenso a apontar erros próprios** — omita se quiser reexame.
- **Instruções para pensar menos:** não funcionam em medium+ → remova e **reduza o effort**.
- **Regras de estilo de escrita:** ele as segue à risca; limites rígidos (ex.: "uma instrução por frase, ≤20 palavras") deixam a prosa truncada → remova as desnecessárias.
- **Regras/notas/memórias acumuladas:** apagar cautelas cujo motivo já não se aplica; reescrever regras absolutas com **escopo e motivo**; se o sistema já está travado, reiniciar com memória enxuta.

#### Torne os relatórios fáceis de acompanhar
- Escrita avaliada acima do Fable 5.1 e com clareza semelhante ao Opus 5.5. Mas quem lê o relatório final **não viu as ferramentas nem os arquivos** → o relatório precisa se sustentar sozinho.
- Ideia do bloco "Communicating clearly":
  - Escrever para um leitor **inteligente, mas com pouco contexto**, que pode estar vindo de outra tarefa; mensagens **autossuficientes**.
  - **Pontos-chave nas primeiras frases**; **revelação progressiva** — nada de referências indefinidas na linha 1 que só fazem sentido na linha 12.
  - Palavras simples, frases completas; **não usar termos ou siglas inventados durante o trabalho**.
  - Estilo próximo do **ASD-STE100 (Simplified Technical English)**: frases curtas, uma ideia por frase, voz ativa, mesma palavra para a mesma coisa.
  - **Prosa** onde as ideias se conectam; **bullets** só para itens separados; concisão sem perder o contexto-chave.
- Efeito: relatórios menos densos, **menos ponto e vírgula**, frases mais curtas em automação de fluxos. Pode-se adicionar regras de tamanho ou de detalhes obrigatórios.

#### Recusas de salvaguarda
- Classificadores de segurança podem recusar: `stop_reason: "refusal"` e `stop_details.category`:
  - `cyber` (malware, exploits) · `bio` (métodos de laboratório perigosos) · `frontier_llm` (ajudar a desenvolver modelos de IA concorrentes) · `reasoning_extraction` (pedir para reproduzir o raciocínio interno no texto) · `general_harms` (outras áreas da política de uso) · `null` (sem categoria nomeada).
- Trabalho benigno de cibersegurança/ciências da vida pode acionar `cyber`/`bio` → **Cyber Verification Program** e **Life Sciences Verification Program**. O **Mythos 5.2** oferece as mesmas capacidades do Fable 5.2 **só para organizações verificadas** nesses programas.
- Remova de prompts/skills/ferramentas qualquer pedido para escrever o raciocínio na resposta; para ver o raciocínio, use `display: "summarized"`.
- Para tentar de novo em outro modelo: "Recusas, fallback e cobrança".

#### Por onde começar (ordem de migração para o 5.2)
1. Definir `effort: high` explicitamente e rodar avaliações também em **medium** e **xhigh**.
2. Ler system prompts, skills, arquivos de agente, memória, notas e textos de harness reaproveitados; remover/testar o que a seção de revisão descreve.
3. Rodar as tarefas agênticas mais longas e observar: paradas cedo, aprovações desnecessárias, silêncio, delegação excessiva, acréscimo ao código quando se queria reestruturação.
4. Adicionar o texto correspondente **um comportamento por vez**, medindo efeito e custo.

