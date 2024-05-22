### Caso de Uso: Cadastrar Cliente

- **Identificador:** UC002
- **Atores:** Operador
- **Sumário:** Este caso de uso descreve o processo de cadastro de um novo cliente pelo operador.
- **Complexidade:** Baixa
- **Pré-Condições:** 
  1. O operador deve estar autenticado no sistema.
- **Pós-Condições:** 
  - O novo cliente é cadastrado no sistema.
- **Ponto de Inclusão:** UC003 - Efetuar Login
- **Ponto de Extensão:** UC001 - Efetuar Venda 

#### Fluxo Principal

| Passo | Descrição |
|-------|-----------|
| 1 | O operador seleciona a opção de cadastrar cliente. |
| 2 | O sistema solicita ao operador que insira os dados do novo cliente (nome, CPF/CNPJ, data de cadastro). |
| 3 | O operador insere os dados do cliente. |
| 4 | O sistema valida os dados do cliente. |
| 5 | O sistema confirma o cadastro e exibe uma mensagem de sucesso. |

#### Fluxo Alternativo

| Passo | Descrição |
|-------|-----------|
| 4a | dados do cliente forem inválidos ou faltantes|
| 4a1 | Sistema informa que os dados foram inválidos |
| 4a2 | Retorna ao passo 2 do fluxo principal|

#### Fluxo de Exceção

| Exceção | Descrição |
|---------|-----------|
| 4b1 | Cliente já cadastrado |
| 4b2 | O sistema informa cliente cadastrado |
| 4b3 | Retorna ao passo 1 do fluxo Principal |
