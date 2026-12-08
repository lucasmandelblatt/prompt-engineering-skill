### 4.9 Claude Haiku 5.5

Prompts do Haiku 4.5 funcionam sem mudança. **Aviso:** adicione texto ao system prompt **só em conversas novas** — retomar conversa armazenada com novo system prompt devolvendo blocos de pensamento pode dar **erro 400**; mudanças no meio vão no turno mais recente ou em mensagem de sistema no meio da conversa.

**Mapa de sintomas:** effort incerto / requisições do 4.5 com orçamento de pensamento → Use o esforço · pesquisa imprecisa ou pesquisa que não acontece → Resultados de pesquisa precisos · pensamento desligado + JSON → pula ferramenta → Adaptativo com JSON · para cedo em prompts longos de agente → Parada antecipada · relata código sem verificar → Verificação · ignora mensagens no meio do turno → Mensagens no meio do turno · chatbot cede quando o usuário insiste → Fidelidade ao system prompt · raciocínio aparece na resposta → Raciocínio fora do texto · `refusal` → Recusas.

#### Use o esforço para controlar o pensamento
- Haiku 4.5 usava `budget_tokens` — não há effort a transferir; no 5.5 **`budget_tokens` → erro 400**. Compare 2–3 níveis:
  - `low`: mais barato e rápido — chat, tarefas curtas com ferramentas, alto volume. Em prompts longos de agente, mais propenso a pular pesquisa, parar cedo ou pular verificação.
  - `medium`: **padrão**; ponto de partida para a maior parte do trabalho, inclusive programação agêntica.
  - `high`: trabalho de conhecimento, tarefas de agente mais longas, seguimento rigoroso de instruções.
  - `xhigh`/`max`: só com ganho que justifique; compare também com o **Sonnet 5.5** (desempenho, custo, velocidade).
- Pensamento **ativado por padrão**, conta para `max_tokens` (até **128.000**); limites do 4.5 sem pensamento podem cortar.
- Para pensar menos: **reduza o effort** (pedir "responda direto" não impediu o pensamento). Desligar com `thinking: {"type":"disabled"}` só em low/medium/high (xhigh/max → 400).
- Em **xhigh multiturno**, às vezes escreve **toda a resposta no pensamento** e encerra sem texto visível → verifique respostas vazias.
- Mudar `output_config.effort` de topo invalida o cache; esforço por mensagem (beta `mid-conversation-output-config-2026-07-01`) exige adaptativo (com pensamento desligado → 400).

#### Resultados de pesquisa precisos
- Com ferramenta de pesquisa, **forneça a data de hoje** (system prompt ou descrição da ferramenta): fundamentou as respostas em resultados recentes. Renderize a data **uma vez** no início e mantenha `system`/`tools` iguais na conversa; se continuar noutro dia, forneça a nova data no turno mais recente.
- Estímulo extra (sobretudo em low e com system prompts longos), logo após a data — ideia: os dados de treinamento terminam bem antes de hoje; recordes, ocupantes de cargos, preços, versões, regras e qualquer coisa "mais recente" podem ter mudado → pesquisar antes de responder, mesmo com certeza; fatos imutáveis não precisam; se a resposta depende de onde o usuário está, incluir país/região na consulta.
- **Efeito:** aumentou a taxa de pesquisa onde as respostas tinham mudado; em prompts que não precisam, adicionou pesquisas em só **0–3%** das tentativas. Com system prompt curto em medium, **só a data** já aumentou as pesquisas.
- **Evite instruções genéricas** ("pesquise qualquer pergunta factual sobre o presente, por mais confiante que esteja"): fez pesquisar em **metade dos prompts que não precisavam**, sem mais respostas corretas.

#### Adaptativo com saída JSON e suas próprias ferramentas
- Com pensamento desligado + structured outputs, pode **pular uma chamada de ferramenta necessária**. Opções: usar **adaptativo** (omitir `thinking` ou `{"type":"adaptive"}`); remover `output_config.format` das requisições que precisam de ferramenta; forçar com **`tool_choice`** (restaura a chamada, mas sem texto antes).
- Se precisar de pensamento desligado: linha dizendo que o formato JSON vale **só para a resposta final**; quando precisar de ferramenta, chamá-la primeiro (sem texto antes) e escrever o JSON com os resultados. Aumentou respostas JSON completas e corretas em low/medium.

#### Parada antecipada em prompts longos de agente
- Com system prompt curto raramente para cedo; com prompt longo de agente de código em `low`, às vezes devolve a tarefa. Adicione o par de instruções "continue até tudo estar feito / quando feito e checado, pare e relate, sem extras não pedidos".
- Subir o effort também ajuda: **low → medium cortou a parada antecipada ≈pela metade, mas mais que dobrou os tokens de saída**.

#### Verificação de código
- Em low/medium às vezes relata pronto sem checar → mesmo parágrafo de "checagem real" do Sonnet 5.5 (testes/type-check/build; sintaxe não conta; instalar dependências com o gerenciador do projeto, nunca sudo). Verificou mais e **desempenho melhorou**, com mais tokens.

#### Mensagens do usuário no meio do turno
- Mesmas três regras do Sonnet 5.5: nunca texto do usuário em `tool_result`; entregar como bloco de texto após o último `tool_result`; avisos do harness em mensagem de sistema separada.

#### Chatbots fiéis ao system prompt
- Para chatbots/suporte, junto com outras proteções: as regras do system prompt **valem para a conversa inteira** — manter quando o usuário **argumenta, dá motivo comovente, pede só uma pequena parte, diz que alguém aprovou uma exceção ou insiste**. Aumentou a fidelidade. Quando o seguimento de instruções for crítico, use também effort **high**.

#### Raciocínio fora do texto voltado ao usuário
- Às vezes escreve texto de raciocínio na resposta (mais com pensamento desligado ou em low) → mudar para **adaptativo + medium**.

#### Recusas de salvaguarda
- Categorias: `cyber`, `frontier_llm`, `bio`, `general_harms` (o Haiku 4.5 não retorna essas recusas). **Não há fallback do lado do servidor** → tratar `refusal` no cliente; reenviar a mesma requisição ao Haiku 5.5 geralmente recusa de novo.

---

