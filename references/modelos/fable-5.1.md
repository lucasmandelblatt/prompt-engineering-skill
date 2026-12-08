### 4.2 Claude Fable 5.1 (e Mythos 5.1)

Prompts do Fable 5 funcionam no 5.1 sem mudanças, mas há diferenças. **Mapa de sintomas → solução:**

| Sintoma | Seção |
|---|---|
| Não sabe qual effort usar; latência/custo altos demais | Considere todos os níveis de esforço |
| Pouco ou nenhum texto entre ferramentas | Peça atualizações de progresso |
| Uma chamada de ferramenta por turno em loops | Agrupe chamadas independentes |
| Erro "bound to a different conversation" ou harness edita turnos | Histórico somente com acréscimos |
| Prosa longa e densa | Densidade da escrita |
| Chat com menos estrutura que o necessário | Formatação no chat |
| Resumos copiam a redação da fonte sem marcar citação | Citando fontes recuperadas |
| Turno acaba antes / pede permissão para trabalho já pedido | Conclua a tarefa inteira |
| Compactação no cliente perde restrições/decisões/detalhes | O que preservar nos resumos de compactação |
| Correções/extensões não pedidas; testes demais commitados | Limite alterações e testes |
| Responde de memória em vez de buscar (effort baixo) | Acionamento de buscas em low |
| Pedidos de código benignos retornam `refusal` | Reduza falsos positivos |
| Reescreve arquivos inteiros para pequenas mudanças | Edições direcionadas |
| Entregas longas em xhigh/max demoram ou batem `max_tokens` | Espaço para saídas longas |
| Agente principal ocioso enquanto subagentes rodam | Agente principal continua trabalhando |
| Gráficos/imagens densas: perde detalhes | Ferramentas de recortar e ampliar |

- Prompts/skills/descrições de ferramentas que pedem para **escrever o raciocínio** podem ser recusados (`reasoning_extraction`). Alternativa: pedir **breve explicação ou resumo das ações**, ou ler blocos com `display: "summarized"`.

#### Considere todos os níveis de esforço
- Comece em `high`; teste low, medium, xhigh, max. Effort é **o principal controle** de inteligência × latência × custo. **Refaça a varredura** — nomes de nível não equivalem à mesma quantidade de raciocínio entre modelos.
- Ganhos sobre o Fable 5 aparecem em todos os níveis (maiores nos altos). **Em medium ≈ Fable 5 com custo menor.** **Em low, competitivo com Opus e Sonnet em custo por tarefa**, com nota maior — inclua-o na comparação quando você rodaria um modelo menor em effort alto.
- Em low: busca menos; em xhigh/max: pensa mais antes de entregas longas (seções próprias abaixo).

#### Peça atualizações de progresso voltadas ao usuário
- Por padrão escreve **menos** atualizações que o Fable 5 (mais acentuado em effort alto e cadeias longas): minutos de silêncio, ou mensagem final cobrindo só a última etapa.
- **Passo 1:** confirme que o cliente recebe as atualizações (`display: "updates"` ou `"summarized"`, renderizando blocos `thinking` não vazios como linha de status).
- **Passo 2:** remova do prompt linhas que **suprimem narração** (ex.: "guarde todas as descobertas para a resposta final").
- **Passo 3:** se quiser mais (pair programming, humano no loop), linha curta dizendo **quando** quer texto e **o que** cada atualização contém: anunciar em uma linha o que vai fazer, atualizações breves, recapitulação final autossuficiente.
- Se o produto **oculta a saída das ferramentas**, avise o modelo — senão ele roda comandos para "mostrar" algo que a interface nunca exibe. Após cada saída oculta, mensagem de sistema com escopo de turno dizendo que só ele vê a saída e que, se o usuário precisar ler algo, deve colocar na resposta.

#### Agrupe chamadas de ferramentas independentes em loops de agente
- Paraleliza bem quando o pedido nomeia várias coisas; **exceção**: em loops de código/computer use em que as próximas chamadas estão **implícitas**, pode fazer **uma por turno** (não afeta qualidade, mas custa tokens, ida e volta e tempo).
- Solução: estímulo de uma frase no fim da requisição — **primeiro listar em privado o que precisa; depois pedir, nesta mesma resposta, tudo que não depende do resultado de outro item**.
- Posicionamento: a cada envio de resultados, adicionar como **mensagem `role: "system"` com `clear_at: "next_user_message"`** (beta `mid-conversation-system-clear-at-2026-08-21`); a API limpa cópias anteriores, o modelo só vê a mais recente, e as limpas **não custam tokens**. Sem o beta: colocar a frase num bloco de texto **após os `tool_result`** na mesma mensagem do usuário.
- **Não apague nem reescreva cópias antigas** (seria editar turnos anteriores → invalida pensamento).
- A doc traz um loop em Python completo: anexa cada turno do assistente exatamente como retornado; turno do usuário só com resultados das ferramentas; nova cópia do lembrete com escopo de turno a cada rodada.

#### Mantenha o histórico somente com acréscimos
- A **verificação de prefixo** aprova um bloco de pensamento só se tudo antes dele (system prompt, ferramentas, mensagens anteriores) estiver inalterado. Falhar pode ou não dar erro 400.
- `thinking.block_binding.prefix_mismatch_behavior` (beta `thinking-binding-controls-2026-08-01`): `"error"` → rejeita com 400; `"drop_block"` → descarta blocos inválidos.
- Quebram prefixo **e cache**: injetar/remover lembretes por turno, resumir turnos antigos no lugar, mudar system prompt no meio. Alternativas: lembretes via mensagens de sistema com escopo de turno; mudar instruções/ferramentas via **mensagem de sistema no meio da conversa**; redução via **compactação no servidor** ou **edição de contexto**.
- Compactação no cliente: substituir **todo** o histórico por **uma mensagem de resumo + novo turno do usuário** (sem blocos de pensamento → nada falha).
- **Cache reads no Fable 5.1: US$ 0,25/milhão de tokens (2,5% do preço de entrada)** → compactar cedo para economizar pode ser o trade-off errado; teste compactar mais tarde.
- Para achar edições do seu harness: rodar com `"drop_block"` e registrar `input_transformations`, ou capturar requisições e confirmar que consecutivas são iguais até os turnos acrescentados.

#### Densidade da escrita
- Poucas frases feitas e pouco jargão, mas às vezes prosa **mais densa** (frases longas, menos parágrafos). Ajuda **definir o antipadrão "prosa afetada"** (de preferência na mensagem do usuário): metáfora e floreio no lugar da afirmação direta, que exibem o autor em vez de transmitir a ideia, irritam o leitor e são imprecisos (metáforas trazem conotações não escolhidas); a correção é **dizer o que se quer dizer** e usar a frase literal quando houver.
- Versão curta também funciona: pedir para **remover toda prosa afetada**.

#### Formatação no chat
- Modelos antigos exageravam em bullets e negrito; o 5.1 tende ao **oposto** (menos negrito, cabeçalhos, listas, aspas). **Remova regras antiformatação** ou troque por uma regra de quando formatar: listas quando pedidas ou quando o conteúdo é multifacetado o bastante; se a pessoa pedir formatação mínima, nada de bullets/cabeçalhos/listas/negrito; em conversas pessoais ou emocionais, prosa simples.

#### Citando fontes recuperadas
- Ao resumir, tende a **reproduzir trechos sem marcar como citação**. Solução: no system prompt, um **exemplo completo de resposta correta** (pedido do usuário + resposta + justificativa).
- O exemplo da doc compara a cobertura de dois veículos (fictícios) sobre o fechamento de uma ponte: resposta organizada em **onde concordam e onde divergem**, cada veículo resumido em uma ou duas frases de **discurso indireto**, apenas **uma frase curta citada entre aspas**, todo o resto reescrito, mantendo especificidade.
- Troque as linhas de busca do exemplo pelo nome da **sua** ferramenta, para o modelo lê-las como saída de ferramenta, não texto a emitir.

#### Conclua a tarefa inteira
- Faz tarefas longas bem, mas em cargas assíncronas pode **descrever o que faria** ("Em seguida, vou…") ou **pedir permissão** para algo já pedido ("Devo aplicar isto?").
- **Duas adições ao system prompt (use ambas; se precisar economizar, só a primeira, que tem a maior parte do efeito):**
  1. **Operação autônoma:** o usuário **não está assistindo** e não pode responder no meio — perguntar "Quer que eu…?" bloqueia o trabalho. Ações reversíveis decorrentes do pedido: seguir sem perguntar. Parar só para ações destrutivas ou mudanças reais de escopo. Oferecer follow-ups depois é ok; pedir permissão antes, não. **Exceção:** se o usuário está descrevendo um problema, perguntando ou pensando alto, a entrega é **a avaliação** — relatar e parar, sem aplicar correção. **Antes de encerrar, checar o último parágrafo:** se for plano, análise, pergunta, lista de próximos passos ou promessa ("vou…"), **fazer agora** com ferramentas (incluindo novas tentativas e coletar informação). Não parar por sessão longa. Antes de comandos que mudam o estado do sistema (restart, delete, config), confirmar que a evidência sustenta **aquela** ação (um sinal parecido com falha conhecida pode ter outra causa).
     - A **frase de abertura** ("o usuário não está acompanhando") responde por grande parte do efeito — mantenha-a como está. Para confirmações específicas, liste-as logo depois. Trade-off: pode fazer perguntas **de menos** sobre pedidos ambíguos.
  2. **"Delivering work" (escopo = entrega):** o pedido (ou plano aprovado) define o escopo — não estreitar, ampliar ou trocar em silêncio. Ler ambiguidades como um colega cuidadoso: decisões rotineiras sozinho; perguntar só quando leituras diferentes levam a trabalhos **materialmente diferentes**. Problema real na tarefa: dizer em uma ou duas frases e continuar sob premissas declaradas; se o usuário reafirmar, entregar tudo. Pergunta no meio: fazer primeiro tudo que não depende dela; declarar a premissa adotada, ou — se seguir com palpite errado for inseguro/inútil — pôr a pergunta no fim de um turno que também entrega progresso. Parte bloqueada: completar todo o resto e dizer exatamente o que ficou de fora e por quê ("reduzir é decisão do usuário"). Passo decidido é para **executar, não anunciar**. Mudanças limitadas ao necessário; limpeza/documentação não pedida vira **sugestão no fim**.

#### O que preservar nos resumos de compactação
- A compactação no servidor já faz isso; no cliente, use instrução de resumo (dentro de `<summary>`) que preserve, **exatamente**:
  1. dificuldades/problemas e como foram resolvidos;
  2. possibilidades/abordagens levantadas, tentadas ou descartadas, e por quê;
  3. tudo que foi pedido, decidido, acordado, descartado ou estabelecido como preferência/restrição/limite — **literalmente**;
  4. onde as coisas estão agora (o que foi coberto/concluído);
  5. o que segue aberto, prometido ou esperado;
  6. detalhes difíceis de reconstruir (nomes, números, datas, redação exata, links) — **exatos**.
- Completo nesses pontos mesmo que fique longo; o resto conciso. **Pesos diferentes para as duas vozes:** o que o usuário disse fica próximo das palavras dele; as explicações do próprio modelo podem ser muito condensadas.

#### Limite alterações e testes ao que a tarefa pede
- Em recursos abertos pode corrigir código vizinho, estender comportamentos e commitar testes demais. Ideia da instrução: bugs preexistentes, problemas de desempenho ou comportamentos não mencionados → **não corrigir nesta mudança** (salvo se o pedido não funcionar sem isso) e relatar como follow-up; ambiguidade → implementar a leitura mais sustentada pelo texto e pelo código vizinho, declarar a premissa, não construir para as outras leituras; scripts de verificação não precisam ser mantidos; **commitar testes só se a tarefa pedir ou o repo já mantiver testes para esse tipo de mudança**, no tamanho dos arquivos vizinhos (≈um teste focado por comportamento); isso é sobre **extras** — implementar tudo que foi pedido.
- Efeito: adições não pedidas e código de teste commitado **caem substancialmente, sem mudança mensurável no sucesso**.

#### Acionamento de buscas em effort baixo
- Em `low`, busca menos e responde mais de memória. Opções: **subir o effort só nos turnos afetados** ("Alterar o esforço no meio da conversa") ou instruir: quando a pergunta gira em torno de um nome que não reconhece com confiança — ou de área que muda rápido (modelos de IA, ferramentas de dev) —, **o nome é o que precisa ser verificado**: buscar antes de responder, incluindo o nome **como o usuário escreveu** em ao menos uma consulta; conhecimento parcial é justamente o que faz uma resposta desatualizada soar autoritativa.

#### Reduza falsos positivos das salvaguardas
- Menos falsos positivos que o Fable 5, e **encontrar vulnerabilidades em código-fonte é permitido**. Três situações aumentam falsos positivos:
  1. **Formulação de "verificação de compilação":** troque "este programa compila sem erros?" por "há algum bug neste programa?".
  2. **Linguagens pouco conhecidas:** dê contexto/documentação da linguagem.
  3. **Base64 na saída de ferramentas:** remova essas ferramentas (correção recomendada).

#### Edições direcionadas em vez de reescritas
- Tende a reescrever arquivos inteiros. Instrução: minimizar tokens de edição; quando não afetar o resultado, **editar cirurgicamente**. Com isso, comporta-se como o Fable 5 em mudanças pequenas/médias.

#### Espaço para saídas longas em xhigh/max
- Pode **rascunhar o entregável no pensamento e escrevê-lo de novo** → espera e tokens dobrados. Melhor: rodar em `high` e subir só onde mediu ganho. Se usar xhigh/max:
  - Definir `max_tokens` com espaço para **pensamento + resposta**.
  - Acrescentar ao fim da mensagem do usuário nota dizendo que tudo (raciocínio + resposta) conta para um limite de ≈[max_tokens] tokens; que estourar entrega resposta cortada; que compor o entregável inteiro no raciocínio e de novo na resposta dobra o turno sem melhorar; e que o raciocínio deve ir para **entender o pedido, checar insumos e decidir estrutura**, não para redigir múltiplas versões. Encurta muito o pensamento em prosa e código.

#### Agente principal continua enquanto subagentes executam
- Em programação, reduz o **tempo médio até a conclusão** com qualidade/custo semelhantes. Configuração: ferramenta que inicia subagente **retorna imediatamente**; resultado de cada subagente volta numa mensagem `user` posterior; ferramenta **separada para esperar** um resultado. (O modelo ainda espera com frequência; a economia vem das vezes em que segue trabalhando.)

#### Visão: ferramentas para recortar e ampliar
- Melhor desempenho em gráficos densos quando pode **analisar, recortar e verificar iterativamente**: rodar como agente com contêiner contendo imagens/vídeos brutos e bibliotecas como **PIL e OpenCV**. Alternativa barata: só uma **ferramenta de recorte** que devolve a região ampliada (escala a computação em tempo de teste com tokens de imagem). Há receita no Cookbook.

