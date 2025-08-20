# Condições de Teste e Casos de Teste de Performance (K6) - API Controle Financeiro

## Condições de Teste

1. A API deve suportar múltiplos usuários realizando login simultaneamente.
2. A API deve suportar múltiplos lançamentos sendo cadastrados em paralelo.
3. A API deve responder rapidamente à consulta de listagem de lançamentos sob carga.
4. A API deve manter o tempo de resposta do totalizador abaixo de 500ms sob carga.
5. A API não deve retornar erros HTTP 5xx durante o teste de carga.

## Casos de Teste

### CT01 - Login em massa
| Id | 1 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 1                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Simular 100 usuários realizando login simultaneamente via POST /login.<br>2. Medir tempo de resposta de cada requisição. |
| Resultado Esperado  | 100% dos logins respondem com sucesso (200 OK) e tempo médio de resposta < 1s |

### CT02 - Cadastro em massa de lançamentos
| Id | 2 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 2                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Simular 100 usuários cadastrando lançamentos simultaneamente via POST /lancamentos.<br>2. Medir tempo de resposta de cada requisição. |
| Resultado Esperado  | 100% dos cadastros respondem com sucesso (200 OK) e tempo médio de resposta < 1s |

### CT03 - Listagem sob carga
| Id | 3 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 3                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Simular 100 usuários consultando lançamentos simultaneamente via GET /lancamentos.<br>2. Medir tempo de resposta de cada requisição. |
| Resultado Esperado  | 100% das consultas respondem com sucesso (200 OK) e tempo médio de resposta < 1s |

### CT04 - Totalizador sob carga
| Id | 4 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 4                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Simular 100 usuários consultando o totalizador simultaneamente via GET /totalizador.<br>2. Medir tempo de resposta de cada requisição. |
| Resultado Esperado  | 100% das consultas respondem com sucesso (200 OK) e tempo médio de resposta < 500ms |

### CT05 - Estabilidade sob carga
| Id | 5 |
|----|---|
| Prioridade          | Alta                                                                  |
| Condição de Teste   | 5                                                                     |
| Pré-condições       | Nenhuma                                                               |
| Passos              | 1. Executar todos os cenários acima por 5 minutos.<br>2. Monitorar respostas da API para erros HTTP 5xx. |
| Resultado Esperado  | Nenhum erro HTTP 5xx retornado durante o teste                        |
