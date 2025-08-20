# Casos de Teste e Condições de Teste do Aplicativo Web
## Referência: ISO/IEC 29119-3

## Condições de Teste
1. Autenticação: O sistema deve permitir acesso apenas com usuário e senha válidos.
2. Controle de sessão: O sistema deve bloquear acesso às funcionalidades sem login.
3. Cadastro: O sistema deve permitir cadastro de lançamentos de receita e despesa, respeitando limites de campos.
4. Edição: O sistema deve permitir edição de lançamentos existentes.
5. Exclusão: O sistema deve permitir exclusão de lançamentos existentes.
6. Totalizador: O sistema deve exibir corretamente o total de receitas, despesas e saldo, com cores específicas.
7. Validação de campos: Os campos descrição (até 100 caracteres), data (preenchida por padrão) e valor (máscara 0,00, até 11 dígitos) devem ser obrigatórios e validados.
8. Interface: O sistema deve exibir a interface em tema escuro.
9. Listagem: O sistema deve exibir corretamente a tabela de lançamentos com todas as colunas.

## Casos de Teste

### CT01 - Login com credenciais válidas
| Id | 1 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 1                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Abrir a página de login em http://localhost:4000/login.html.<br>2. Informar usuário "Tester" e senha "12345".<br>3. Clicar em "Entrar". |
| Resultado Esperado  | Usuário é autenticado e redirecionado para a tela de lançamentos      |

### CT02 - Login com credenciais inválidas
| Id | 2 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 1                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Abrir a página de login em http://localhost:4000/login.html.<br>2. Informar usuário ou senha incorretos.<br>3. Clicar em "Entrar". |
| Resultado Esperado  | Mensagem de erro: 'Usuário ou senha inválidos' exibida e acesso negado                              |

### CT03 - Restrição de acesso sem login
| Id | 3 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 2                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Tentar acessar a tela de lançamentos diretamente em http://localhost:4000/lancamentos.html sem realizar login. |
| Resultado Esperado  | Usuário é redirecionado para a tela de login                          |

### CT04 - Cadastro de receita
| Id | 4 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 3, 7                                                                  |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login com usuário válido.<br>2. Verificar que o campo data está preenchido com a data atual.<br>3. Preencher o campo descrição (até 100 caracteres).<br>4. Preencher o campo valor usando a máscara 0,00 (até 12 dígitos, incluindo casas decimais).<br>5. Selecionar o tipo "Receita".<br>6. Clicar em "Adicionar". |
| Resultado Esperado  | Receita aparece na lista de lançamentos, campos respeitam limites e máscara |

### CT05 - Cadastro de despesa
| Id | 5 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 3, 7                                                                  |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login com usuário válido.<br>2. Verificar que o campo data está preenchido com a data atual.<br>3. Preencher o campo descrição (até 100 caracteres).<br>4. Preencher o campo valor usando a máscara 0,00 (até 12 dígitos, incluindo casas decimais).<br>5. Selecionar o tipo "Despesa".<br>6. Clicar em "Adicionar". |
| Resultado Esperado  | Despesa aparece na lista de lançamentos, campos respeitam limites e máscara |

### CT06 - Cadastro sem descrição
| Id | 6 |
|----|---|
| Prioridade          | Média                                                                 |
| Condição de Teste   | 7                                                                     |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login com usuário válido.<br>2. Preencher apenas data e valor, deixar descrição em branco.<br>3. Clicar em "Adicionar". |
| Resultado Esperado  | Emitir a mensagem de erro da web: Preencha todos os campos corretamente!  |

### CT07 - Edição de lançamento
| Id | 7 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 4                                                                     |
| Pré-condições       | Usuário autenticado, lançamento existente                             |
| Passos              | 1. Realizar login com usuário válido.<br>2. Selecionar um lançamento existente na lista.<br>3. Clicar em "Editar".<br>4. Alterar os dados desejados (tipo, descrição, data ou valor).<br>5. Clicar em "Adicionar" para salvar a edição. |
| Resultado Esperado  | Lançamento atualizado na lista                                        |

### CT08 - Exclusão de lançamento
| Id | 8 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 5                                                                     |
| Pré-condições       | Usuário autenticado, lançamento existente                             |
| Passos              | 1. Realizar login com usuário válido.<br>2. Selecionar um lançamento existente na lista.<br>3. Clicar em "Excluir".<br>4. Confirmar a exclusão se necessário. |
| Resultado Esperado  | Lançamento removido da lista                                          |

### CT09 - Visualização do totalizador com cores
| Id | 9 |
|----|---|
| Prioridade          | Média                                                                 |
| Condição de Teste   | 6                                                                     |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login.<br>2. Cadastrar uma receita e uma despesa.<br>3. Verificar o totalizador exibido abaixo da tabela. |
| Resultado Esperado  | Receitas em verde, despesas em vermelho, saldo em azul                |

### CT10 - Validação de campo valor
| Id | 10 |
|----|---|
| Prioridade          | Média                                                                 |
| Condição de Teste   | 7                                                                     |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login.<br>2. Tentar digitar letras ou símbolos no campo valor.<br>3. Tentar digitar mais de 12 dígitos.<br>4. Verificar se o campo aceita apenas números e formata como 0,00. |
| Resultado Esperado  | Campo valor aceita apenas números, respeita máscara e limite de 12 dígitos |

### CT11 - Validação de campo data padrão
| Id | 11 |
|----|---|
| Prioridade          | Média                                                                 |
| Condição de Teste   | 7                                                                     |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login.<br>2. Verificar se o campo data está preenchido automaticamente com a data atual. |
| Resultado Esperado  | Campo data preenchido corretamente ao abrir tela de lançamentos       |

### CT12 - Tabela Listagem
| Id | 12 |
|----|---|
| Prioridade          | Média                                                                 |
| Condição de Teste   | 9                                                                     |
| Pré-condições       | Usuário autenticado                                                   |
| Passos              | 1. Realizar login.<br>2. Cadastrar diferentes lançamentos (receita e despesa).<br>3. Verificar se a tabela exibe corretamente as colunas tipo, descrição, data e valor. |
| Resultado Esperado  | Deve exibir as colunas tipo, descrição, data e valor de todos os lançamentos |

### CT13 - Interface em tema escuro
| Id | 13 |
|----|---|
| Prioridade          | Média                                                                 |
| Condição de Teste   | 8                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Abrir a aplicação web em um navegador em http://localhost:4000/login.html.<br>2. Verificar se toda a interface está exibida em tema escuro. |
| Resultado Esperado  | Interface exibida em tom escuro, cor #181818                                       |
