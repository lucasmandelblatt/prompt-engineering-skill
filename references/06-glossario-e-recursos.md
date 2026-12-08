## 7. Glossário e recursos adicionais

### 7.1 Glossário (termos-chave, resumidos)
- **Context window (janela de contexto):** quantidade de texto que o modelo consegue consultar ao gerar — a "memória de trabalho", distinta do corpus de treinamento. Maior janela = prompts mais longos e coerência em conversas extensas.
- **Fine-tuning:** treinar um modelo pré-treinado com dados adicionais para imitar padrões do conjunto. O Claude já passou por fine-tuning como assistente; a **Claude API não oferece fine-tuning** atualmente (falar com o contato na Anthropic se houver interesse).
- **HHH (helpful, honest, harmless):** estrutura de pesquisa que orienta o treinamento do Claude — útil (resolve a tarefa da melhor forma), honesto (não alucina, reconhece limites e incertezas), inofensivo (não ofensivo/discriminatório; recusa educadamente atos perigosos ou antiéticos e explica). Diferente do slogan "AI assistant for life and work".
- **Latency (latência):** tempo entre enviar o prompt e receber a saída; afetada por tamanho do modelo, hardware, rede e complexidade do prompt/resposta.
- **LLM:** modelos de linguagem com muitos parâmetros, treinados em grandes volumes de texto; o Claude é um LLM com fine-tuning e RLHF.
- **MCP (Model Context Protocol):** protocolo aberto que padroniza como aplicações fornecem contexto a LLMs — "uma porta USB-C para aplicações de IA".
- **MCP connector:** recurso (beta) para conectar servidores MCP direto pela Messages API, sem construir um cliente MCP.
- **Pretraining:** treino inicial em texto não rotulado para prever a próxima palavra; modelos só pré-treinados não seguem instruções bem — fine-tuning e RLHF os refinam.
- **RAG (retrieval augmented generation):** recuperar informação de uma base externa em tempo de execução e passá-la na janela de contexto junto com a consulta; reduz dependência de memorização e melhora precisão factual; depende da qualidade da base e da recuperação.
- **RLHF:** aprendizado por reforço a partir de feedback humano (humanos ranqueiam respostas; o modelo aprende a preferir as melhor ranqueadas).
- **Temperature:** controla aleatoriedade; alta = mais criativa/diversa; baixa = mais conservadora. **Mesmo com temperatura 0 a saída não é totalmente determinística.** (Lembrete: no Sonnet 5, `temperature`/`top_p`/`top_k` retornam erro 400.)
- **TTFT (time to first token):** tempo até o primeiro token da saída; essencial em chat e apps interativos.
- **Tokens:** menores unidades do modelo (palavras, subpalavras, caracteres, bytes). Em modelos anteriores, ≈**3,5 caracteres em inglês por token**; **Claude 4.7+ e Mythos Preview** usam tokenizador novo que gera **≈30% mais tokens** para o mesmo texto. Use a contagem de tokens do modelo-alvo para números exatos.

### 7.2 Recursos adicionais
- **Aprendizado:** Inícios rápidos (apps implantáveis), Cursos (lições passo a passo), **Claude Cookbook** (exemplos replicáveis — inclui metaprompt/gerador de prompts e receita da ferramenta de recorte), Guias de casos de uso, Glossário.
- **Para ingestão por IA:** "Introdução à API para ingestão pelo Claude" (guia conciso) e **llms.txt** (índice da documentação otimizado para LLMs).
- **Tutoriais de prompting:** GitHub (escrito para Claude 3) e Google Sheets (versão leve).

---

