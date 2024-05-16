# Diagrama de Classes

## Descrição do Diagrama

Este diagrama de classes mostra a estrutura do sistema, incluindo as classes principais, seus atributos, métodos e os relacionamentos entre elas.

## Diagrama

![Diagrama de Classes](https://github.com/otaldoLOCK/ProjetoMVC_Projeto/blob/main/diagramas/DIAGRAMA_DE_CLASSES_PROJ.jpg)

## Classes e Atributos

### Venda
- **Atributos**:
  - idVenda: int
  - dataVenda: Date
  - cliente: Cliente
  - desconto: float
  - valorPago: float
- **Métodos**:
  - getValorTroco(): float
  - getTotalVenda(): float
  - getTotalVendaLiquida(): float
  - getNextItemCodigo(): int
  - toString(): String
- **Relacionamentos**:
  - Composição: 1 Venda tem 1..* VendaItem

### Cliente
- **Atributos**:
  - idCliente: int
  - data: Date
  - nome: String
- **Métodos**:
  - getIdade(): int
  - toString(): String
- **Relacionamentos**:
  - Associação: 1 Cliente faz 0..* Venda
  - Generalização: ClientePJ e ClientePF herdam de Cliente

### ClientePJ
- **Atributos**:
  - cnpj: String
  - inscricaoEstadual: int
- **Relacionamentos**:
  - Generalização: ClientePJ herda de Cliente

### ClientePF
- **Atributos**:
  - cpf: String
  - identidade: int
- **Relacionamentos**:
  - Generalização: ClientePF herda de Cliente

### Produto
- **Atributos**:
  - idProduto: int
  - descricao: String
  - valor: float
- **Métodos**:
  - toString(): String
- **Relacionamentos**:
  - Associação: 1 Produto é vendido em 0..* VendaItem

### VendaItem
- **Atributos**:
  - idVendaItem: int
  - quantidade: int
  - valorUnitario: float
  - produto: Produto
- **Métodos**:
  - toString(): String
- **Relacionamentos**:
  - Associação: 1 VendaItem pertence a 1..* Venda

### ClienteCompra
- **Atributos**:
  - cliente: Cliente
  - quantidade: int
- **Métodos**:
  - toString(): String
- **Relacionamentos**:
  - Associação: 1 ClienteCompra compra 1 Produto

### ItemVendido
- **Atributos**:
  - produto: Produto
  - quantidade: int
- **Métodos**:
  - toString(): String
- **Relacionamentos**:
  - Associação: 1 ItemVendido pertence a 1 Produto

### Login
- **Atributos**:
  - login: String
  - senha: String
  - nome: String
  - privilegio: String
- **Métodos**:
  - toString(): String

## Relacionamentos

- **Associação**: Indica um relacionamento entre classes.
- **Composição**: Indica que uma classe é composta de uma ou mais instâncias de outra classe.
- **Generalização**: Indica uma relação de herança entre classes.

### Notação

- **0..***: Zero ou mais instâncias.
- **1..***: Uma ou mais instâncias.
- **1**: Exatamente uma instância.

