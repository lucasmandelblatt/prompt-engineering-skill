### 4.4 Claude Fable 5 (e Mythos 5)

**Posicionamento:** assume problemas antes complexos/longos/ambíguos demais; muito eficaz em trabalhos de ponta a ponta que levariam **horas, dias ou semanas** a uma pessoa. **Teste-o nos seus problemas mais difíceis** — testá-lo só em cargas simples subestima sua faixa. Também confiável em tarefas diretas. Pensamento: só adaptativo, saída de pensamento só resumida, sem orçamentos de pensamento estendido.

**Salvaguardas:** classificadores para cibersegurança ofensiva (exploits, malware, ferramentas de ataque), biologia/ciências da vida (métodos de laboratório, mecanismos moleculares) e extração do pensamento resumido. Trabalho benigno também pode acionar. Para redirecionar recusas: **fallback** (servidor ou cliente) para o **Opus 4.8**. Não é destinado a trabalho ofensivo de ciber ou bio.

**Melhorias vs. Opus 4.8:** autonomia de longo horizonte (execuções de vários dias, forte retenção de instruções); correção na primeira tentativa em problemas complexos e bem especificados (implementações de uma só passada do que levava dias); visão (imagens técnicas densas, apps web, screenshots — com menos tokens; treinado para usar bash e recorte em imagens invertidas/borradas/ruidosas); fluxos corporativos (análise financeira, planilhas, slides, documentos em nível profissional); revisão de código e depuração (recall maior, inclusive buscando no histórico do repo); navegação em ambiguidade (pedidos com várias frentes, definir próximos passos); delegação e colaboração com subagentes paralelos e agentes pares.

#### Turnos mais longos por padrão
- Requisições difíceis podem levar **muitos minutos** em effort alto; execuções autônomas, **horas**. Ajuste **timeouts, streaming e indicadores de progresso** antes de migrar; considere harnesses que verificam execuções de forma **assíncrona** (jobs agendados) em vez de bloquear.
- Contra planejamento excessivo em tarefas ambíguas — ideia: com informação suficiente, **agir**; não re-derivar fatos já estabelecidos, não reabrir decisões do usuário, não narrar opções que não seguirá; ao ponderar uma escolha, **recomendar** em vez de fazer um levantamento exaustivo (não se aplica aos blocos de pensamento).

#### Níveis de esforço
- `high` como padrão; `xhigh` para cargas mais sensíveis à capacidade; `medium`/`low` para rotina. Effort baixo no Fable 5 **frequentemente supera xhigh de modelos anteriores**. Reduza se a tarefa termina mas demora mais que o necessário.
- Em rotina com effort alto pode coletar contexto e deliberar demais — mas effort alto também dá **excelente verificação** e rigor. Contra refatoração/organização não pedida — ideia: não adicionar recursos, refatorar ou criar abstrações além do necessário; correção de bug não exige limpeza; não projetar para requisitos hipotéticos — **o mais simples que funcione bem**; evitar abstração prematura e implementações pela metade; sem tratamento de erros para cenários impossíveis; validar só nas fronteiras; **não usar feature flags ou shims de compatibilidade quando dá para simplesmente mudar o código**.

#### Forte seguimento de instruções
- Dá para orientar a maioria dos comportamentos com **uma instrução breve**, sem enumerar cada caso. Ex.: sem orientação ele pode analisar opções que não vai seguir, explicar causas raiz longamente, fazer descrições de PR superestruturadas ou comentários que narram a próxima linha. Uma instrução curta resolve — ideia: **começar pelo resultado** (a primeira frase responde "o que aconteceu / o que encontrou", o "TL;DR"); detalhes e raciocínio depois; **legibilidade importa mais que concisão**; encurtar **selecionando o que incluir** (cortar o que não muda a próxima ação do leitor), **não** comprimindo em fragmentos, abreviações, cadeias de setas ("A → B → falha") ou jargão.
- **Checkpoints** sem enumerar casos — ideia: pausar para o usuário **só quando o trabalho realmente exigir** (ação destrutiva/irreversível, mudança real de escopo, input que só ele pode dar); nesse caso, perguntar e encerrar o turno, em vez de terminar com uma promessa.

#### Fundamente alegações de progresso em execuções longas
- Instruir a **auditar cada alegação contra um resultado de ferramenta da sessão** antes de relatar; relatar só o que tem evidência; dizer explicitamente o que não foi verificado; relatar fielmente (testes falhando → dizer com a saída; etapa pulada → dizer; concluído e verificado → afirmar sem rodeios).
- **Efeito:** nos testes, **praticamente eliminou relatórios de status fabricados**, mesmo em tarefas feitas para provocá-los.

#### Declare os limites
- Pode tomar ações não solicitadas (redigir e-mail não pedido, criar backups defensivos de branches). Instrução — ideia: quando o usuário **descreve um problema, pergunta ou pensa alto**, a entrega é a **avaliação**: relatar e parar, sem aplicar correção até pedirem; antes de comandos que mudam estado do sistema, checar se a evidência sustenta **aquela** ação.

#### Subagentes paralelos
- Despacha subagentes com mais prontidão. **Use-os com frequência**, com orientação explícita de quando delegar, e prefira **comunicação assíncrona** orquestrador ↔ subagentes em vez de bloquear. **Subagentes de longa duração** que mantêm contexto entre subtarefas economizam via cache e evitam gargalo no mais lento.
- Ideia do prompt: delegar subtarefas independentes e **continuar trabalhando enquanto rodam**; intervir se um subagente sair do trilho ou faltar contexto.

#### Construa um sistema de memória
- Rende muito quando pode **registrar lições** e consultá-las (pode ser um simples arquivo Markdown). Regras sugeridas: **uma lição por arquivo**, com resumo de uma linha no topo; registrar **correções e abordagens confirmadas**, com o porquê; não salvar o que o repo/histórico já registra; **atualizar** nota existente em vez de duplicar; **apagar** notas que se mostrarem erradas.
- **Inicializar a memória** a partir do histórico: pedir que reflita sobre sessões anteriores, usando subagentes para identificar temas e lições centrais, armazenando-os num local [X] e lembrando de consultá-lo no futuro.

#### Casos raros de parada antecipada
- Em sessões longas pode encerrar com intenção só em texto ("Agora vou executar X") sem a chamada, ou pedir permissão desnecessária. Um "continue"/"faça de ponta a ponta" resolve. Para pipelines autônomos, lembrete de sistema com a lógica de **operação autônoma** (usuário não está assistindo; perguntar bloqueia; ações reversíveis → seguir; follow-ups depois ok; checar o último parágrafo e, se for plano/promessa/lista de próximos passos, fazer agora; encerrar só quando concluído ou bloqueado por input do usuário).

#### Casos raros de preocupação com o orçamento de contexto
- Em sessões muito longas pode sugerir nova sessão, oferecer resumo ou reduzir o trabalho — sobretudo quando o harness mostra **contagem regressiva de tokens**. **Evite exibir contagens**; se precisar, uma garantia: há contexto de sobra; não pare, resuma ou sugira nova sessão por causa de limites; continue.

#### Dê o motivo, não só o pedido
- Declarar a **intenção** faz o modelo conectar a tarefa a informações relevantes em vez de inferir. Template: "Estou trabalhando em [tarefa maior] para [quem]. Eles precisam de [o que a saída possibilita]. Com isso em mente: [pedido]."

#### Legibilidade ao se comunicar com o usuário
- Em conversas longas/agênticas pode produzir texto difícil: abreviações em cadeias de setas, detalhes profundos, referências a pensamentos que o usuário nunca viu, linguagem técnica demais. Adendo de estilo — ideia: abreviação é ok **entre ferramentas**; o **resumo final** é para quem não viu nada disso; se trabalhou sem o usuário olhando (noite inteira, muitas ferramentas), a mensagem final é um **"re-ancoramento"**, não continuação: **resultado primeiro**, depois as uma ou duas coisas que precisa dele, cada uma explicada como nova; o vocabulário criado durante o trabalho **é dele, não do usuário**; frases completas, termos por extenso, sem setas, compostos com hífens ou rótulos inventados; cada arquivo/commit/flag com sua própria oração em linguagem simples; **entre curto e claro, escolha claro**.

#### Ferramenta "send_to_user"
- Para agentes longos e assíncronos: ferramenta do lado do cliente que exibe ao usuário uma mensagem **exatamente como escrita**, **sem encerrar o turno** (entregável parcial, trecho de código, atualização com números, resposta a pergunta feita no meio do loop). A entrada da ferramenta é a mensagem; o cliente renderiza e devolve uma confirmação simples. **Entradas de ferramentas nunca são resumidas** → conteúdo chega intacto.
- Esquema: `name: "send_to_user"`, descrição "exibir mensagem diretamente ao usuário (progresso, resultados parciais, conteúdo que deve ser visto literalmente)", `input_schema` com um campo `message` (string, obrigatório).
- **Só definir a ferramenta não basta** — sem instrução no system prompt ele raramente a chama. Instrução: entre chamadas, quando houver conteúdo que o usuário precisa ler literalmente, chamar `send_to_user`; usar **só para conteúdo voltado ao usuário**, nunca para narração ou raciocínio (uso excessivo anula o propósito).

#### Mudanças de scaffolding recomendadas
1. **Comece pelo topo da sua faixa de dificuldade:** tarefa mais difícil que daria a modelos anteriores; peça que ele **defina o escopo, faça perguntas e execute**.
2. **Autoverificação explícita em execuções longas:** **subagentes verificadores com contexto novo superam a autocrítica**. Ex.: estabelecer um método de checar o trabalho a cada intervalo [X], verificando com subagentes contra a especificação.
3. **Refatore prompts e skills antigos:** costumam ser **prescritivos demais** e podem degradar a qualidade; remova o que piora o desempenho padrão. Ele também atualiza skills bem enquanto trabalha.
4. **Não peça para reproduzir o raciocínio na resposta** (aciona `reasoning_extraction`; o fallback de servidor com `fallbacks: "default"` **não** retenta essa categoria). Audite instruções de "mostre seu raciocínio". Para visibilidade: blocos `thinking` estruturados + ferramenta send-to-user. Ainda é possível pedir breve explicação ou resumo das ações.
5. **Crie a ferramenta send-to-user.**

