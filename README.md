# claude-config

Fonte oficial das orientações gerais do Claude Code para todos os projetos.

O arquivo [`CLAUDE.md`](./CLAUDE.md) deste repositório é a fonte de verdade. Ele fica linkado em `~/.claude/CLAUDE.md` via symlink, então qualquer edição feita aqui (e commitada) já vale para todas as sessões do Claude Code na máquina.

## Como funciona

```
~/.claude/CLAUDE.md  →  symlink  →  ~/claude-config/CLAUDE.md (este repo)
```

## Agentes executores

A pasta [`agents/`](./agents) guarda os agentes usados pela regra "Opus planeja, agentes executam" (seção 2 do `CLAUDE.md`):

| Agente | Modelo | Papel |
|---|---|---|
| `executor-haiku` | Haiku | Trabalho mecânico e bem especificado |
| `executor-sonnet` | Sonnet | Trabalho que exige julgamento |
| `revisor-sonnet` | Sonnet | Revisão final, só leitura |

Para valerem em todos os projetos do computador, linke a pasta uma vez:

```bash
ln -s ~/claude-config/agents ~/.claude/agents
```

Se `~/.claude/agents` já existir, mova os arquivos de lá para `agents/` neste repo antes de criar o link.

Em sessões na nuvem de outros repositórios, o `~/.claude` do computador não existe. Nesses casos a regra continua valendo pelo texto do `CLAUDE.md` (o Opus chama o agente genérico passando o modelo), desde que o `CLAUDE.md` esteja presente. Para garantir os agentes fixos lá, copie `agents/` para `.claude/agents/` do repositório.

## Editando

Edite o `CLAUDE.md` normalmente, revise com `git diff`, e commit:

```bash
cd ~/claude-config
git add CLAUDE.md
git commit -m "docs: atualiza orientações gerais"
git push
```

## Projetos específicos

Este repositório guarda apenas as orientações **gerais**. Projetos individuais devem ter seu próprio repositório no GitHub, cada um com seu próprio `CLAUDE.md` local complementando este (ver seção 12 do documento).
