# Planejamento e Metodologia

Nosso grupo utilizará uma metodologia ágil, com um quadro **Kanban** para gerenciar as tarefas, e um fluxo de trabalho com **GitFlow** para o controle de versão.

## Fluxo de Trabalho GitFlow

* **`main`:** A branch principal, que contém a versão **estável** e pronta. Apenas commits de `release` e `hotfix` são mesclados aqui.
* **`develop`:** A branch de desenvolvimento, onde integramos todas as funcionalidades (`features`) finalizadas.
* **`feature/<nome-da-feature>`:** Branches criadas a partir de `develop` para desenvolver uma **nova funcionalidade**. Exemplo: `feature/adicionar-ganho`.
* **`hotfix/<nome-da-correcao>`:** Branches criadas a partir de `main` para **corrigir bugs urgentes**.
* **`release/<versao>`:** Branches criadas a partir de `develop` para **preparar uma nova versão** para a branch `main`.

## Padrão de Commits

Cada commit deve começar com um prefixo seguido de uma breve descrição. Isso nos ajuda a automatizar a geração de changelogs e a entender o histórico do projeto de forma mais rápida e organizada.

* `[FEAT]:` - Adiciona uma nova funcionalidade.
    * Exemplo: `[FEAT]: Adicionando formulário de cadastro de gastos`
* `[FIX]:` - Corrige um bug.
    * Exemplo: `[FIX]: Corrigindo erro na listagem de overview`
* `[REFACTOR]:` - Refatora o código sem alterar a funcionalidade.
    * Exemplo: `[REFACTOR]: Mudando a estrutura de pastas dos componentes`
* `[DOCS]:` - Alterações na documentação.
    * Exemplo: `[DOCS]: Atualização a wiki com a estrutura da API`
* `[STYLE]:` - Alterações de layout e estilização (CSS).
    * Exemplo: `[STYLE]: Ajustando espaçamento da tela de login`