---
name: salvando-planejamentos
description: Use when an agent or plugin (superpowers, universal-modder, or similar) is about to write planning documents in markdown - specs, designs, plans, backlogs, MODDING_PLAN.md, MODLOG.md, STATUS.md, HANDOFF.md - or create scratch, draft or temporary files for a project, from inside the Notas-IA vault or from any other repository. Use quando for planejar um projeto, continuar um planejamento, ou criar e limpar arquivos temporários ou rascunhos.
---

# Salvando planejamentos

Planejamentos ficam no vault Notas-IA, uma pasta por projeto, para o usuário ler tudo no Obsidian. Este destino é a preferência do usuário e substitui o caminho padrão do plugin, mesmo quando o código está em outro repositório. Um caminho que o usuário pedir na conversa prevalece.

## 1. Resolva os caminhos

- **VAULT**: se o diretório atual está dentro de uma pasta que contém `4 - Full Notes/4.5 - Planejamentos/`, use essa pasta. Senão, `E:\BRENO (2)\Obsidian\Notas-IA`. Se ela não existir ou não aceitar escrita, pare e pergunte ao usuário.
- **PROJETO**: liste `4.5 - Planejamentos/` e reutilize a pasta do projeto, mesmo com grafia diferente ("ZMenu P5R" → `ZMenuP5R-1.04-port`). Se mais de uma servir, pergunte. Sem pasta, crie uma com o nome que o usuário dá ao projeto, ou o nome do repositório. Não use `# ^ [ ] | \ / : * ? " < >`.

Use caminhos absolutos entre aspas: há espaços e parênteses neles.

## 2. Escolha o destino

| Arquivo | Destino |
|---|---|
| Plano, spec, design, backlog, diário, status, handoff | `VAULT/4 - Full Notes/4.5 - Planejamentos/PROJETO/` |
| Rascunho, script descartável, dump, log, saída intermediária | `VAULT/5 - Temp Notes/PROJETO/` |
| Código e documentação que faz parte do produto (README publicado, `AGENTS.md`, contrato de API) | repositório do projeto |

Dentro da pasta do projeto, mantenha o caminho relativo e o formato do plugin:

| Plugin | Caminho em `PROJETO/` |
|---|---|
| superpowers | `docs/superpowers/specs/AAAA-MM-DD-<tema>-design.md`, `docs/superpowers/plans/AAAA-MM-DD-<tema>.md` |
| universal-modder | `MODDING_PLAN.md`, `MODLOG.md`, `STATUS.md`, `HANDOFF.md`, `docs/MIGRATION_STATUS.md`, `docs/HANDOFF.md` |
| outro | o caminho relativo padrão dele |

Esses documentos não recebem o cabeçalho de nota nem entrada em `3 - Indexes/`.

Ao delegar, passe ao subagente os caminhos absolutos das duas pastas, porque ele pode não ter esta skill. Ao citar o plano (por exemplo, na mensagem final do writing-plans), informe o caminho real. Se planos do projeto já existirem fora do vault, avise e só os mova se o usuário pedir.

## 3. Gerencie os temporários

- Crie tudo em `5 - Temp Notes/PROJETO/`, inclusive o que iria para `/tmp` ou para o scratchpad da sessão.
- Passe esse caminho às ferramentas que aceitam destino: `--project-dir` no brainstorming do superpowers, `OUTFILE` em `task-brief` e `review-package`.
- O `sdd-workspace` do superpowers tem caminho fixo (`.superpowers/sdd/` no repositório). Deixe o ledger lá, sem editar o plugin nem mover os arquivos.
- O vault tem backup automático no git. Não grave nele senhas, tokens ou chaves. Antes de gravar dumps ou binários grandes (mais de 50 MB), pergunte onde colocá-los.
- Ao terminar, apague só os temporários que você criou nesta tarefa e que nada mais usa, e a pasta `PROJETO` se ficar vazia. Nunca esvazie `5 - Temp Notes/` nem apague arquivos do usuário ou de outra tarefa. Na dúvida, mantenha e liste.
- Antes de apagar, leve para o planejamento as conclusões que valem guardar.

## Antes de terminar

Confira que nenhum planejamento ou temporário novo ficou no repositório de código ou na raiz do vault (exceto o ledger acima) e informe os caminhos salvos e os temporários mantidos.
