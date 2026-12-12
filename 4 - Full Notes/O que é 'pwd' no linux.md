
data: 11.12.2026
horário: 22:50
Tags: [[Programação]]

---

No Linux, **`pwd`** significa **Print Working Directory** ("imprimir diretório de trabalho") e serve para mostrar na tela o caminho completo da pasta onde você está no terminal. 

Como funciona e exemplos de uso

Ao digitar `pwd` e apertar Enter, o sistema exibe o caminho absoluto a partir da raiz (`/`) até o diretório atual:

- `pwd` — exibe algo como `/home/seu-usuario/projetos`.

- `pwd -L` (ou `--logical`) — mostra o caminho lógico, mantendo o nome de links simbólicos caso você tenha entrado por um.

- `pwd -P` (ou `--physical`) — mostra o caminho físico real, resolvendo os links simbólicos para o diretório original.

Equivalentes e variações

- **Variável de ambiente `$PWD`**: guarda o caminho do diretório de trabalho atual (frequentemente usada em scripts).

- **Outros sistemas**: no prompt do DOS/Windows, um comportamento parecido ocorre ao digitar `cd` sem argumentos.

- **Atenção**: não confunda `pwd` com `passwd`, que serve para trocar a senha do