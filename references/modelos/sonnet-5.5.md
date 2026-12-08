### 4.7 Claude Sonnet 5.5

Prompts do Sonnet 5 funcionam sem mudança. **Para o trabalho de longo horizonte mais difícil, prefira um Opus.** Há **cinco mudanças incompatíveis de API** vindas do Sonnet 5 (ver guia de migração).

**Mapa de sintomas:** effort incerto/turnos diferentes → Calibre · para e pede confirmação ou faz mais do que pedido → Iniciativa e escopo · roda sem pensamento → Execução sem pensamento prévio · JSON errado em tarefas com raciocínio → Raciocínio com JSON · silêncio → Progresso · responde de memória quando deveria buscar → Ferramentas em chat · ignora mensagens no meio do turno → Mensagens no meio do turno · relata código pronto sem teste/build → Verificação · erra maiúsculas do nome da ferramenta ou nome do parâmetro → Tratamento tolerante · perde detalhes visuais → Ferramentas visuais · `refusal` → Recusas.

#### Calibre o esforço
- Níveis **recalibrados** (não equivalem ao Sonnet 5) — refaça a varredura. Padrão da API: `high`.
- **Pontos de partida:** geral → `high`; **programação agêntica e ferramentas multietapas** → `medium` para tarefas bem especificadas, `high` para difíceis/longas; **chat e cargas sensíveis à latência** → `medium` ou `low` (effort maior = espera maior até a resposta começar).
- Effort baixo muda a conclusão agêntica: em low pode **pular verificação**; em low/medium, mais propenso a **parar e consultar o usuário**.
- Três ajustes: `max_tokens` com espaço para pensamento (programação agêntica: **128.000** + streaming); xhigh/max só com ganho medido (nesses níveis `between_tools` não é aceito); para pensar menos, **reduza o effort** (pedir no system prompt não funciona de forma confiável).
- **Esforço por mensagem** (beta) preserva o cache — ex.: sessão em low, mudar para high antes do problema difícil e voltar a low depois. Exige pensamento adaptativo (com `between_tools` → erro 400).

#### Direcione a iniciativa e o escopo
- **Levar até o fim (low/medium):** pode pausar para confirmar plano, perguntar o que poderia responder, ou parar após uma parte. Tente effort maior; ou adicione: continuar até tudo estar feito, parar só se não puder seguir sem o usuário ou antes de passo arriscado; **quando o trabalho estiver feito e checado, parar e relatar**; não adicionar recursos, testes, arquivos, docs ou refatorações não pedidos — sugerir no fim. (Sessões ficam mais longas/caras; mantenha regras próprias sobre ações arriscadas.)
- **Adições não solicitadas:** tende a adicionar testes, documentação e arquivos de suporte seguindo convenções do repo (em todos os níveis, mais em effort alto). A mudança pedida fica próxima do pedido; "a maioria das equipes vai gostar". Para limitar: use **só o segundo parágrafo** do prompt acima (em xhigh/max reduz adições e encolhe as mudanças).
- **Minúcia em xhigh/max:** pode iniciar **rodadas próprias de revisão e verificação**, às vezes com subagentes, e correções relacionadas. Rode rotina em high ou abaixo. Para direcionar: quando feito e checks passando, parar e relatar; não iniciar revisões extras nem subagentes revisores sem pedido; sugerir revisão profunda no fim. **Efeito: em max, impediu subagentes revisores e cortou ≈1/3 do custo da sessão sem alterar qualidade.**
- **Pedidos abertos** ("mostre o que consegue fazer com isto"): pode começar a construir apresentação/relatório/vídeo quando você queria ideias. Instrução: quando pedirem ideias, opções ou plano, entregar isso e **parar** até autorizarem.

#### Execução sem pensamento prévio (`between_tools`)
- `thinking: {"type": "between_tools"}` é a **configuração mínima**; aceita com effort **high ou abaixo** (xhigh/max → 400). Com ela, **não dá para mudar o effort no meio** (um `output_config.effort` por mensagem diferente → 400); para variar por turno, use adaptativo.
- Remova instruções de "não pense" (aumentam vazamento de **tags XML internas**).
- Leia a resposta **por tipo de bloco** (pode começar com bloco `thinking` de progresso).
- **Devolva blocos `thinking` sem alterações** (notas com mais de 1–2 frases vêm como `thinking` com resumo; ao devolver, o modelo recebe a nota completa).
- Em requisições **sem ferramentas**, `between_tools` = responder sem pensar → para tarefas com raciocínio, use **adaptativo**.

#### Tarefas de raciocínio com saída JSON
- Em tarefas com alguns passos de raciocínio (totalizar valores, aplicar regra, classificar) que pedem JSON, ele frequentemente **responde sem pensar** (sobretudo low/medium). Prefira **structured outputs** (texto = JSON válido no schema) — mas então o raciocínio só pode acontecer no pensamento.
  - Adicione ao fim do system prompt (adaptativo): **"pense no problema antes de responder"**. Em high aproxima a precisão de xhigh com aumento modesto de tokens; em low/medium aumenta a precisão (não até high), com mais tokens.
  - Ou use **xhigh** (maior precisão mesmo sem a linha; mais tokens que high).
  - Use **adaptativo, não `between_tools`** (sob `between_tools` sem ferramentas, a linha não tem efeito e a precisão cai). Dividir em duas requisições (resposta + JSON) deu alta precisão, mas custo/latência muito altos.
  - Com structured outputs em low/medium, às vezes pensa até bater `max_tokens` → **trate `stop_reason: "max_tokens"` como falha** (mesmo com JSON válido) e tente de novo; `max_tokens` alto, mas não acima do que aceita gastar por tentativa.
- **Sem structured outputs** (JSON pedido no prompt): ele costuma raciocinar no texto e escrever o JSON no fim → parsers que esperam só JSON falham. Solução de parsing recomendada: ler só blocos `text`; tratar `max_tokens` como falha; a partir de cada `{` ou `[` tentar analisar um valor JSON; quando analisar, continuar do fim dele (para não contar aninhados); **guardar o último valor**; **não** pegar do primeiro `{` ao último `}` (pode incluir um rascunho); para vários registros em sequência, guardar a última sequência separada só por espaços/vírgulas/quebras; validar campos e tentar de novo uma vez. Efeito: quase todas as respostas utilizáveis, sem mudar precisão. Alternativa: **xhigh + adaptativo** (raciocina no pensamento e retorna quase só JSON, com tokens totais ≈ high).

#### Atualizações de progresso
- Notas com mais de 1–2 frases → blocos `thinking` de progresso; comentários curtos → `text`. Com display padrão, ficam vazias → `display: "updates"` (beta). Com `between_tools`, as notas já vêm com texto do resumo, e **nenhum outro campo é aceito** (`display`, `budget_tokens`, `block_binding` → 400).
- Ferramenta de enviar mensagem ao usuário para conteúdo exato (código, pergunta) — **declarar na primeira requisição**.
- Remover instruções antigas do tipo "guarde descobertas para o fim"; pedir atualizações em pontos definidos (útil com humano no loop).
- Lembrete do harness após ≈**cinco** etapas silenciosas, como mensagem de sistema com escopo de turno; parar após o 2º/3º. **Texto frequente do harness após resultados de ferramentas pode ser tratado como injeção** (ver abaixo). Mantenha os lembretes em `messages`. Em high, com ferramenta de mensagem ao usuário, o lembrete aumenta a frequência e encurta silêncios sem alterar qualidade.

#### Uso de ferramentas em chat e trabalho de conhecimento
- Às vezes responde **de memória** quando uma busca pegaria detalhes que mudaram (o que é permitido, exigido ou cobrado). Primeiro, **remova linguagem que desencoraja ferramentas** ("use só quando estritamente necessário", "minimize chamadas"). Depois, instrua: usar a busca para checar especificidades que podem ter mudado, **mesmo quando confiante**; em trabalhos pesquisados (relatório, comparação), reunir fontes atuais. Importa mais em produtos de pesquisa e suporte.

#### Mensagens do usuário no meio do turno
- Treinado para resistir a injeção indireta, às vezes trata **mensagem genuína do usuário como injeção** — quando ela chega como mensagem de sistema logo após um resultado de ferramenta ou **dentro de `tool_result`**. Causas: contagem regressiva de tokens após cada resultado; usuários digitando no meio do turno; harness adicionando instruções após resultados em cada etapa.
- Regras:
  - **Nunca** coloque texto do usuário dentro de `tool_result` (posição de maior erro).
  - Entregue a entrada do usuário como **turno do usuário**: bloco de texto na mensagem do usuário que carrega os `tool_result`, **após o último**.
  - Avisos do harness em **mensagem de sistema separada**, após as palavras do usuário; nunca no mesmo bloco.
  - Em sessões interativas, **não adicione contagem regressiva** própria após resultados (os "task budgets" beta não causaram o problema; se suspeitar, teste sem).

#### Verificação em tarefas de código
- Em low pode relatar pronto **sem rodar verificação** (ex.: pula testes porque dependências não estão instaladas). Ideia do parágrafo: ao mudar código executável/compilável/tipável, rodar **uma checagem real** que exercite a mudança (testes, type-checker, build ou o próprio comando) antes de relatar; checagem só de sintaxe ou comando que falhou ao iniciar **não conta**; se faltarem só as dependências declaradas, instalá-las com o gerenciador e lockfile do projeto (`npm install`, `pip install -r requirements.txt`), **nunca via sudo ou gerenciador do sistema**; se nenhuma checagem real puder rodar, dizer qual não rodou e por quê. Efeito em low: checagens puladas ficam raras, qualidade igual, custo levemente maior.

#### Tratamento tolerante de chamadas de ferramentas
- Às vezes chama ferramenta com **maiúsculas/minúsculas diferentes** (`bash` vs `Bash`) ou parâmetro com nome levemente diferente. O harness deve: **aceitar** quando a correspondência for inequívoca, ou devolver `tool_result` com **`is_error: true`** informando o nome exato (ele corrige no turno seguinte).

#### Ferramentas para entradas visuais
- Para gráficos densos e desenhos técnicos, dar ferramenta de **recortar, ampliar ou executar código** na imagem. Em gráficos ajudam em todos os níveis; em desenhos técnicos só a partir de high (mais em xhigh/max). **Para gráficos, ferramentas ajudam mais que subir o effort**: com ferramentas em high, leu melhor que sem ferramentas em max, por fração do custo.

#### Recusas de salvaguarda
- Categorias: `cyber` (achar vulnerabilidades em código-fonte é permitido; uso duplo de alto risco não), `bio` (saúde cotidiana não é afetada), `frontier_llm`, `reasoning_extraction`, `general_harms` (trabalho benigno também pode acionar).
- **Fallback no servidor (beta)** retenta `cyber` e `frontier_llm` no **Sonnet 5**; **não** retenta `bio`, `reasoning_extraction` nem `general_harms`.
- Remova pedidos de raciocínio na resposta; use `display: "summarized"`.

