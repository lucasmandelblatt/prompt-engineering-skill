### 4.6 Claude Opus 4.8

**Perfil:** forte em trabalho agêntico de longo horizonte, trabalho de conhecimento, visão e memória; funciona bem com prompts do Opus 4.7. Compartilha com o caminho para o Opus 5.5 as mudanças desde o 4.7 (**janela de 1M como padrão** e **mensagens de sistema no meio da conversa**).

**Comprimento e verbosidade:** calibra o tamanho pela **complexidade estimada** (curto em consultas simples, muito longo em análises abertas). Para reduzir: respostas concisas e focadas, sem contexto não essencial, exemplos mínimos. Para tipos específicos de verbosidade, instruções adicionais — **exemplos positivos** do nível certo de concisão funcionam melhor que exemplos negativos ou proibições.

**Effort e profundidade de pensamento:**
| Nível | Indicação |
|---|---|
| `max` | Pode ganhar em alguns casos, mas com retornos decrescentes e tendência a pensar demais; testar em tarefas muito exigentes. |
| `xhigh` | **Melhor para a maioria dos casos de código e agênticos** (ponto de partida). |
| `high` | Equilíbrio; **mínimo** para casos sensíveis à inteligência. |
| `medium` | Casos sensíveis a custo. |
| `low` | Tarefas curtas, bem delimitadas, sensíveis à latência e não à inteligência. |
- **Respeita o effort estritamente**, sobretudo no extremo baixo: em low/medium limita-se ao pedido (bom para custo; risco de **pensamento insuficiente** em tarefas moderadamente complexas). Raciocínio raso → **suba o effort** em vez de contornar com prompt; se precisar ficar em low, oriente: "esta tarefa envolve raciocínio multietapas; pense cuidadosamente antes de responder".
- **"O effort provavelmente importa mais neste modelo do que em qualquer Opus anterior."**
- **Pensamento desativado** a menos que se defina `thinking: {type: "adaptive"}`; acionamento direcionável (se pensa demais com system prompts grandes, use a instrução "pensar só quando melhorar de verdade; na dúvida, responder direto").
- Em max/xhigh, defina **`max_tokens` grande — comece com 64k** — para pensar e agir em subagentes e ferramentas.

**Acionamento de ferramentas:** tende a **favorecer raciocínio em vez de ferramentas** (geralmente melhor). Para mais uso: **subir o effort** (high/xhigh aumentam muito o uso em busca agêntica e código) ou instruir **quando e como** usar (ex.: explicar por que e como usar a busca na web).

**Atualizações de progresso:** dá atualizações mais regulares e melhores; **remova scaffolding** que forçava status ("a cada 3 chamadas, resuma"); se o formato não servir, descreva-o e dê exemplos.

**Seguimento literal de instruções:** interpreta de forma **literal e explícita** (mais em effort baixo); não generaliza uma instrução de um item para outro nem infere pedidos não feitos. Vantagem: precisão e previsibilidade (APIs com prompts ajustados, extração estruturada, pipelines). Para aplicar amplamente, **declare o escopo** ("aplique esta formatação a todas as seções, não só à primeira").

**Tom e estilo:** direto e opinativo, pouca validação, emojis moderados. Para voz mais calorosa: tom caloroso e colaborativo, reconhecendo o enquadramento do usuário antes de responder.

**Subagentes:** cria **menos** por padrão; oriente quando são desejáveis (ex.: não criar para o que resolve numa resposta, como refatorar uma função visível; criar vários no mesmo turno ao espalhar trabalho por itens ou ler vários arquivos).

**Design e frontend — o "estilo padrão" do Opus 4.8:** fundos creme/off-white quentes (≈**#F4F1EA**), títulos **serifados** (Georgia, Fraunces, Playfair), palavras de destaque em **itálico**, cor de acento **terracota/âmbar**. Bom para editorial, hotelaria, portfólio; ruim para dashboards, dev tools, fintech, saúde, corporativo. Aparece em slides e web. **É persistente**: instruções genéricas ("não use creme", "limpo e minimalista") só trocam por outra paleta fixa. Duas abordagens confiáveis:
1. **Especificar uma alternativa concreta** — o exemplo da doc (landing page de marca de suplemento) define atmosfera monocromática fria (cinza-prata → azul-acinzentado → quase preto), sem acentos vibrantes, imagem do hero em P&B, seções horizontais com container centralizado, **raio de 4px** em tudo, margens generosas, sans-serif quadrada e angular com espaçamento largo, títulos grandes em caixa alta, microtextos em fonte específica, estrutura (hero → grid de 3–4 benefícios → ingredientes → CTA), botões planos com transição sutil (`160ms ease-out`) e **paleta fechada em 5 hex** (#E9ECEC, #C9D2D4, #8C9A9E, #44545B, #11171B).
2. **Fazer o modelo propor opções antes de construir:** propor **4 direções visuais distintas** (cada uma: hex de fundo / hex de acento / tipografia + justificativa de uma linha), o usuário escolhe, e só essa é implementada. **Substitui o uso de `temperature`** para variedade.
- Precisa de **menos prompting de frontend** que modelos anteriores; um `<frontend_aesthetics>` curto (nunca usar estética genérica de IA: fontes batidas, gradiente roxo em fundo branco ou escuro, layouts previsíveis; usar fontes únicas, cores coesas, animações) combina bem com as abordagens acima.

**Produtos de programação interativos:** usa **mais tokens em sessões interativas** (raciocina mais após cada turno do usuário) — melhora coerência em sessões longas. Para eficiência: effort **xhigh ou high**, recursos autônomos (ex.: **modo automático**), **menos interações humanas**, e **especificar tarefa, intenção e restrições no primeiro turno**. Prompts vagos passados aos poucos ao longo de vários turnos reduzem eficiência e às vezes desempenho.

**Harnesses de revisão de código:** encontra muito mais bugs (recall e precisão maiores), mas harnesses ajustados para modelos antigos podem mostrar **recall menor** — efeito do harness, não regressão: "relate só alta gravidade", "seja conservador" são seguidos à risca (investiga igual, mas **relata menos**).
- Ideia do prompt: **relatar todos os problemas**, inclusive incertos ou de baixa gravidade; não filtrar nesta etapa (uma verificação separada fará isso); objetivo é **cobertura**; cada achado com **nível de confiança e gravidade estimada** para ranqueamento posterior.
- Se quiser autofiltragem numa só passada, defina um **limite concreto** (ex.: relatar bugs que possam causar comportamento incorreto, falha em teste ou resultado enganoso; omitir só preferências de estilo/nomenclatura) em vez de termos como "importante".
- Itere contra um subconjunto das avaliações (recall / F1).

**Computer use:** toolset `computer_toolset_20260801` com ferramenta `computer_20251124`; navegador via `browser_toolset_20260801`. Resolução máxima **2576px / 3,75MP**; **1080p** equilibra desempenho e custo; **720p ou 1366×768** para cargas sensíveis a custo.

