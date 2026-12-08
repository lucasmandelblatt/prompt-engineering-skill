## 8. Síntese: regras de ouro, checklists e comparativo

### 8.1 Regras de ouro (o que se repete em toda a documentação)
1. **Defina sucesso e meça antes de otimizar.** Critérios específicos, mensuráveis, alcançáveis e relevantes; avaliações automatizadas e em volume; mude **uma coisa por vez** e meça efeito e custo em tokens.
2. **Clareza explícita vence inferência.** O Claude é um "funcionário brilhante e novo": diga o que quer, o formato, as restrições e o escopo — e, se quiser que vá além, peça.
3. **Explique o porquê.** Contexto e motivação permitem generalizar (TTS e reticências; "estou fazendo X para Y, que precisa de Z").
4. **Mostre, não só diga.** 3–5 exemplos relevantes, diversos e em `<example>`; **exemplos positivos** funcionam melhor que proibições.
5. **Estruture com XML** (instruções, contexto, exemplos, documentos com `<source>` e `<document_content>`); documentos longos **no topo**, pergunta **no fim** (até +30%).
6. **Diga o que fazer, não o que não fazer** — e espelhe no prompt o estilo da saída desejada.
7. **Linguagem calma.** "CRÍTICO/VOCÊ DEVE" causa excesso nos modelos atuais; "nunca" é lido como absoluto — prefira regras com **escopo e motivo**.
8. **Effort é o primeiro botão** (pensamento, custo, latência, uso de ferramentas). Para pensar menos, **baixe o effort** — instruções no prompt para "não pensar" falham nos modelos novos. Effort **não** controla o tamanho da resposta: isso é prompt.
9. **Deixe o raciocínio nos blocos de pensamento.** Pedir raciocínio na resposta pode gerar recusa `reasoning_extraction`; use `display: "summarized"` ou peça breve explicação/resumo das ações.
10. **Histórico append-only.** Não edite turnos anteriores, `system` ou `tools` no meio da conversa; use mensagens de sistema no meio da conversa (com escopo de turno para lembretes) e compactação/edição de contexto no servidor.
11. **Remova o legado.** Anti-preguiça, verificação extra, "pense com cuidado", regras antiformatação, contagens de tokens visíveis, instruções de delegação permanentes e cautelas acumuladas em memória costumam **piorar** os modelos novos.
12. **Segurança pelo design, não só pelo prompt.** Confirmação humana para ações destrutivas/irreversíveis e para qualquer movimentação de dinheiro; conteúdo não confiável só em `tool_result`, codificado em JSON; menor privilégio; triagem com modelo leve; red teaming.

### 8.2 Checklist de um prompt de sistema bem construído
- [ ] Papel em uma frase (no `system`), com o restante do conteúdo podendo ir no primeiro turno do usuário.
- [ ] Contexto da tarefa e do público (quem lê, para quê).
- [ ] Instruções em ordem (lista numerada quando a ordem importa).
- [ ] Formato de saída descrito positivamente (+ tags XML de saída, se for extrair).
- [ ] 3–5 exemplos em `<examples>` cobrindo casos extremos.
- [ ] Regras de escopo (o que não fazer extra; sugerir no fim).
- [ ] Regras de quando agir vs. quando perguntar (ações reversíveis seguem; destrutivas pedem confirmação).
- [ ] Política para conteúdo não confiável (se houver ferramentas/documentos).
- [ ] Regra de comunicação (resultado primeiro; leitor com pouco contexto; atualizações de progresso desejadas).
- [ ] Lembrete curto de tom/tamanho perto do fim, se o prompt for longo.
- [ ] Data atual, se houver ferramenta de busca (sobretudo no Haiku 5.5).
- [ ] Blocos oficiais quando aplicáveis: pagamentos/registros financeiros; dosagem de medicamentos (por modelo, literal).

### 8.3 Checklist de harness agêntico
- [ ] Effort definido explicitamente e varrido nas avaliações (não reaproveitar o do modelo anterior).
- [ ] `max_tokens` com folga para pensamento + resposta (64k–128k em trabalho agêntico pesado).
- [ ] Leitura de blocos por `type`; renderização de blocos `thinking` de progresso (`display: "updates"`/`"summarized"`).
- [ ] Histórico append-only; lembretes como mensagens de sistema com `clear_at: "next_user_message"`; ferramentas declaradas desde a primeira requisição.
- [ ] Mensagens do usuário no meio do turno como bloco de texto após o último `tool_result` (nunca dentro dele).
- [ ] Checklist de tarefas + continuação automática limitada (2–3) quando o turno termina com texto e itens abertos.
- [ ] Ferramenta "send_to_user" para conteúdo literal no meio do turno (com instrução de uso).
- [ ] Subagentes: descrição da ferramenta com custo e critérios de delegação; agente principal não bloqueia; limites determinísticos quando disponíveis.
- [ ] Verificação real (testes/build) exigida antes de relatar "pronto"; alegações de progresso auditadas contra resultados de ferramentas.
- [ ] Tratamento tolerante de nomes de ferramentas (`is_error: true` com o nome correto).
- [ ] Visão: ferramenta de recorte/zoom ou contêiner com PIL/OpenCV; imagens em boa resolução.
- [ ] Tratamento de `stop_reason: "refusal"` (e de `max_tokens` como falha em JSON); fallback onde existir.

### 8.4 Tabela comparativa entre modelos (comportamentos de prompting)
| Modelo | Effort padrão / ponto de partida | Pensamento | Traços que mais exigem ajuste |
|---|---|---|---|
| **Fable 5.2 / Mythos 5.2** | `high` (testar medium e xhigh) | Sempre ativo; pensa antes de quase tudo em high+ | Para cedo em low/medium; atenção à propriedade do código; turnos silenciosos; cautela acumulada; "não pense" não funciona; relatórios para leitor sem contexto |
| **Fable 5.1 / Mythos 5.1** | `high` (medium ≈ Fable 5 mais barato; low competitivo com Opus/Sonnet) | Sempre ativo | Poucas atualizações; uma ferramenta por turno em loops; prosa densa; formata pouco; cita sem marcar; reescreve arquivos; busca menos em low; rascunha no pensamento em xhigh/max |
| **Fable 5 / Mythos 5** | `high` (xhigh para o mais exigente) | Sempre ativo (só resumido) | Turnos longos (minutos/horas); segue instruções curtas muito bem; fabricação de progresso (resolver com auditoria); ações não pedidas; memória e send_to_user |
| **Opus 5.5** | **`medium`** (padrão) | Sempre ativo (`disabled` → 400) | Pensa mais por nível; turnos agênticos terminam com texto; explorar contexto em multiaplicativo; sinais de tempo; texto colado marcado; frontend: nomear padrões a evitar |
| **Opus 5** | `high` (low/medium como controle de custo; xhigh no exigente) | Ativo por padrão; desliga só em ≤ high | Respostas e documentos mais longos; narração; verificação excessiva (remover instruções); expande escopo; delega fácil; artefatos com pensamento desligado |
| **Opus 4.8** | `xhigh` (código/agêntico); mínimo `high` | Desligado sem `adaptive` | Literal; effort estrito (low pode pensar pouco); favorece raciocínio a ferramentas; estilo de design creme/serifa/terracota; recall de revisão afetado por harness |
| **Sonnet 5.5** | `high` geral; `medium` agêntico bem especificado; `medium`/`low` chat | Ativo; mínimo `between_tools` (≤ high) | Pede confirmação em low/medium; adiciona testes/docs; revisões próprias em xhigh/max; JSON em raciocínio; responde de memória; trata mensagem do usuário como injeção; nomes de ferramenta com caixa errada |
| **Sonnet 5** | `high` (medium ≈ Sonnet 4.6 high; high ≈ 4.6 max) | Adaptativo por padrão; `budget_tokens` → 400 | Literal; tokenizador +30%; `temperature`/`top_p`/`top_k` → 400; estilo visual fixo; menos ferramentas com pensamento desligado |
| **Haiku 5.5** | **`medium`** (padrão); `low` para alto volume | Ativo por padrão; desliga em ≤ high; `budget_tokens` → 400 | Precisa da data para buscar; pula ferramenta com JSON + pensamento desligado; para cedo com prompts longos em low; cede a insistência em chatbots; sem fallback de recusa |

### 8.5 Por que essas técnicas funcionam (lógica por trás)
- **Clareza e contexto:** o modelo não conhece suas normas; quanto menos ele precisa inferir, menos erra. A explicação do motivo permite **generalizar** para casos não listados.
- **Exemplos:** demonstram formato, tom e fronteiras melhor que descrições abstratas; diversidade evita que ele copie padrões acidentais.
- **XML e ordem:** separam papéis do conteúdo (instrução × dado × exemplo), reduzindo interpretações equivocadas; documentos no topo e pergunta no fim melhoram o foco em contexto longo.
- **Citações primeiro:** obrigam o modelo a ancorar a resposta no texto real, filtrando o irrelevante e reduzindo alucinação.
- **Linguagem calma e regras com escopo:** modelos atuais seguem instruções com mais fidelidade e literalidade; ênfase excessiva e absolutos viram **comportamento exagerado**.
- **Effort em vez de instruções de pensamento:** o pensamento adaptativo é calibrado pelo effort e pela complexidade; o parâmetro é um controle mais confiável que texto.
- **Histórico append-only:** blocos de pensamento são validados por prefixo; mexer no passado invalida o raciocínio preservado e o cache, elevando custo e erros.
- **Separar descoberta de filtragem (revisão de código):** como o modelo obedece critérios de corte, pedir cobertura total e filtrar depois maximiza o recall.
- **Verificadores com contexto novo:** subagentes verificadores sem o viés do trabalho original tendem a superar a autocrítica.
- **Conteúdo não confiável só em `tool_result`:** o modelo é treinado para tratar instruções ali com ceticismo; misturar dados em `system` ou no texto do usuário apaga essa fronteira.

---

*Fim do relatório. Fonte: Claude Platform Docs (pt-BR), aba "Melhores práticas", lida em 12/11/2026. Os números de testes são os reportados pela Anthropic nas páginas e devem ser validados nas suas próprias avaliações.*
