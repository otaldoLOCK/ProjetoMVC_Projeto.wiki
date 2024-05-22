### Caso de Uso: Cadastrar Produto

- **Identificador:** UC003
- **Atores:** Operador
- **Sumário:** Este caso de uso descreve o processo de cadastro de um novo produto pelo operador.
- **Complexidade:** Baixa
- **Pré-Condições:** 
  1. O operador deve estar autenticado no sistema.
- **Pós-Condições:** 
  - O novo produto é cadastrado no sistema.
- **Ponto de Inclusão:** UC004 - Efetuar Autenticação
- **Ponto de Extensão:** UC001 - Efetuar Venda

#### Fluxo Principal

| Passo | Descrição |
|-------|-----------|
| 1 | O operador seleciona a opção de cadastrar produto. |
| 2 | O sistema solicita ao operador que insira os dados do novo produto (descrição, valor). |
| 3 | O operador insere os dados do produto. |
| 4 | O sistema valida os dados do produto. |
| 5 | O sistema confirma o cadastro e exibe uma mensagem de sucesso. |

#### Fluxo Alternativo

| Passo | Descrição |
|-------|-----------|
| 4a | Dados do produto forem inválidos ou faltantes
| 4a2 | O sistema exibe uma mensagem |
| 4a3 | Retorna ao passo 2 do Fluxo Principal. |

#### Fluxo de Exceção

