---

# Caso de Teste: Cadastro de Produto

## Objetivo
Testar o cadastro de um novo produto no sistema.

## Pré-condições
1. O operador deve estar autenticado no sistema com permissões para cadastrar produtos.

## Passos do Teste

### Passos Detalhados

| Nº  | Passo                      | Descrição                                                                                           | Dados de Teste                                             | Resultado Esperado                                                                   |
|-----|----------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 1   | **Autenticação do Operador** | **Dado**: Um operador autenticado no sistema. <br> **Quando**: O operador tenta cadastrar um novo produto. <br> **Então**: O sistema permite o cadastro. | Operador: "operador1", Senha: "senha123"                | O operador é autorizado a realizar o cadastro.                                      |
| 2   | **Cadastro de Produto**    | **Dado**: Um novo produto com descrição "Caneta" e valor "2.50". <br> **Quando**: O operador cadastra o produto no sistema. <br> **Então**: O produto é adicionado com sucesso. | Descrição: "Caneta", Valor: "2.50"                      | Produto "Caneta" cadastrado com sucesso.                                            |
| 3   | **Verificação do Cadastro** | **Dado**: O produto cadastrado no passo anterior. <br> **Quando**: O operador verifica a lista de produtos cadastrados. <br> **Então**: O produto "Caneta" deve constar na lista. | Descrição: "Caneta"                                      | Produto "Caneta" está na lista de produtos cadastrados.                              |
