# Requisitos do Projeto

Detalhes dos requisitos funcionais e não funcionais.

## Requisitos Funcionais (RF) - Ações do Usuário

* **RF1: Módulo de Autenticação**
    * **Descrição:** O usuário deve ser capaz de criar uma conta e fazer login para acessar suas informações financeiras de forma segura.
    * **Funcionalidades:** Páginas de `Cadastro` e `Login` com validação de dados.

* **RF2: Módulo de Dashboard e Resumo Financeiro**
    * **Descrição:** Exibe um resumo visual e numérico das finanças do usuário.
    * **Funcionalidades:** Bloco de "Saldo Atual", blocos para Ganhos, Gastos e Economias. Inclui gráficos de situação financeira atual.

* **RF3: Módulo de Gestão de Ganhos e Gastos**
    * **Descrição:** Permite que o usuário registre todas as suas entradas e saídas de dinheiro.
    * **Funcionalidades:** Formulários para cadastrar Ganhos e Gastos. Cada item deve ter `nome`, `valor`, `data` e `categoria (tag)`. O usuário pode `editar` e `excluir` registros.

* **RF4: Módulo de Visão Geral (Overview)**
    * **Descrição:** Apresenta uma lista detalhada e paginada de todas as transações.
    * **Funcionalidades:** Tabela ou lista com `nome`, `valor`, `categoria` e `data`. Inclui opções de `paginação` e `filtros` por tipo (ganho/gasto), categoria e período.

* **RF5: Módulo de Gerenciamento de Assinaturas e Parcelas**
    * **Descrição:** Ajuda o usuário a acompanhar despesas recorrentes e pagamentos de compras parceladas.
    * **Funcionalidades:** Listagem de assinaturas mensais e de itens parcelados com o `número de parcelas pagas` e `restantes`.

* **RF6: Módulo de Configurações da Conta**
    * **Descrição:** Permite ao usuário gerenciar seus dados pessoais e de perfil.
    * **Funcionalidades:** Formulário para `alterar dados pessoais` e `senha`. Exibe informações como o `salário` cadastrado.

* **RF7: Módulo de Relatórios Detalhados**
    * **Descrição:** Oferece uma análise aprofundada das finanças através de gráficos e tabelas.
    * **Funcionalidades:** `Gráfico de gastos por categoria`, `gráfico de evolução de saldo mensal/anual`. **Inclui um relatório comparativo entre o gasto atual e o teto máximo de gastos.**

* **RF8: Módulo de Gestão de Tags/Categorias**
    * **Descrição:** Permite a personalização das categorias de ganhos e gastos.
    * **Funcionalidades:** CRUD (Criar, Ler, Atualizar, Deletar) para tags.

* **RF9: Módulo de Wishlist (Opcional)**
    * **Descrição:** Permite ao usuário listar itens que deseja adquirir no futuro, para auxiliar no planejamento financeiro.

## Requisitos Não Funcionais (RNF) - Qualidade e Desempenho

* **RNF1: Otimização e Desempenho:**
    * **Descrição:** A aplicação deve ser carregada de forma rápida e eficiente.
    * **Estratégia:** Uso de **Lazy Loading** para carregar módulos como `Relatórios` e `Configurações` apenas quando o usuário acessá-los.

* **RNF2: Proteção e Segurança:**
    * **Descrição:** As informações do usuário devem ser privadas e seguras.
    * **Estratégia:** Implementar **Guards de Rota** no Angular para impedir o acesso a páginas internas sem que o usuário esteja autenticado.

* **RNF3: Consumo de API:**
    * **Descrição:** A aplicação precisa persistir os dados dos usuários.
    * **Estratégia:** Consumo de uma **Web API RESTful**. Inicialmente com `JSON-Server` para simular o backend e, podendo migrar para um backend real se necessário.

* **RNF4: Gerenciamento de Versão:**
    * **Descrição:** Utilização de uma ferramenta de controle de versão para gerenciar o desenvolvimento em equipe.
    * **Estratégia:** Usar o **Git** para controle de versão e o **GitHub** para hospedagem do código-fonte.

* **RNF5: Padrão de Commits e Fluxo de Trabalho:**
    * **Descrição:** Manter um histórico de commits clean, atômicos e fáceis de entender.
    * **Estratégia:** Utilizar o padrão **Conventional Commits** e adotar o **GitFlow** para o gerenciamento de branches.