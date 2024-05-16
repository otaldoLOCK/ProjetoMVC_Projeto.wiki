# Diagrama de Classes

## Descrição do Diagrama

Este diagrama de classes mostra a estrutura do sistema, incluindo as classes principais, seus atributos, métodos e os relacionamentos entre elas.

## Diagrama

![Diagrama de Classes](https://github.com/usuario/repositorio/path/to/diagrama_classes.png)

## Classes e Atributos

### Tabela de Classes

| Classe       | Atributos                                                                                 | Métodos                                                                                       | Relacionamentos                                       |
|--------------|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|------------------------------------------------------|
| **Venda**    | idVenda: int, dataVenda: Date, cliente: Cliente, desconto: float, valorPago: float         | getValorTroco(): float, getTotalVenda(): float, getTotalVendaLiquida(): float, toString(): String | Composição: 1 Venda tem 1..* VendaItem               |
| **Cliente**  | idCliente: int, data: Date, nome: String                                                  | getIdade(): int, toString(): String                                                          | Associação: 1 Cliente faz 0..* Venda <br> Generalização: ClientePJ e ClientePF herdam de Cliente |
| **ClientePJ**| cnpj: String, inscricaoEstadual: int                                                      | -                                                                                            | Generalização: ClientePJ herda de Cliente            |
| **ClientePF**| cpf: String, identidade: int                                                              | -                                                                                            | Generalização: ClientePF herda de Cliente            |
| **Produto**  | idProduto: int, descricao: String, valor: float                                           | toString(): String                                                                           | Associação: 1 Produto é vendido em 0..* VendaItem    |
| **VendaItem**| idVendaItem: int, quantidade: int, valorUnitario: float, produto: Produto                 | toString(): String                                                                           | Associação: 1 VendaItem pertence a 1..* Venda        |
| **ClienteCompra**| cliente: Cliente, quantidade: int                                                     | toString(): String                                                                           | Associação: 1 ClienteCompra compra 1 Produto         |
| **ItemVendido**| produto: Produto, quantidade: int                                                       | toString(): String                                                                           | Associação: 1 ItemVendido pertence a 1 Produto       |
| **Login**    | login: String, senha: String, nome: String, privilegio: String                            | toString(): String                                                                           | -                                                    |

## Relacionamentos

- **Associação**: Indica um relacionamento entre classes.
- **Composição**: Indica que uma classe é composta de uma ou mais instâncias de outra classe.
- **Generalização**: Indica uma relação de herança entre classes.

### Notação

- **0..***: Zero ou mais instâncias.
- **1..***: Uma ou mais instâncias.
- **1**: Exatamente uma instância.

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
| **6. Finalização da Venda** | **Dado**: O total da venda após o desconto aplicado. <br> **Quando**: O cliente paga a venda com uma nota de 50. <br> **Então**: O sistema deve calcular o troco e registrar a venda como finalizada. | Venda finalizada com valor pago e troco calculado corretamente.                      |
| **7. Verificação do Troco** | **Dado**: O valor pago pelo cliente e o total da venda. <br> **Quando**: A venda é finalizada. <br> **Então**: O sistema deve calcular e retornar o troco corretamente. | Troco calculado e retornado corretamente.                                            |

