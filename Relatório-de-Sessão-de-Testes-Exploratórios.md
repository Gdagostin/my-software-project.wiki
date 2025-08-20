# Relatório de Sessão de Testes Exploratórios

## Dados da Sessão
| Campo                  | Valor Exemplo                                                        |
|------------------------|---------------------------------------------------------------------|
| Data e horário de início | 16/08/2025 11:00                                                  |
| Nome do testador         | Gustavo Dagostin                                                    |
| Test Charter             | Sabedoria em Testes e Heurísticas gerais: Adotar a abordagem contrária à regra de negócios e explorar se o software corresponde aos detalhes do requisito |
| Tamanho da sessão        | 15 minutos                                                        |

## Notas
- Testes realizados tentando cadastrar lançamentos com valores negativos, datas inválidas, tipos inexistentes e campos obrigatórios em branco.
- Observado comportamento do sistema ao tentar editar/excluir lançamentos.
- Verificado se o sistema permite login com credenciais inválidas ou campos em branco.
- Avaliado como se comporta o sistema em experiência do usuário.

## Defeitos
1. O campo data permite informar ano com mais de 4 dígitos
2. Está permitindo gravar lançamento com valor 0,00
3. Ao adicionar um lançamento não está setando a data atual conforme requisito
4. O campo de registro de Lançamentos, deveria ter o nome 'Listagem' e não 'Lançamentos'

## Perguntas
- O sistema deveria permitir cadastrar lançamentos com data futura?
- Deve ser possível cadastrar com valor negativo?

## Melhorias
- Realizar somatório de saldo por período.
- Permitir realizar filtros para os lançamentos.
- Aumentar os campos de registros lançados para caber corretamente nos quadros sem quebrar linhas

---

Este relatório documenta uma sessão de testes exploratórios baseada em heurísticas, focando em ações contrárias às regras de negócio para identificar possíveis falhas e oportunidades de melhoria.
