### 3.6 Dicas por capacidade

#### a) Visão
- **Opus 4.5/4.6** têm visão melhor: processamento de imagens, extração de dados, múltiplas imagens no contexto, leitura de screenshots/UI em computer use; vídeos podem ser analisados **quebrando em frames**.
- Técnica eficaz: dar uma **ferramenta de recorte (crop/zoom)** ou skill de agente — melhora consistente nas avaliações de imagem. Há receita da ferramenta de recorte no Cookbook.

#### b) Design de frontend
- Sem orientação, modelos convergem para padrões genéricos — a estética **"AI slop"**.
- Bloco `<frontend_aesthetics>` — pontos-chave:
  - **Tipografia:** fontes bonitas e incomuns; evitar Arial e Inter.
  - **Cor e tema:** estética coesa com **variáveis CSS**; **cores dominantes com acentos fortes** superam paletas tímidas e uniformes; inspiração em temas de IDE e estéticas culturais.
  - **Movimento:** animações e microinterações; CSS puro em HTML; biblioteca Motion em React; priorizar **momentos de alto impacto** (um carregamento orquestrado com revelações escalonadas via `animation-delay` encanta mais que microinterações espalhadas).
  - **Fundos:** atmosfera e profundidade (gradientes em camadas, padrões geométricos, efeitos contextuais) em vez de cor sólida.
  - **Evitar:** fontes batidas (Inter, Roboto, Arial, fontes do sistema), clichês de cor (**gradiente roxo em fundo branco**), layouts previsíveis, design genérico sem caráter.
  - Variar entre temas claros/escuros, fontes e estéticas; o modelo ainda converge para escolhas comuns (ex.: **Space Grotesk**) — "pensar fora da caixa".
- Mais: post do blog sobre melhorar frontend com skills; definição completa da skill; **Claude Design** para design interativo fora da API.

#### c) Dosagem de medicamentos
- Se usuários puderem perguntar sobre doses, adicionar **o bloco `<medical_guidance>` do modelo correspondente, exatamente como escrito** (há versões para: Fable 5.2; Fable 5.1/Fable 5/Opus 5.5/Opus 5/Opus 4.8/4.7/4.6/Sonnet 5.5/Sonnet 5; Haiku 5.5; Sonnet 4.6; Haiku 4.5).
- Lógica comum: vale quando a pessoa diz que o remédio é **para uma criança** (e não é profissional de saúde a trabalho); a dose infantil depende de peso/idade e do produto; **o rótulo é a fonte mais confiável**; sem idade/peso, perguntar ambos; se houver prescrição médica, seguir o rótulo da prescrição e indicar o farmacêutico; com busca na web, achar o rótulo e conferir com cópia oficial (ex.: **DailyMed**); **sem busca/rótulo, não dar número de memória** — encaminhar para a tabela do rótulo, farmacêutico ou pediatra; se o rótulo não cobre a idade/peso ou proíbe uso, dizer isso e encaminhar.
- Variações: a versão do **Haiku 5.5** acrescenta que, se alguém mencionar sofrimento emocional e perguntar sobre dose/limite de um remédio, o Claude não fornece a informação e acolhe o sofrimento; as versões **Sonnet 4.6/Haiku 4.5** são mais restritivas (nenhuma quantidade, tabela ou faixa típica sem o rótulo na conversa; Haiku 4.5 explicita que adultos perguntando do próprio remédio recebem a dose padrão).
- Com busca na web há **latência e custo extras**.

### 3.7 Considerações de migração (de gerações anteriores)
1. **Seja específico** sobre o comportamento desejado.
2. **Use modificadores** que elevem qualidade/detalhe (ex. do painel: "inclua o máximo de recursos… vá além do básico").
3. **Peça recursos explicitamente** (animações, interatividade).
4. **Atualize o pensamento:** 4.6+ usam adaptativo; em 4.7+ `budget_tokens` dá erro 400; controle profundidade com `effort`.
5. **Abandone prefill** no último turno do assistente (4.6+ e Mythos Preview).
6. **Ajuste prompts "anti-preguiça":** modelos 4.6 são mais proativos e reagem em excesso a instruções que antes eram necessárias.
7. **Devolva blocos de pensamento inalterados e mantenha o histórico "append-only":** em Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.5, Sonnet 5.5 e Haiku 5.5, **editar mensagens anteriores, reconstruir `system`/`tools` ou resumir turnos antigos no lugar invalida os blocos de pensamento posteriores**. Use mensagens de sistema no meio da conversa e gerenciamento de contexto no servidor.
- **Sonnet 5.5:** há guia de migração próprio (mudanças incompatíveis vindas do Sonnet 5 e passos a partir do Sonnet 4.6, incluindo remoção de `budget_tokens`).


---

