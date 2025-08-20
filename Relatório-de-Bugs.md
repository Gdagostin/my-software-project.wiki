# Relatório de Defeitos - Controle Financeiro

## Referência: ISO/IEC 29119-3

#


| ID                | 1                                           |
|----------------------|------------------------------------------------|
| Título               | Está permitindo acessar a tela de lançamentos acessando Url sem realizar login             |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 15/08/2025 – 22:29             |
| Resultado Esperado   | Não permitir acessar a página de lançamentos e redirecionar para a tela de login    |
| Resultado Atual      | Está permitindo acessar a tela de lançamentos diretamente em http://localhost:4000/lancamentos.html sem realizar login          |
| Evidências           | ![1.gif](1.gif)|
| Prioridade           | Alta                                            |
| Severidade           | Crítica                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - Web        |
| Rastreabilidade        | CT03 – Restrição de acesso sem login                    |
| Status               | Aberto                                          |

#

| ID                | 2                                           |
|----------------------|------------------------------------------------|
| Título               | Está gerando dois zeros no início do campo valor            |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 15/08/2025 – 22:41            |
| Resultado Esperado   | Permitir até 12 dígitos, e preencher primeiro os números inteiros e depois as casas decimais, sem gerar os zeros na frente     |
| Resultado Atual      | Ao digitar até o último número no campo valor é preenchido com dois zeros na frente indevidamente |
| Evidências           | C:\Projetos\projeto-portifolio\my-software-project\docs\manual-tests\bugs\1.gif![2.png](2.png) |
| Prioridade           | Média                                            |
| Severidade           | Normal                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - Web        |
| Rastreabilidade        | CT04 – Cadastro de receita                    |
| Status               | Aberto                                          |

#

| ID                |    3                                     |
|----------------------|------------------------------------------------|
| Título               | A cor do Totalizador ‘Despesas’ está com a cor incorreta            |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 15/08/2025 – 22:50            |
| Resultado Esperado   | A cor de ‘Despesas’ deve ser vermelha    |
| Resultado Atual      | A cor do Totalizador ‘Despesas’ está com a cor verde, idêntica a ‘Receitas’ |
| Evidências           | ![3.png](3.png) |
| Prioridade           | Média                                            |
| Severidade           | Normal                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - Web        |
| Rastreabilidade        | CT04 – Cadastro de receita                    |
| Status               | Aberto                                          |

#

| ID                |    4                                    |
|----------------------|------------------------------------------------|
| Título               | Está permitindo gravar lançamento sem descrição            |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 15/08/2025 – 22:50            |
| Resultado Esperado   | Não permitir gravar lançamento sem descrição e emitir a mensagem "Preencha todos os campos corretamente!"    |
| Resultado Atual      | Está permitindo gravar lançamento sem descrição sem emitir mensagem |
| Evidências           | ![3.png](3.png) |
| Prioridade           | Média                                            |
| Severidade           | Normal                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - Web        |
| Rastreabilidade        | CT06 - Cadastro sem descrição                    |
| Status               | Aberto                                          |

#

| ID                |    5                                    |
|----------------------|------------------------------------------------|
| Título               | Está permitindo informar apenas 10 dígitos no campo valor            |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 15/08/2025 – 22:53            |
| Resultado Esperado   | Permitir até 12 dígitos     |
| Resultado Atual      | Está permitindo informar apenas 10 dígitos no campo Valor |
| Evidências           | ![4](4.png) |
| Prioridade           | Média                                            |
| Severidade           | Normal                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - Web        |
| Rastreabilidade        | CT10 - Validação de campo valor                    |
| Status               | Aberto                                          |

#

| ID                |    6                              |
|----------------------|------------------------------------------------|
| Título               | Está permitindo criar lançamento pela API com mais de 100 caracteres no campo descrição         |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 16/08/2025 – 09:25            |
| Resultado Esperado   | Permitir até 100 caracteres ou emitir um response code 400      |
| Resultado Atual      | Está permitindo criar lançamento pela API com mais de 100 caracteres no campo descrição |
| Evidências           | ![5](5.png) |
| Prioridade           | Média                                            |
| Severidade           | Normal                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - API        |
| Rastreabilidade        | CT05 - Criar lançamento                    |
| Status               | Aberto                                          |

#

| ID                |    7                              |
|----------------------|------------------------------------------------|
| Título               | Está permitindo criar lançamento pela API com mais de 12 dígitos no campo valor         |
| Testador             | Gustavo Dagostin                                  |
| Data e Hora          | 16/08/2025 – 09:27            |
| Resultado Esperado   | Permitir até 12 dígitos ou emitir um response code 400    |
| Resultado Atual      | Está permitindo criar lançamento pela API com mais de 12 dígitos no campo valor |
| Evidências           | ![5](5.png) |
| Prioridade           | Média                                            |
| Severidade           | Normal                                            |
| Informações Software | Versão 1.0.0, ambiente DEV, Node.js 18 - API        |
| Rastreabilidade        | CT05 - Criar lançamento                    |
| Status               | Aberto                                          |
