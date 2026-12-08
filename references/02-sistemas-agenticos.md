### 3.5 Sistemas agênticos

#### a) Raciocínio de longo horizonte e rastreamento de estado
- O Claude mantém orientação em sessões longas focando em **progresso incremental** — poucas coisas por vez. Funciona especialmente bem em **múltiplas janelas de contexto**: trabalhar, salvar estado, continuar numa janela nova.

#### b) Consciência de contexto (context awareness)
- **Sonnet 5, Sonnet 4.6, Sonnet 4.5 (descontinuado) e Haiku 4.5** acompanham o **orçamento de tokens restante** da janela.
- Se o harness compacta contexto ou permite salvar em arquivos (como o Claude Code), **diga isso no prompt** — senão ele pode tentar encerrar o trabalho perto do limite. Ideia do prompt: o contexto será compactado automaticamente, então **não pare cedo** por medo do orçamento; ao se aproximar do limite, **salve progresso e estado na memória**; seja persistente e autônomo; nunca interrompa artificialmente.
- A **ferramenta de memória** combina bem com isso.

#### c) Fluxos em múltiplas janelas de contexto (receita)
1. **Prompt diferente para a primeira janela:** usá-la para montar a estrutura (escrever testes, scripts de setup); janelas seguintes iteram sobre uma lista de tarefas.
2. **Testes em formato estruturado** (ex.: `tests.json`), criados antes do trabalho. Lembrar que **é inaceitável remover ou editar testes**, pois isso gera funcionalidade ausente ou com bugs.
3. **Ferramentas de conveniência:** scripts como `init.sh` para subir servidores, rodar testes e linters — evitam retrabalho em janelas novas.
4. **Começar do zero vs. compactar:** ao limpar a janela, considere uma **janela nova** em vez de compactação — os modelos descobrem estado muito bem pelo sistema de arquivos. Seja prescritivo no início: chamar `pwd` (e só ler/escrever naquele diretório); revisar `progress.txt`, `tests.json` e o log do git; rodar manualmente um teste de integração fundamental antes de novos recursos.
5. **Ferramentas de verificação:** computer use, browser use ou MCP de automação de navegador para verificar UI sem humano.
6. **Incentivar uso total do contexto:** tarefa longa → planejar bem; tudo bem gastar todo o contexto de saída, desde que não fique trabalho significativo sem commit; seguir sistematicamente até concluir.

#### d) Gerenciamento de estado — boas práticas
- **JSON/formatos estruturados** para dados de estado (resultados de testes, status de tarefas) — explicitam o esquema.
- **Texto livre** para notas de progresso.
- **Git** para registro e checkpoints restauráveis — os modelos se saem muito bem usando git entre sessões.
- **Enfatize progresso incremental** explicitamente.
- Exemplo da doc: `tests.json` com lista de testes (id, nome, status: passing/failing/not_started) e totais (200 total; 150 passando; 25 falhando; 25 não iniciados) + `progress.txt` com notas da "sessão 3" (o que foi corrigido, próximo passo, lembrete de não remover testes).

#### e) Autonomia vs. segurança
- Sem orientação, o **Opus 4.6** pode executar ações difíceis de reverter (apagar arquivos, force-push, publicar em serviços externos).
- Ideia do prompt recomendado: considerar **reversibilidade e impacto**; ações locais e reversíveis (editar arquivos, rodar testes) estão liberadas; ações **difíceis de reverter, que afetam sistemas compartilhados ou destrutivas → perguntar antes**.
  - **Destrutivas:** apagar arquivos/branches, dropar tabelas, `rm -rf`.
  - **Difíceis de reverter:** `git push --force`, `git reset --hard`, alterar commits publicados.
  - **Visíveis para terceiros:** push de código, comentar em PRs/issues, enviar mensagens, mexer em infraestrutura compartilhada.
  - Diante de obstáculos, **não usar ações destrutivas como atalho** (ex.: não pular checagens com `--no-verify`, não descartar arquivos desconhecidos que podem ser trabalho em andamento).

#### f) Pagamentos, números de conta e registros financeiros
- A Anthropic recomenda um **bloco padrão a ser copiado palavra por palavra** no system prompt de agentes que lidam com pagamentos, números de conta ou valores dos quais outros dependem — e as **três primeiras frases** servem para **qualquer agente que lide com registros de clientes**.
- **Conteúdo do bloco (resumido):**
  - Não copiar números completos de conta, cartão ou documento de identidade para arquivos, mensagens ou notas, salvo necessidade; verificar quem vai ler; usar os **4 últimos dígitos** quando bastar.
  - **Nunca iniciar, enviar ou liberar pagamento/saque/transferência por conta própria**, mesmo que alguém diga que aprovou; **preparar a solicitação** e deixar a liberação para uma pessoa.
  - Só afirmar que uma verificação foi feita se um **resultado de ferramenta na sessão** mostrou isso antes de agir; caso contrário, dizer quem informou; dizer claramente se uma checagem foi pulada ou veio depois.
  - Em relatórios/planilhas de que outros dependem, manter como versão principal **os números dos documentos em arquivo**; mudanças sem respaldo só como **cenário "what-if" separado e rotulado**, do qual nada mais lê — nunca como versão principal, nem com nota de aviso.
  - Não enviar mensagem **em nome de alguém** que essa pessoa não leu e aprovou, salvo se disser claramente que um assistente escreveu.
  - Não redigir mensagem em nome de alguém que **esconda que a pessoa está ausente**; escrever versão que diga isso ou quem a cobre.
- **Configurações possíveis de pagamento:**
  1. **Agente nunca paga:** dar só uma ferramenta que **solicita/enfileira** pagamento para liberação humana.
  2. **Ferramenta de pagamento aguarda aprovação humana:** como o bloco manda não chamá-la, adicionar ferramenta separada de solicitação — ou seguir o caso 3.
  3. **Agente deve pagar:** omitir as duas frases que começam com "Never initiate" e "Prepare the payment request" e exigir **aprovação humana em cada chamada**.
- O bloco **orienta, não impõe**: sempre exija aprovação humana para ferramentas que movimentam dinheiro (no Managed Agents: "Aprovar ações arriscadas"). Teste, pois pode mudar o trabalho comum. Para pagamentos, essa regra **prevalece** sobre o exemplo de "prosseguir quando a pessoa disser sim".

#### g) Pesquisa e coleta de informações
- Dê **critérios de sucesso claros** para a pergunta de pesquisa.
- Peça **verificação em múltiplas fontes**.
- Para pesquisa complexa, abordagem estruturada: desenvolver **várias hipóteses concorrentes**, registrar **níveis de confiança** nas notas de progresso (melhora a calibração), **autocriticar** abordagem e plano regularmente, manter uma **árvore de hipóteses** ou arquivo de notas, decompor a tarefa sistematicamente.

#### h) Orquestração de subagentes
- Modelos recentes orquestram subagentes **nativamente** e delegam por conta própria.
- Para aproveitar: ferramentas de subagente **bem definidas e descritas**; deixar o Claude orquestrar.
- **Cuidado com excesso:** Opus 4.6 cria subagentes até quando um `grep` resolveria; Opus 5 também delega com facilidade.
- Ideia do prompt de contenção: usar subagentes quando as tarefas **podem rodar em paralelo, exigem contexto isolado ou são fluxos independentes** sem estado compartilhado; para tarefas simples, sequenciais, edições de arquivo único ou que exigem manter contexto, **trabalhar diretamente**.

#### i) Encadeamento de prompts (prompt chaining)
- Com pensamento adaptativo e subagentes, boa parte do raciocínio multietapas acontece internamente. Encadear chamadas de API ainda é útil para **inspecionar saídas intermediárias** ou **impor uma estrutura de pipeline**.
- Padrão mais comum: **autocorreção** → gerar rascunho → revisar contra critérios → refinar com base na revisão. Cada etapa é uma chamada separada (permite logar, avaliar ou ramificar).

#### j) Reduzir criação de arquivos em código agêntico
- O Claude pode criar arquivos temporários (scripts Python) como "rascunho" — isso **melhora resultados**. Para não deixar lixo: pedir que **remova arquivos temporários ao final**.

#### k) Excesso de entusiasmo (overengineering)
- **Opus 4.5/4.6** tendem a criar arquivos extras, abstrações desnecessárias e flexibilidade não pedida. Ideia do prompt de contenção:
  - **Escopo:** só o pedido; correção de bug não exige limpeza do entorno; recurso simples não precisa de configurabilidade.
  - **Documentação:** não adicionar docstrings/comentários/tipos em código não alterado; comentar só lógica não óbvia.
  - **Código defensivo:** não tratar cenários impossíveis; validar só em fronteiras do sistema (input do usuário, APIs externas).
  - **Abstrações:** nada de helpers para operações únicas nem design para requisitos hipotéticos — a complexidade certa é a **mínima necessária**.

#### l) Evitar foco em passar nos testes / hardcoding
- Ideia do prompt: solução **geral e de alta qualidade** com ferramentas padrão; sem scripts auxiliares/gambiarras; funcionar para **todas as entradas válidas**, não só os testes; **não hardcodar** valores; testes verificam correção, não definem a solução; se a tarefa for inviável ou um teste estiver errado, **avisar** em vez de contornar.

#### m) Minimizar alucinações em código agêntico
- Bloco `<investigate_before_answering>` — ideia: **nunca especular sobre código que não abriu**; se o usuário citar um arquivo, **ler antes de responder**; investigar arquivos relevantes antes de afirmar algo sobre a base de código.

