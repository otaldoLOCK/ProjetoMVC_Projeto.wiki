# Diagrama Entidade-Relacionamento (ER)

![Diagrama ER](https://github.com/otaldoLOCK/ProjetoMVC_Projeto/blob/main/diagramas/DIAGRAMA_DER_PROJ.jpg)

## Entidades e Relacionamentos

### Operador
- **Atributos:**
  - ID_Operador (PK)
  - Status
- **Relacionamentos:**
  - Cada operador realiza um login (1,1)
  - Cada operador possui um privilégio (1,1)
  - Cada operador cadastra muitos clientes (1,N)
  - Cada operador cadastra muitos produtos (1,N)

### Login
- **Atributos:**
  - ID_Login (PK)
  - Nome
  - Senha
- **Relacionamentos:**
  - Cada login é realizado por um operador (1,1)

### Privilégio
- **Atributos:**
  - ID_Privilegio (PK)
  - Nome_Privilegio
- **Relacionamentos:**
  - Cada privilégio é possuído por um operador (1,1)

### Cliente
- **Atributos:**
  - ID_Cliente (PK)
  - Nome
  - CPF/CNPJ
  - Data
  - Idade
  - Identidade/Inscrição Estadual
- **Relacionamentos:**
  - Cada cliente efetua muitas vendas (1,N)
  - Cada cliente é cadastrado por um operador (N,1)

### Produto
- **Atributos:**
  - ID_Produto (PK)
  - Descrição
  - Valor
- **Relacionamentos:**
  - Cada produto compõe muitos produtos/venda (1,N)
  - Cada produto é cadastrado por um operador (N,1)

### Produto/Venda
- **Atributos:**
  - ID_Produto/Venda (PK)
  - Quantidade
  - Valor_Unitario
- **Relacionamentos:**
  - Cada produto/venda é composto por muitos produtos (1,N)
  - Cada produto/venda é parte de uma venda (N,1)

### Venda
- **Atributos:**
  - ID_Venda (PK)
  - Desconto
  - Valor_Pago
  - Total_Venda
  - Data_Venda
- **Relacionamentos:**
  - Cada venda é composta por muitos produtos/venda (1,N)
  - Cada venda é efetuada por um cliente (N,1)

## Notação

- **PK**: Chave Primária (Primary Key)
- **(1,1)**: Relacionamento de um para um obrigatório
- **(1,N)**: Relacionamento de um para muitos
- **(0,N)**: Relacionamento de zero para muitos

## Diagrama ER Simplificado

