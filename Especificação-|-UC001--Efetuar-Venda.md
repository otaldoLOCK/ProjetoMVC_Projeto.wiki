### Caso de Uso: Efetuar Venda
| | Caso de Uso |
|-------|-----------|
| Identificador | UC001 |
| Atores | Operador |
| Sumário | Este caso de uso descreve o processo de realização de uma venda pelo operador. |
| Complexidade | Média |
| Pré-Condições | O operador e clientes devem estar no sistema, o produto deve estar no sistema |
| Pós-Condições | O produto é removido do estoque e a venda é registrada no sistema | 
| Ponto de Inclusão | UC002 - Cadastrar Cliente e UC003 - Cadastrar Produto |
| Ponto de Extensão | Não há |

#### Fluxo Principal

| Passo | Descrição |
|-------|-----------|
| 1 | O operador seleciona a opção de efetuar venda. |
| 2 | O sistema solicita ao operador que selecione o cliente para a venda. |
| 3 | O operador adiciona produtos à venda, especificando a quantidade de cada item. |
| 4 | O sistema calcula o total da venda e aplica descontos, se aplicável. |
| 5 | O operador registra o pagamento e finaliza a venda. |

#### Fluxo Alternativo


| Passo | Descrição |
|---------|-----------|
| 2b | Cliente não existe no sistema. |
| 2b1 | O Sistema avisa que o cliente não foi encontrado |
| 2b2 | Retorna ao passo 1 do fluxo principal | 
| 3b | Produto indisponível. |
| 3b1 | O sistema avisa que o produto esta indisponível |
| 3b2 | Retorna ao passo 2 do fluxo principal |


#### Fluxo de Exceção

| Exceção | Descrição |
|-------|-----------|
| 5b | O operador cancela a venda antes de finalizá-la. |
| 5b.1 | Retorna ao passo 1 do fluxo principal |
