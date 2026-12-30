# Editor de pautas

Agente para o [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) que monta a pauta semanal de notícias de tecnologia para público leigo, em português europeu.

## O que faz

- Procura nas fontes de `fontes.md` as notícias dos últimos 7 dias.
- Escolhe até 5, cada uma com título, descrição de no máximo uma linha e link.
- Guarda a pauta em `pautas/pauta-AAAA-MM-DD.md` e `.html`.
- Abre a página HTML no navegador (Windows).

## Como usar

Abre o Claude Code na pasta do repositório e pede:

> Monta a pauta desta semana.

## Estrutura

| Caminho | Conteúdo |
| --- | --- |
| `.claude/agents/editor-de-pautas.md` | Definição do agente |
| `CLAUDE.md` | Quando usar o agente e onde guardar correções |
| `fontes.md` | Fontes a acompanhar e público-alvo |
| `aprendizados.md` | Correções que o agente deve seguir |
| `pautas/` | Pautas geradas |

## Limitações

- A restrição ao uso do terminal é uma instrução, não um bloqueio técnico. Confirma cada comando antes de o autorizar.
- Revê as notícias antes de publicar.
