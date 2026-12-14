# Git e GitHub · anotações do Codédex

Neste fork registrei a prática do capítulo 2 do curso de Git e GitHub do Codédex. [Pull request do exercício neste fork](https://github.com/marcosvs11/github-chapter-2-sandbox/pull/1).

## Começar e registrar alterações

| Comando | Uso |
| --- | --- |
| `git init` | Iniciar um repositório na pasta atual. |
| `git clone <url>` | Criar uma cópia local de um repositório existente. |
| `git remote -v` | Consultar os nomes e endereços dos repositórios remotos. |
| `git status` | Conferir a branch atual e o estado dos arquivos. |
| `git add README.md` | Preparar a versão atual do README para o próximo commit. |
| `git commit -m "docs: revisa anotações de Git"` | Registrar localmente as alterações preparadas. |

## Trabalhar com branches

- `git branch` lista as branches locais. `git branch -m novo-nome` renomeia a branch atual.
- `git switch nome` muda para uma branch existente. `git switch -c nome` cria uma branch e muda para ela.
- `git checkout -b nome` também cria uma branch e muda para ela.
- `git merge nome` integra a branch indicada à branch atual.

## Colaborar pelo GitHub

Um **fork** é uma cópia do repositório na minha conta do GitHub. Posso clonar esse fork para trabalhar no computador.

Com `git push -u origin nome`, envio a branch local indicada ao remoto e configuro seu acompanhamento. Com `git pull`, busco e integro as alterações da branch remota acompanhada, conforme a configuração do Git.

Um **pull request** é uma proposta de integração entre branches. Posso abri-lo pelo GitHub ou com `gh pr create` na GitHub CLI. Antes do envio, confiro o repositório de destino, a branch de base e as alterações propostas.
