# Condições de Teste e Casos de Teste da API - Controle Financeiro

## Condições de Teste

1. Autenticação: A API deve permitir login apenas com usuário e senha válidos.
2. Controle de acesso: A API deve bloquear operações para usuários não autenticados.
3. Cadastro de lançamentos: A API deve permitir cadastrar receitas e despesas.
4. Edição e exclusão: A API deve permitir editar e excluir lançamentos existentes.
5. Totalizador: A API deve retornar corretamente os totais de receitas, despesas e saldo.
6. Validação de campos: Os campos descrição, data e valor do lançamento devem ser obrigatórios.
7. Listagem: A API deve retornar uma lista de lançamentos com tipo, descrição, data e valor.



## Casos de Teste

### CT01 - Login com credenciais válidas
| Id                  | 1                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Alta                                                              |
| Condição de Teste   | 1                                                                 |
| Pré-condições       | Nenhuma                                                           |
| Passos              | 1. Enviar POST para /login com usuário "Tester" e senha "12345".<br>2. Verificar resposta da API. |
| Resultado Esperado  | 200 OK, mensagem de sucesso                                       |

### CT02 - Login com credenciais inválidas
| Id                  | 2                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Alta                                                              |
| Condição de Teste   | 1                                                                 |
| Pré-condições       | Nenhuma                                                           |
| Passos              | 1. Enviar POST para /login com usuário "Tester" e senha incorreta.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 401 Unauthorized, mensagem de erro                                |

### CT03 - Listar lançamentos sem autenticação
| Id                  | 3                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Média                                                             |
| Condição de Teste   | 2                                                                 |
| Pré-condições       | Nenhuma                                                           |
| Passos              | 1. Enviar GET para /lancamentos sem autenticação.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 401 Unauthorized                                                  |

### CT04 - Listar lançamentos autenticado
| Id                  | 4                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Alta                                                              |
| Condição de Teste   | 7                                                                 |
| Pré-condições       | Usuário autenticado                                               |
| Passos              | 1. Enviar GET para /lancamentos com autenticação Basic (Tester/12345).<br>2. Verificar resposta e formato da lista. |
| Resultado Esperado  | 200 OK, lista de lançamentos                                      |

### CT05 - Criar lançamento
| Id                  | 5                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Alta                                                              |
| Condição de Teste   | 3, 6                                                              |
| Pré-condições       | Usuário autenticado                                               |
| Passos              | 1. Enviar POST para /lancamentos com autenticação Basic.<br>2. Preencher tipo, descrição (até 100), data (YYYY-MM-DD), valor (float, 12 dígitos).<br>3. Verificar resposta. |
| Resultado Esperado  | 201 Created, lançamento criado                                    |

### CT06 - Criar lançamento sem descrição
| Id                  | 6                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Média                                                             |
| Condição de Teste   | 6                                                                 |
| Pré-condições       | Usuário autenticado                                               |
| Passos              | 1. Enviar POST para /lancamentos sem o campo descrição.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 401 Unauthorized                                                  |

### CT07 - Editar lançamento
| Id                  | 7                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Alta                                                              |
| Condição de Teste   | 4, 6                                                              |
| Pré-condições       | Usuário autenticado, lançamento existente                         |
| Passos              | 1. Enviar PUT para /lancamentos/{id} com autenticação Basic.<br>2. Preencher corpo com dados editados.<br>3. Verificar resposta. |
| Resultado Esperado  | 200 OK, lançamento editado                                         |

### CT08 - Excluir lançamento
| Id                  | 8                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Alta                                                              |
| Condição de Teste   | 4                                                                 |
| Pré-condições       | Usuário autenticado, lançamento existente                         |
| Passos              | 1. Enviar DELETE para /lancamentos/{id} com autenticação Basic.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 200 OK, lançamento excluído                               |

### CT09 - Totalizador de saldos
| Id                  | 9                                                                 |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Média                                                             |
| Condição de Teste   | 5                                                                 |
| Pré-condições       | Usuário autenticado                                               |
| Passos              | 1. Enviar GET para /totalizador com autenticação Basic.<br>2. Verificar resposta e formato dos totais. |
| Resultado Esperado  | 200 OK, objeto com total_receitas, total_despesas e saldo         |

### CT10 - Criar lançamento sem autenticação
| Id                  | 10                                                                |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Média                                                             |
| Condição de Teste   | 2                                                                 |
| Pré-condições       | Nenhuma                                                           |
| Passos              | 1. Enviar POST para /lancamentos sem autenticação.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 401 Unauthorized                                                  |

### CT11 - Editar lançamento inexistente
| Id                  | 11                                                                |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Baixa                                                             |
| Condição de Teste   | 4                                                                 |
| Pré-condições       | Usuário autenticado                                               |
| Passos              | 1. Enviar PUT para /lancamentos/9999 com autenticação Basic.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 404 Not Found                                                     |

### CT12 - Excluir lançamento inexistente
| Id                  | 12                                                                |
|---------------------|-------------------------------------------------------------------|
| Prioridade          | Baixa                                                             |
| Condição de Teste   | 4                                                                 |
| Pré-condições       | Usuário autenticado                                               |
| Passos              | 1. Enviar DELETE para /lancamentos/9999 com autenticação Basic.<br>2. Verificar resposta da API. |
| Resultado Esperado  | 404 Not Found                                                     |
