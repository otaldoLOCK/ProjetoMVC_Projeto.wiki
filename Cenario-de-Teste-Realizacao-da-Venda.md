### Caso de Teste: Realização da Venda

---

## Objetivo

Testar o processo de realização de venda no sistema para garantir que todos os passos, desde a adição de produtos ao carrinho até a finalização da venda, funcionem corretamente.

## Pré-condições

1. O sistema deve estar funcionando e acessível.
2. O operador deve estar autenticado no sistema.
3. Os produtos devem estar cadastrados no sistema.

## Passos do Teste

### Cenário 1: Venda bem-sucedida

| Nº  | Passo                                      | Descrição                                                                                      | Dados de Teste                                      | Resultado Esperado                                                   |
|-----|--------------------------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------|---------------------------------------------------------------------|
| 1   | **Início da Venda**                        | **Dado**: O operador está na página inicial. <br> **Quando**: O operador seleciona a opção de iniciar uma venda. <br> **Então**: O sistema deve mostrar a interface de venda. | -                                                   | A interface de venda é exibida corretamente.                         |
| 2   | **Adição de Produtos ao Carrinho**         | **Dado**: A interface de venda está aberta. <br> **Quando**: O operador escaneia ou digita o código do produto. <br> **Então**: O produto deve ser adicionado ao carrinho com sua quantidade e preço. | Código do Produto: "12345"                          | O produto "12345" é adicionado ao carrinho com a quantidade e preço corretos. |
| 3   | **Confirmação da Venda**                   | **Dado**: Todos os produtos foram adicionados ao carrinho. <br> **Quando**: O operador confirma a venda. <br> **Então**: O sistema deve calcular o total e solicitar a forma de pagamento. | -                                                   | O total da venda é calculado corretamente e a forma de pagamento é solicitada. |
| 4   | **Escolha da Forma de Pagamento**          | **Dado**: O sistema solicita a forma de pagamento. <br> **Quando**: O operador escolhe a forma de pagamento (ex: cartão de crédito). <br> **Então**: O sistema deve processar o pagamento e finalizar a venda. | Forma de Pagamento: "Cartão de Crédito"             | O pagamento é processado corretamente e a venda é finalizada.        |
| 5   | **Emissão do Comprovante de Venda**        | **Dado**: A venda foi finalizada. <br> **Quando**: O sistema emite o comprovante de venda. <br> **Então**: O comprovante deve ser gerado e exibido ao operador. | -                                                   | O comprovante de venda é gerado e exibido corretamente.              |

### Cenário 2: Falha na Venda por Produto Indisponível

| Nº  | Passo                                      | Descrição                                                                                      | Dados de Teste                                      | Resultado Esperado                                                   |
|-----|--------------------------------------------|------------------------------------------------------------------------------------------------|-----------------------------------------------------|---------------------------------------------------------------------|
| 1   | **Início da Venda**                        | **Dado**: O operador está na página inicial. <br> **Quando**: O operador seleciona a opção de iniciar uma venda. <br> **Então**: O sistema deve mostrar a interface de venda. | -                                                   | A interface de venda é exibida corretamente.                         |
| 2   | **Adição de Produtos ao Carrinho**         | **Dado**: A interface de venda está aberta. <br> **Quando**: O operador escaneia ou digita o código do produto. <br> **Então**: O sistema deve verificar a disponibilidade do produto e alertar sobre a indisponibilidade. | Código do Produto: "99999"                          | O sistema alerta que o produto "99999" está indisponível.            |
| 3   | **Finalização da Venda**                   | **Dado**: Um produto está indisponível. <br> **Quando**: O operador tenta finalizar a venda. <br> **Então**: O sistema deve impedir a finalização e solicitar a remoção do produto indisponível. | -                                                   | A venda não é finalizada e o operador é solicitado a remover o produto indisponível. |

