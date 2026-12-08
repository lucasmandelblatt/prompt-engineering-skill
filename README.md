# prompt-engineering

Skill para o Claude Code que transforma uma ideia informal em um prompt pronto para o cenário: chat, system prompt, agente, subagente, skill ou API do Claude. Ela também critica o pedido, recomenda modelo e `effort` e diz como testar o resultado. Está em português do Brasil.

## Instalação

```bash
git clone https://github.com/lucasmandelblatt/prompt-engineering-skill.git ~/.claude/skills/prompt-engineering
```

Abra uma sessão nova do Claude Code e digite `/prompt-engineering` seguido do seu objetivo.

Para atualizar:

```bash
git -C ~/.claude/skills/prompt-engineering pull
```

A skill registra o que aprende com você em `~/.claude/prompt-engineering-aprendizados.md`, um arquivo local criado no primeiro uso.

## Origem do conteúdo

A pasta `references/` é um **resumo não oficial**, em palavras próprias, da documentação da Anthropic em [platform.claude.com/docs](https://platform.claude.com/docs/pt-BR), aba "Melhores práticas", lida em 12/11/2026. A documentação original e seu conteúdo pertencem à Anthropic. Este projeto não é afiliado à Anthropic nem endossado por ela.

O resumo pode ter erros e fica desatualizado com o tempo. Em caso de divergência, vale a documentação oficial. Os blocos de prompt são paráfrases, não o texto literal.

## Licença

A licença MIT (arquivo `LICENSE`) cobre somente `SKILL.md` e `README.md`. Ela não cobre a pasta `references/`.
