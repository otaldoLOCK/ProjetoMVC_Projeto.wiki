# Diagrama de Classes

## Descrição do Diagrama

Este diagrama de classes detalha a estrutura do sistema, incluindo os controladores, classes de modelo, e os Data Access Objects (DAOs). Cada classe é descrita com seus atributos, métodos e relacionamentos.

## Diagrama

![Diagrama de Classes](https://github.com/otaldoLOCK/ProjetoMVC_Projeto/blob/main/diagramas/DIAGRAMA_DE_CLASSES_PROJ_02.jpg)

## Tabela de Classes

### Controladores

| Classe             | Métodos                                                                                                                                                 |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| **ControllerProduto** | - `getProdutos(): ArrayList<Produto>` <br> - `persistProduto(produto: Produto, insert: boolean, edit: boolean, delete: boolean): void` <br> - `getProduto(id: int): Produto` <br> - `toString(): string` |
| **ControllerVenda** | - `getVendas(): ArrayList<Venda>` <br> - `persistVenda(v: Venda): void` <br> - `getClientePFMaisComprou(): ArrayList<ClienteCompra>` <br> - `getClientePJMaisComprou(): ArrayList<ClienteCompra>` <br> - `getProdutosVendidos(): ArrayList<ItemVendido>` <br> - `toString(): string` |
| **ControllerCliente** | - `getClientes(): ArrayList<Cliente>` <br> - `getCliente(id: int): Cliente` <br> - `persist(pessoa: Cliente, insert: boolean, edit: boolean, delete: boolean): void` <br> - `toString(): string` |
| **ControllerLogin** | - `validaLogin(login: string, senha: string, priv: string): Login` <br> - `getPrivilegios(): ArrayList<String>` |

### DAOs

| Classe        | Métodos                                                                                                                                |
|---------------|----------------------------------------------------------------------------------------------------------------------------------------|
| **DAOProduto** | - `conexao: DAOConexaoDB` <br> - `insert(produto: Produto): void` <br> - `update(produto: Produto): void` <br> - `delete(produto: Produto): void` <br> - `getProdutos(): ArrayList<Produto>` <br> - `getProduto(id: int): Produto` |
| **DAOVenda** | - `conexao: DAOConexaoDB` <br> - `insert(v: Venda): void` <br> - `update(v: Venda): void` <br> - `delete(v: Venda): void` <br> - `getVendas(): ArrayList<Venda>` <br> - `getClientesPFMaisCompraram(): ArrayList<ClienteCompra>` <br> - `getClientesPJMaisCompraram(): ArrayList<ClienteCompra>` <br> - `getProdutosVendidos(): ArrayList<ItemVendido>` |
| **DAOCliente** | - `conexao: DAOConexaoDB` <br> - `insert(pessoa: Cliente): void` <br> - `update(pessoa: Cliente): void` <br> - `delete(pessoa: Cliente): void` <br> - `getClientes(): ArrayList<Cliente>` <br> - `getCliente(id: int): Cliente` |
| **DAOLogin** | - `conexao: DAOConexaoDB` <br> - `getAll(): ArrayList<Login>` <br> - `getPrivilegios(): ArrayList<String>` <br> - `validaLogin(login: string, senha: string, priv: string): Login` |
| **DAOVendaItem** | - `conexao: DAOConexaoDB` <br> - `insert(item: VendaItem, idVenda: int): void` <br> - `update(item: VendaItem): void` <br> - `delete(item: VendaItem): void` <br> - `getAll(): ArrayList<VendaItem>` <br> - `setCodigoBanco(vendaItem: VendaItem, idVenda: int): void` |

### Modelos

| Classe          | Atributos                                                                                            | Métodos                                                                                                                                                           |
|-----------------|------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Produto**     | - `idProduto: int` <br> - `descricao: String` <br> - `valor: float`                                  | - `toString(): String`                                                                                                                                           |
| **Venda**       | - `idVenda: int` <br> - `dataVenda: Date` <br> - `cliente: Cliente` <br> - `desconto: float` <br> - `valorPago: float` | - `getValorTroco(): float` <br> - `getTotalVenda(): float` <br> - `getTotalVendaLiquida(): float` <br> - `toString(): String`                                                                         |
| **VendaItem**   | - `idVendaItem: int` <br> - `quantidade: int` <br> - `valorUnitario: float` <br> - `produto: Produto` | - `toString(): String`                                                                                                                                           |
| **Cliente**     | - `idCliente: int` <br> - `data: Date` <br> - `nome: String`                                         | - `getIdade(): int` <br> - `toString(): String`                                                                                                                  |
| **ClientePF**   | - `cpf: String` <br> - `identidade: int`                                                             | - `toString(): String`                                                                                                                                           |
| **ClientePJ**   | - `cnpj: String` <br> - `inscricaoEstadual: int`                                                     | - `toString(): String`                                                                                                                                           |
| **ClienteCompra** | - `cliente: Cliente` <br> - `quantidade: int`                                                        | - `toString(): String`                                                                                                                                           |
| **ItemVendido** | - `produto: Produto` <br> - `quantidade: int`                                                        | - `toString(): String`                                                                                                                                           |
| **Login**       | - `login: String` <br> - `senha: String` <br> - `nome: String` <br> - `privilegio: String`           | - `toString(): String`                                                                                                                                           |

## Relacionamentos

### Notação

- **Associação**: Indica um relacionamento entre classes.
- **Composição**: Indica que uma classe é composta de uma ou mais instâncias de outra classe.
- **Generalização**: Indica uma relação de herança entre classes.

- **0..***: Zero ou mais instâncias.
- **1..***: Uma ou mais instâncias.
- **1**: Exatamente uma instância.

