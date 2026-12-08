# Engenharia de Prompts para o Claude — Relatório de Extração

**Fonte:** Claude Platform Docs (pt-BR), aba "Melhores práticas" — platform.claude.com/docs/pt-BR
**Data da leitura:** 12/11/2026
**Escopo:** todas as páginas da aba (Casos de uso, Engenharia de prompt, Testar e avaliar, Glossário, Recursos adicionais), com leitura detalhada da seção de Engenharia de prompt (Visão geral, Melhores práticas de prompting e as 9 páginas específicas por modelo).

> Nota de método: este relatório condensa e reorganiza o conteúdo com palavras próprias. Os "modelos de prompt" aparecem como paráfrases que preservam a intenção e os elementos-chave das instruções originais (que estão em inglês na documentação). Para o texto literal de qualquer bloco, consulte a página correspondente indicada em cada seção. Números de testes citados (ex.: "cerca de 30%") são os que a Anthropic reporta nas páginas.

---

## Sumário

1. Mapa da documentação lida
2. Visão geral da engenharia de prompts (pré-requisitos, quando e como)
3. Melhores práticas de prompting (referência central)
   - 3.1 Princípios gerais
   - 3.2 Saída e formatação
   - 3.3 Uso de ferramentas
   - 3.4 Pensamento e raciocínio
   - 3.5 Sistemas agênticos
   - 3.6 Dicas por capacidade (visão, frontend, dosagem de medicamentos)
   - 3.7 Considerações de migração
4. Guias específicos por modelo (Fable 5.2, Fable 5.1, Fable 5, Opus 5.5, Opus 5, Opus 4.8, Sonnet 5.5, Sonnet 5, Haiku 5.5)
5. Testar e avaliar (critérios de sucesso, avaliações, guardrails)
6. Guias de casos de uso
7. Glossário e recursos adicionais
8. Síntese: regras de ouro, checklists e tabela comparativa entre modelos

---

## 1. Mapa da documentação lida

**Casos de uso:** Visão geral · Roteamento de tickets · Agente de suporte ao cliente · Moderação de conteúdo · Resumo jurídico · Agente de comércio.

**Engenharia de prompt:** Visão geral · Melhores práticas de prompting · Prompting para Claude Fable 5.2 · Fable 5.1 · Fable 5 · Opus 5.5 · Opus 5 · Opus 4.8 · Sonnet 5.5 · Sonnet 5 · Haiku 5.5.

**Testar e avaliar:** Definir sucesso e criar avaliações · Reduzir latência · Reduzir alucinações · Aumentar a consistência da saída · Mitigar jailbreaks · Reduzir vazamento de prompt.

**Outros:** Glossário · Recursos adicionais.

---

## 2. Visão geral da engenharia de prompts

### 2.1 Antes de começar (pré-requisitos)
A documentação parte do princípio de que você já tem três coisas:
1. **Critérios de sucesso claros** para o caso de uso.
2. **Formas de testar empiricamente** contra esses critérios (avaliações).
3. **Um primeiro rascunho de prompt** a ser melhorado.

Se faltar qualquer um, a recomendação é construir isso antes (ver seção 5 deste relatório). Sem rascunho? Existe um "gerador de prompts" (receita de *metaprompt* no Claude Cookbook) que cria um primeiro esboço.

### 2.2 Quando fazer engenharia de prompts
- Prompting resolve critérios que **dependem do comportamento do modelo** (qualidade, formato, tom, precisão).
- **Nem toda falha é problema de prompt.** Latência e custo, por exemplo, muitas vezes se resolvem mais facilmente **trocando de modelo**.

### 2.3 Como fazer
- Todas as técnicas (clareza, exemplos, XML, papéis, pensamento, encadeamento) estão concentradas em **"Melhores práticas de prompting"**, descrita como a "referência viva".
- Para prática geral além do Claude: post do blog da Anthropic sobre boas práticas de engenharia de prompts.

### 2.4 Tutoriais interativos
- **Tutorial no GitHub:** repleto de exemplos sobre fundamentos; foi escrito para os modelos Claude 3 — onde divergir, vale o guia de Melhores práticas.
- **Tutorial no Google Sheets:** versão mais leve, em planilha interativa.

---

