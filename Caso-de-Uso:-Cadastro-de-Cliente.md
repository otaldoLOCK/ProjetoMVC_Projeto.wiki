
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
