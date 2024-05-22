# Caso de Teste: Cadastro de Cliente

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

### Fluxos Alternativos

#### Cliente já Cadastrado

| Nº  | Passo                          | Descrição                                                                                       | Dados de Teste                                             | Resultado Esperado                                                                   |
|-----|--------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 2a  | **Cliente Já Cadastrado**      | **Dado**: Um cliente com CPF "987.654.321-00" já está cadastrado no sistema. <br> **Quando**: O operador tenta cadastrar o cliente novamente. <br> **Então**: O sistema deve mostrar uma mensagem de erro. | Nome: "Maria Silva", CPF: "987.654.321-00"               | O sistema impede o cadastro e exibe uma mensagem de erro indicando que o cliente já está cadastrado. |

#### Cancelamento do Cadastro

| Nº  | Passo                          | Descrição                                                                                       | Dados de Teste                                             | Resultado Esperado                                                                   |
|-----|--------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 2b  | **Cancelamento do Cadastro**   | **Dado**: O operador está na tela de cadastro de cliente. <br> **Quando**: O operador decide cancelar o cadastro. <br> **Então**: O sistema deve retornar à tela anterior sem cadastrar o cliente. | Nome: "Maria Silva", CPF: "987.654.321-00"               | O cadastro de cliente é cancelado sem que o cliente seja cadastrado.                    |

#### Falha no Cadastro

| Nº  | Passo                          | Descrição                                                                                       | Dados de Teste                                             | Resultado Esperado                                                                   |
|-----|--------------------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------|--------------------------------------------------------------------------------------|
| 2c  | **Falha no Cadastro**          | **Dado**: Um novo cliente com nome "João Silva" e CPF inválido "123.456.789-00". <br> **Quando**: O operador tenta cadastrar o cliente com CPF inválido. <br> **Então**: O sistema deve mostrar uma mensagem de erro indicando o CPF inválido. | Nome: "João Silva", CPF: "123.456.789-00"                | O sistema impede o cadastro e exibe uma mensagem de erro indicando CPF inválido.      |
