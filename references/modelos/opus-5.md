### 4.3 Claude Opus 5

Construído para **codificação agêntica complexa e trabalho corporativo**, forte em tarefas de longo horizonte; funciona bem com prompts do Opus 4.8.

**Melhorias relevantes para prompting (vs. Opus 4.8):**
- **Programação agêntica:** recursos multiarquivo, refatorações grandes, ponta a ponta; conclui sem deixar stubs/placeholders; rende mais com **especificação completa logo no início** e liberdade para executar.
- **Revisão de código:** alta precisão e *recall*; achados extras são em geral reais; precisão se mantém em effort baixo (passada rápida + passada completa depois). **Cuidado:** "relate só problemas graves" ou "seja conservador" é seguido literalmente → relata menos. Melhor: **pedir tudo e filtrar numa passada separada**.
- **Eficiência em effort baixo:** low e medium dão alta qualidade com fração de tokens/latência. Comece em `high`, use **low/medium como principal controle de custo** quando a qualidade se mantiver, suba para `xhigh` em trabalho exigente; refaça a varredura.
- **Visão:** gráficos, documentos, diagramas, replicação visual de UI/frontend; revalide gambiarras de prompt antigas; **ferramentas são alavanca mais econômica que só pensamento**.
- **Contexto longo:** janela de **1M tokens (padrão e máximo)**, consistente na janela inteira.
- **Escritório:** planilhas multiaba com fórmulas não triviais, slides bem estruturados — inclua estilos/modelos no prompt.
- **Multiagente:** bons padrões **escritor-verificador**, poucos casos de agentes sobrescrevendo trabalho alheio.

**Comprimento e verbosidade:** respostas padrão **mais longas**; `effort` controla quanto **pensa**, não quanto **diz**. Peça concisão no prompt — ideia: respostas focadas, breves; avisos e ressalvas curtos; maior parte na resposta principal; ao explicar, resumo de alto nível salvo pedido de profundidade. Em system prompts longos, **repetir um lembrete curto perto do fim** (ex.: uma tag `<tone_preference>` pedindo saídas razoavelmente concisas).

**Atualizações de progresso:** narra bastante (anuncia o que vai fazer; mensagens mais longas). Para reduzir, descreva cadência e formato: uma frase antes da primeira ferramenta; atualização só quando achar algo importante ou mudar de direção; ao terminar, **começar pelo resultado** ("o que aconteceu / o que encontrou") e detalhes depois. Para aumentar ou mudar estilo, mesma alavanca — e **exemplos positivos** funcionam melhor que proibições.

**Entregáveis escritos:** arquivos em disco (relatórios, Markdown, resumos) mais longos. Calibre: tamanho proporcional ao necessário, sem seções de enchimento, resumos redundantes ou boilerplate.

**Escopo e verificação excessiva:** verifica o próprio trabalho sozinho → **remova** instruções de verificação ("inclua etapa final de verificação", "use um subagente para verificar") e etapas de verificação de harness legado — reduz desperdício sem perda de qualidade. Pode **expandir escopo**; para tarefas restritas: entregar o pedido no escopo pretendido, decisões rotineiras sozinho, perguntar só se leituras levam a trabalhos materialmente diferentes; se o pedido parecer errado, dizer em uma frase e seguir como pedido; terminar tudo e não ir além.

**Controle de subagentes:** delega mais prontamente; vale para frentes **independentes e grandes**, mas multiplica custo em tarefas pequenas. Ideia do prompt: delegar só tarefas grandes, independentes e paralelizáveis (ex.: investigação ampla multiarquivo); não delegar o que resolve em poucas chamadas; **não usar subagentes para verificar o próprio trabalho**; se um basta, usar um; contagens baixas.
- **Limites determinísticos (Claude Code / Agent SDK):** variáveis `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` e `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` e opção `max_budget_usd` do SDK (atualize versões antigas). O Claude Code só adiciona instrução própria de delegação com o preset `claude_code`; com system prompt personalizado, adicione você mesmo.

**Autocorreção:** detecta e corrige erros sozinho → **não peça** "confira de novo"/"reverifique" (só soma custo). Ele narra correções mais que os anteriores; para limitar: corrigir afirmação anterior **só se o erro mudar código, conclusões ou decisões do usuário**, de forma breve; deslizes irrelevantes, corrigir em silêncio.

**Pensamento desativado:** ativo por padrão; só desativa com effort **high ou menor** (`disabled` + xhigh/max → **erro 400**). Com pensamento desligado aparecem dois artefatos:
1. **Chamadas de ferramenta escritas como texto** (nunca executadas; poluem o histórico) — mais em cargas com muitas ferramentas, como busca.
2. **Tags XML internas** (`<thinking>` etc.) na resposta visível — regras do tipo "não pense/não raciocine" **aumentam** o vazamento; remova-as.
- **Mitigação principal:** manter pensamento ativo e controlar custo com **effort low** (supera pensamento desativado a custo semelhante). Se precisar desligar: uma instrução combinada — pode dizer uma frase breve antes de usar ferramenta; se nenhuma ferramenta expressa o pedido, dizer isso em vez de adivinhar; não incluir tags XML internas/de sistema na resposta. **Não nomeie as tags de pensamento** (a forma geral é mais eficaz).

**Raciocínio na resposta:** pedir para escrever o raciocínio (literal ou formato fixo) pode ser recusado (`reasoning_extraction`) → peça breve explicação/resumo das ações; para ver o raciocínio, pensamento ativo + `display: "summarized"`.

