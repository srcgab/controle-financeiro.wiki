Requisitos Funcionais  -> Ações do Usuário (o que o usuário poderá fazer no sistema.)
RF1: Módulo de Autenticação: O sistema deve permitir que usuários se cadastrem (com nome de usuário, e-mail e senha) e façam login.

RF2: Módulo de Dashboard e Resumo Financeiro:

Exibir um dashboard central com o resumo financeiro do usuário.

Mostrar o saldo atual e valores de ganhos, gastos, economias e investimentos.

Apresentar gráficos e relatórios visuais sobre a situação financeira.

RF3: Módulo de Gestão de Ganhos e Gastos:

Permitir o cadastro de novas entradas (salário, renda extra, etc.) e saídas (gastos).

Os gastos e ganhos devem ter nome, valor, categoria (tag) e data.

Permitir a edição e exclusão de itens.

RF4: Módulo de Visão Geral (Overview):

Exibir uma listagem paginada dos últimos ganhos e gastos adicionados.

Permitir filtrar a listagem por categoria, data ou tipo (ganho/gasto).

RF5: Módulo de Gerenciamento de Assinaturas e Parcelas:

Permitir a listagem de assinaturas mensais e a visualização de itens parcelados.

Exibir detalhes das parcelas, como o total pago e o que falta pagar.

RF6: Módulo de Configurações da Conta:

Permitir que o usuário altere seus dados pessoais e informações de login.

Exibir o valor do salário cadastrado.

RF7: Módulo de Relatórios Detalhados:

Acessar uma tela de relatórios com gráficos detalhados (ex: gastos por categoria no mês).

RF8: Módulo de Gestão de Tags/Categorias:

Permitir a criação e edição de tags personalizadas para ganhos e gastos.

RF9: Módulo de Wishlist (Opcional):

Caso essa funcionalidade seja implementada, deve permitir que o usuário adicione itens desejados à uma lista.

Requisitos Não Funcionais (RNF)  -> Qualidade e Desempenho (como o sistema deve funcionar)

RNF1: Otimização e Desempenho:

Utilizar lazy loading para carregar os módulos mais pesados, como o de relatórios e o de configurações da conta, apenas quando o usuário acessá-los.

RNF2: Proteção e Segurança:

As rotas (páginas) do dashboard, relatórios e configurações devem ser protegidas, e só acessíveis após o login.

RNF3: Consumo de API:

O sistema deve consumir dados de uma API, utilizando JSON-Server ou um backend real, para persistir e buscar os dados de usuários, ganhos e gastos.

RNF4: Gerenciamento de Versão:

Todo o código do projeto deve ser versionado usando Git e hospedado no GitHub.

RNF5: Padrão de Commits e Fluxo de Trabalho:

Os commits devem seguir o padrão Conventional Commits (ex: feat: add login page).

Os commits devem ser atômicos, ou seja, cada commit deve ser pequeno e focado em uma única alteração.

O fluxo de trabalho de branches deve seguir o padrão GitFlow ou similar, com branches como main, develop e feature.