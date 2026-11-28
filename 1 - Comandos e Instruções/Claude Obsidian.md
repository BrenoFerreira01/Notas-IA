
data: 28.11.2026
horário: 13:30
Tags: 

---

[Claude Obsidian](https://obsidianvaulthub.com/r/AgriciDaniel/claude-obsidian)

Um plugin do claude pra controlar notas do Obsidian

```bash
claude                                   # start Claude Code in your vault folder

/claude-obsidian:wiki                    # set up the vault (shows you a preview first)
/claude-obsidian:wiki-ingest             # turn what is in inbox/ into linked notes
/claude-obsidian:wiki-query              # ask a question, answered from your notes
/claude-obsidian:save                    # keep a good answer as a note
/claude-obsidian:wiki-lint               # health check: dead links, orphans, gaps
```

**Construir e usar o wiki** (5)  

|Habilidade|O que faz|
|---|---|
|`wiki`|Configura um novo cofre ou adota o seu, verifica se está pronto e encaminha sua solicitação|
|`wiki-ingest`|Transforma fontes capturadas em páginas vinculadas com suas fontes registradas|
|`wiki-query`|Respostas do que já está no cofre, somente leitura|
|`save`|Mantém uma resposta ou insight como nota, somente quando você pergunta|
|`wiki-lint`|Encontra links mortos, páginas órfãs, metadados ausentes e seções vazias|

**Ampliar o fluxo de trabalho** (7)  

|Habilidade|O que faz|
|---|---|
|`autoresearch`|Pesquisa limitada na web, somente com seu consentimento, mesclada após revisão|
|`canvas`|Cria e atualiza placas Obsidian Canvas|
|`defuddle`|Planeja uma captura Markdown limpa de uma página da web; o limpador em si é uma ferramenta externa opcional|
|`wiki-fold`|Enrola o log de operações em resumos curtos e rastreáveis|
|`wiki-mode`|Define como as novas notas são arquivadas: Genérico, LYT, PARA ou Zettelkasten|
|`wiki-retrieve`|Pesquisa BM25 local com reclassificação opcional|
|`wiki-cli`|Lê e pesquisa na linha de comando oficial do Obsidian|

**Referência** (3)  

|Habilidade|O que faz|
|---|---|
|`obsidian-markdown`|Marcação correta do Obsidian: links, incorporações, chamadas e propriedades|
|`obsidian-bases`|Tabelas, cartões, filtros e fórmulas nativas .base|
|`think`|Um ciclo de revisão estruturado para decisões difíceis|

## Conheça a tripulação

![Conheça a tripulação: os três agentes somente leitura em um toca-discos. O wiki-ingest lê uma fonte e rascunha páginas, o wiki-lint executa a verificação de integridade do vault e o verificador testa uma alteração proposta. Somente o núcleo da transação grava no cofre.](https://raw.githubusercontent.com/AgriciDaniel/claude-obsidian/HEAD/assets/readme/crew.svg)

Por trás das habilidades, três agentes fazem leituras e verificações pesadas. Todos os três são somente **leitura**: eles devolvem rascunhos e relatórios, e apenas um lugar, o núcleo da transação, grava no seu cofre.

|Agente|O que faz|
|---|---|
|`wiki-ingest`|Lê uma fonte capturada e devolve os rascunhos da página, com o hash que espera que cada alvo tenha|
|`wiki-lint`|Executa o linter do cofre, verifica duas vezes descobertas surpreendentes e retorna um relatório de saúde|
|`verifier`|Executa testes seguros em uma alteração ou versão proposta e classifica o que encontra|

**Construído para:**

- **Pesquisadores e estudantes** que leem muito e querem que cada nota indique sua fonte.
- **Escritores e criadores** que querem que ideias de vídeos, artigos e livros se conectem em vez de se perderem em pastas.
- **Construtores e equipes que mantêm** o conhecimento do projeto em Markdown e querem uma IA que possa pesquisá-lo, citá-lo e mantê-lo organizado.

## Nada se perde

![Nada se perde: Claude registra um hash de cada nota, planeja uma alteração e a aplica como uma transação. Quando a energia acaba no meio da gravação, o diário rebobina o cofre. Quando você edita uma nota durante o planejamento, um conflito interrompe a gravação em vez de sobrescrever sua edição.](https://raw.githubusercontent.com/AgriciDaniel/claude-obsidian/HEAD/assets/readme/safety.svg)

Suas anotações são importantes, então cada alteração no cofre funciona como um salvamento cuidadoso:

1. **Leia primeiro.** Claude lê cada nota que toca e registra uma impressão digital (um hash SHA-256) de cada uma.
2. **Um plano, um aplique.** Os ajudantes podem trabalhar em paralelo, mas apenas devolvem rascunhos. Claude os funde em um plano, verifica-o e aplica-o como uma única transação.
3. **Desfaça se algo quebrar.** Um diário mantém backups durante a escrita. Se a energia acabar na metade,`transaction recover` a alteração inacabada será removida do diário.
4. **Suas edições vencem.** Se você alterar uma nota no Obsidian enquanto Claude estiver planejando, a impressão digital não corresponderá mais e a gravação cessará com um conflito em vez de sobrescrever você.

Pesquisa na Web, pontos de verificação do Git e qualquer coisa que envie dados da sua máquina são etapas separadas que você precisa perguntar primeiro.

**Para os curiosos: como a abóbada é escolhida e protegida**  

O plugin nunca trata sua própria pasta ou cache como seu cofre. Um cofre é escolhido explicitamente: através da`CLAUDE_OBSIDIAN_VAULT` pasta`.claude-obsidian.json` pai inicializada mais próxima ou de uma pasta pai limpa. Se não tiver certeza, sai sem escrever.

A fechadura coordena escritores locais que cooperam com ela. Outros dispositivos e editores externos não o compartilham, portanto, mantenha backups, especialmente quando sincronizar arquivos Canvas ou Base. Leia o contrato de [transação](https://github.com/AgriciDaniel/claude-obsidian/blob/HEAD/skills/wiki/references/operation-transactions.md), o [contrato de proveniência](https://github.com/AgriciDaniel/claude-obsidian/blob/HEAD/skills/wiki/references/provenance.md) e o [guia Compound Vault](https://github.com/AgriciDaniel/claude-obsidian/blob/HEAD/docs/compound-vault-guide.md) para obter todos os detalhes.

## Molde o cofre de acordo com sua maneira de pensar

![Quatro maneiras de arquivar notas: a mesma nova nota chega onde Generic, LYT, PARA ou Zettelkasten a colocariam, enquanto as notas existentes nunca se movem.](https://raw.githubusercontent.com/AgriciDaniel/claude-obsidian/HEAD/assets/readme/modes.svg)

`wiki-mode`define como as novas notas são arquivadas, da maneira que você já gosta de trabalhar. A troca de modos muda onde as novas notas vão e nunca move as antigas.

|Modo|Como as notas são arquivadas|
|---|---|
|**Genérico** (padrão)|Fontes, conceitos, entidades e sessões|
|**LETAL**|Mapas de conteúdo e notas atômicas vinculadas|
|**PARÁGRAFO**|Projetos, Áreas, Recursos e Arquivos|
|**Castelos de Zettel**|IDs estáveis, notas atômicas e links densos|

Mais informações no guia de [modos de metodologia](https://github.com/AgriciDaniel/claude-obsidian/blob/HEAD/docs/methodology-modes-guide.md).

## Como funciona

1. **Capturar.** As fontes entram em`inbox/` . claude-obsidian mantém uma cópia intocada de cada um, nomeada pelo seu conteúdo, antes que qualquer coisa seja resumida.
2. **Chão.** Cada afirmação importante em uma nota está vinculada à fonte que a sustenta. Evidências fracas ou conflitantes permanecem visíveis em vez de serem suavizadas.
3. **Composto.** Pergunte, pesquise, pesquise e use o que o cofre já sabe, para que cada sessão comece com suas anotações e não do zero.

A ideia segue [o padrão LLM Wiki de Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): deixar a IA manter um wiki que você pode ler, em vez de uma caixa preta que você não pode.

**O que pode e o que não pode ler hoje**  

| Entrada ou recurso                 | Suporte hoje                                                                                   |
| ---------------------------------- | ---------------------------------------------------------------------------------------------- |
| Arquivos locais                    | Capturados e mantidos como cópias endereçadas ao conteúdo                                      |
| Imagens                            | Metadados, hash, tamanho e dimensões quando disponíveis                                        |
| PDF e EPUB                         | Metadados, hash e tamanho; ainda não há extração de texto integrada                            |
| Páginas da Web e YouTube           | Preparado como um plano que você aprova; a busca precisa de um executor separado que o aplique |
| OCR                                | Precisa de uma ferramenta externa que você configura                                           |
| Pesquisar (BM25)                   | Local e determinístico                                                                         |
| Reclassificação ou modelos remotos | Opcional, e somente com seu consentimento explícito                                            |
| CLI Obsidiana                      | Opcional para leitura e pesquisa                                                               |

**Referência de linha de comando**  

De um clone deste repositório, o mesmo núcleo está disponível como uma linha de comando portátil:`python3 scripts/claude-obsidian.py` . Os comandos que alteram arquivos mostram primeiro um plano e só se aplicam com o hash do plano.

|Comando|O que faz|
|---|---|
|`doctor --vault PATH`|Mostra qual cofre está selecionado e se está pronto|
|`init PATH`|Planeja e cria um novo cofre|
|`adopt PATH`|Planeja e adota um cofre Obsidian existente|
|`lint --vault PATH`|Executa o exame de saúde|
|`capture plan`/ `capture apply`|Verifica e depois guarda cópias de fontes locais|
|`transaction recover --vault PATH`|Restaura o cofre após uma gravação interrompida|
|`bench --queries FILE --vault PATH`|Mede a qualidade da pesquisa em suas próprias perguntas|

Execute`python3 scripts/claude-obsidian.py --help` ou adicione`--help` a qualquer comando para ver todas as opções.