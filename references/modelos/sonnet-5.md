### 4.8 Claude Sonnet 5

**Perfil:** forte em programação e tarefas agênticas; funciona bem com prompts do Sonnet 4.6.

**Comprimento:** calibrado pela complexidade (curto no simples, longo em análises abertas). Para reduzir: respostas concisas, sem contexto não essencial, exemplos mínimos; **exemplos positivos** > proibições.

**Effort:** padrão `high` (igual ao Sonnet 4.6); `xhigh` para o código/agêntico mais difícil; `max` = capacidade máxima sem restrição de tokens; `medium` para custo; `low` para tarefas curtas sensíveis à latência.
- **Mapeamento de migração:** **Sonnet 5 medium ≈ Sonnet 4.6 high**; **Sonnet 5 high ≈ Sonnet 4.6 max**. Em benchmarks, compare pelo **comprimento de pensamento observado**, não pelo nome do nível.
- Respeita effort estritamente (risco de pensamento insuficiente em low) → suba o effort; se precisar de low, oriente que a tarefa exige raciocínio multietapas.
- **Pensamento adaptativo ativado por padrão** (requisições sem `thinking` rodam com adaptativo — mudança vs. 4.6). Desligar: `thinking: {type: "disabled"}`. Revise `max_tokens` (limite rígido para pensamento + texto). Quem usava pensamento desligado no 4.6: teste **ligado com effort menor**.
- Acionamento direcionável (instrução "pensar só quando melhora; na dúvida, responder direto").
- **Extended thinking manual (`budget_tokens`) não suportado → erro 400** (descontinuado no 4.6, removido no 5).
- Em high/xhigh/max deixe margem em `max_tokens`; orçamento apertado → resposta quase toda pensamento + texto truncado com `stop_reason: "max_tokens"` (solução: aumentar `max_tokens` ou ir para medium).
- **Novo tokenizador: ≈30% mais tokens para o mesmo texto** → limites de `max_tokens` do 4.6 podem truncar.

**Uso de ferramentas:** mais agêntico que o 4.6 (usa ferramentas e ciclos de autoverificação com mais facilidade). **Com pensamento desligado, usa menos ferramentas/buscas** → incentive explicitamente. High/xhigh aumentam muito o uso em busca e código. Descreva **por que e como** usar ferramentas (ex.: busca na web).

**Progresso:** atualizações regulares e melhores; remova scaffolding forçado ("a cada 3 chamadas…"); se não servir, descreva e dê exemplos.

**Seguimento literal:** como o Opus 4.8 — declare o escopo para aplicar amplamente.

**Tom:** reavalie prompts de estilo; para voz calorosa, instrução de tom colaborativo. **`temperature`, `top_p` e `top_k` → erro 400** no Sonnet 5 (novo para a classe Sonnet) → remova-os e use instruções para tom/variedade.

**Design/frontend:** pode se fixar num estilo visual padrão (inadequado para dashboards, dev tools, fintech, saúde, corporativo). Instruções genéricas só trocam de paleta fixa. Mesmas duas abordagens do Opus 4.8: **especificar alternativa concreta** (mesmo exemplo da landing page AEFRM) ou **propor 4 direções visuais** antes de construir (forma recomendada de variedade, já que `temperature` não é aceito) + `<frontend_aesthetics>` curto. A skill **frontend-design** traz tratamento mais completo.

**Programação interativa:** effort xhigh/high, modo automático, menos interações, especificar tudo no primeiro turno (igual ao Opus 4.8).

**Revisão de código:** mesmo efeito de harness do Opus 4.8 (instruções de "só alta gravidade" reduzem recall medido) → pedir **cobertura total com confiança e gravidade**, filtrar em etapa separada, ou limite concreto de relato; validar por recall/F1.

**Computer use:** `computer_toolset_20260801`, `computer_20251124`, `browser_toolset_20260801`; máx. 2576px / 3,75MP; 1080p recomendado; 720p ou 1366×768 para custo.

