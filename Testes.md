---

# Caso de Uso: Realização de Venda

## Objetivo
Testar o fluxo completo de uma venda, desde a autenticação do operador até a finalização da venda e geração do troco.

## Pré-condições
1. O operador deve estar registrado no sistema com credenciais válidas.
2. Devem existir produtos cadastrados no sistema.
3. O cliente deve estar cadastrado no sistema.

## Passos do Teste

### Passos Detalhados

| Passo                      | Descrição                                                                                           | Resultado Esperado                                                                   |
|----------------------------|-----------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| **1. Autenticação do Operador** | **Dado**: Um operador com login "operador1" e senha "senha123". <br> **Quando**: O operador tenta se autenticar. <br> **Então**: A autenticação deve ser bem-sucedida. | O operador é autenticado com sucesso.                                                |
| **2. Cadastro de Cliente** | **Dado**: Um cliente com nome "João Silva" e CPF "123.456.789-00". <br> **Quando**: O operador cadastra o cliente no sistema. <br> **Então**: O cliente deve ser cadastrado com sucesso e estar disponível para futuras vendas. | Cliente "João Silva" cadastrado com sucesso.                                         |
| **3. Cadastro de Produto** | **Dado**: Um produto com descrição "Caderno" e valor "10.00". <br> **Quando**: O operador cadastra o produto no sistema. <br> **Então**: O produto deve ser cadastrado com sucesso e estar disponível para futuras vendas. | Produto "Caderno" cadastrado com sucesso.                                            |
| **4. Realização da Venda** | **Dado**: O operador autenticado e o cliente "João Silva". <br> **Quando**: O operador inicia uma venda, adiciona o produto "Caderno" com quantidade 2. <br> **Então**: A venda deve ser registrada corretamente no sistema. | Venda registrada corretamente com o produto e quantidade especificados.              |
| **5. Aplicação de Desconto** | **Dado**: Uma venda em andamento. <br> **Quando**: O operador aplica um desconto de 5% na venda. <br> **Então**: O desconto deve ser aplicado e o total da venda atualizado corretamente. | Desconto de 5% aplicado corretamente.                                                |
| **6. Finalização da Venda** | **Dado**: O total da venda após o desconto aplicado. <br> **Quando**: O cliente paga a venda com uma nota de 50. <br> **Então**: O sistema deve calcular o troco e registrar a venda como finalizada. | Venda finalizada com valor pago e troco calculado corretamente. "Caderno" sai do sistema                      |
| **7. Verificação do Troco** | **Dado**: O valor pago pelo cliente e o total da venda. <br> **Quando**: A venda é finalizada. <br> **Então**: O sistema deve calcular e retornar o troco corretamente. | Troco calculado e retornado corretamente.   

---

# Caso de Uso: Cadastro de Cliente

## Objetivo
Testar o cadastro de um novo cliente no sistema.

## Pré-condições
1. O operador deve estar autenticado no sistema com permissões para cadastrar clientes.

## Passos do Teste

### Passos Detalhados

| Nº  | Passo                      | Descrição                                                                                           | Dados de Teste                                             | Resultado Esperado                                                                   |
|-----|----------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 1   | **Autenticação do Operador** | **Dado**: Um operador autenticado no sistema. <br> **Quando**: O operador tenta cadastrar um novo cliente. <br> **Então**: O sistema permite o cadastro. | Operador: "operador1", Senha: "senha123"                | O operador é autorizado a realizar o cadastro.                                      |
| 2   | **Cadastro de Cliente**    | **Dado**: Um novo cliente com nome "Maria Silva" e CPF "987.654.321-00". <br> **Quando**: O operador cadastra o cliente no sistema. <br> **Então**: O cliente é adicionado com sucesso. | Nome: "Maria Silva", CPF: "987.654.321-00"               | Cliente "Maria Silva" cadastrado com sucesso.                                       |
| 3   | **Verificação do Cadastro** | **Dado**: O cliente cadastrado no passo anterior. <br> **Quando**: O operador verifica a lista de clientes cadastrados. <br> **Então**: O cliente "Maria Silva" deve constar na lista. | Nome: "Maria Silva"                                      | Cliente "Maria Silva" está na lista de clientes cadastrados.                         |
