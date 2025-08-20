# Requisitos do Sistema de Controle Financeiro

| ID  | Título do Requisito           | Descrição do Requisito                                                                                   |
|-----|-------------------------------|----------------------------------------------------------------------------------------------------------|
| 1   | Login de Usuário              | O site deve exibir um menu de login, onde o usuário informa nome e senha para acessar o sistema.         |
| 2   | Tela de Lançamento            | Após o login, o usuário visualiza uma tela para criar lançamentos de receitas e despesas.                |
| 3   | Cadastro de Lançamento        | O usuário pode cadastrar receitas ou despesas informando descrição(100 caracteres), data (padrão data de hoje) e valor(máscara '0,00' até 12 dígitos, incluindo decimais), todos campos obrigatórios. Ao não informar um campo deve ser emitida a mensagem de erro: Preencha todos os campos corretamente! |
| 4   | Listagem de Lançamentos       | Abaixo da tela de cadastro, deve ser exibida uma tabela chamada 'Listagem' contendo tipo, descrição, data e valor de todos os lançamentos já efetuados. |
| 5   | Edição de Lançamento          | O usuário pode editar qualquer lançamento já cadastrado.                                                 |
| 6   | Exclusão de Lançamento        | O usuário pode excluir qualquer lançamento já cadastrado.                                                |
| 7   | Totalizador de Saldos         | Abaixo da listagem, deve ser exibido o total de receitas (em verde), despesas (em vermelho) e o saldo final (em azul).|
| 8   | Tema Escuro                   | A interface do aplicativo deve ser em tom escuro cor: #181818.                         |
| 9   | API REST                      | O sistema deve disponibilizar uma API REST para autenticação, cadastro, edição, exclusão, listagem de lançamentos e consulta de totalizador. |
| 10  | Performance                   | A API deve suportar múltiplos usuários e operações simultâneas, mantendo tempo de resposta inferior a 1s para operações comuns e inferior a 500ms para consulta do totalizador, sem retornar erros HTTP 5xx sob carga. |
