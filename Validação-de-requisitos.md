# Validação de requisitos
## Funcionalidades principais (por ordem de importância)
> **1. Manter perfil de usuário:** O usuário se cadastra no primeiro acesso e pode editar ou apagar sua conta a qualquer momento.

> **2. Cadastrar um pedido:** O usuário cadastra um pedido de empréstimo de itens ( alicate, farinha, bicicleta...) ou dicas de prestadores de serviços localizados na região (encanador, pedreiro...)

> **3. Responder a um pedido:** O usuário tem acesso à lista de pedidos dos usuários na sua região (raio de busca é definido pelo usuário) e pode atender à um pedido, podendo entrar em contato com o usuário que fez o pedido através da plataforma e gerar um empréstimo.

> **4. Emprestar ou tomar item emprestado:** O usuário envia ou recebe um pedido de empréstimo, ao aceitar, cria-se um empréstimo, com instruções como data de retirada e data prevista de devolução. Os usuários podem manter contato através da plataforma e o usuário credor deve informar se o item emprestado foi devolvido dentro do prazo e nas condições em que foi cedido. Existe a possibilidade da implementação de um sistema de feedback e reputação, onde os usuários envolvidos em cada empréstimo podem deixar um comentário sobre como foi a experiência. Estes feedbacks ficariam atrelados aos usuários e poderiam ser consultados por outros usuários como referência.

> **5. Cadastrar itens disponíveis:** O usuário pode cadastrar, previamente, coisas que estariam disponíveis para empréstimo ou serviços prestados por ele.

> **6. Relatório de histórico de ações:** O usuário tem acesso a todo seu histórico de ações na plataforma, organizados por data e tipo de ação (empréstimo, pedido...). Nesta janela seria possível consultar os empréstimos e pedidos ativos no momento.

## Matriz CRUD:

| Funcionalidade x Entidade               | Usuários | Itens | Empréstimos | Pedidos |
|-----------------------------------------|:--------:|:-----:|:-----------:|:-------:|
| Manter perfil de usuário                |   CRUD   |       |             |         |
| Cadastrar um pedido (item ou serviço)   |    RU    |       |             |   CRUD  |
| Responder a um pedido                   |    RU    |       |      C      |    R    |
| Emprestar ou tomar item emprestado item |    RU    |   RU  |     CRUD    |   RUD   |
| Cadastrar itens disponíveis             |    RU    |  CRUD |             |         |
| Relatório de Historico de Ações         |     R    |   R   |      R      |    R    |

## Matriz Perfil x Funcionalidade:

| Funxionalidae x Perfil                | Usuário |
|---------------------------------------|:-------:|
| Manter perfil de usuário              |    x    |
| Cadastrar um pedido (item ou serviço) |    x    |
| Responder a um pedido                 |    x    |
| Emprestar ou tomar item emprestado    |    x    |
| Cadastrar itens disponiveis           |    x    |
| Relatório de histórico de ações       |    x    |

