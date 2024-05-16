### Caso de Uso: Validar Login

- **Identificador:** UC004
- **Atores:** Operador, Administrador
- **Sumário:** Este caso de uso descreve o processo de validação de login no sistema.
- **Complexidade:** Baixa
- **Pré-Condições:** 
  1. O sistema deve estar disponível.
- **Pós-Condições:** 
  - O usuário é autenticado no sistema e tem acesso às funcionalidades permitidas pelo seu perfil.
- **Ponto de Inclusão:** Não há
- **Ponto de Extensão:** Não há

#### Fluxo Principal

| Passo | Descrição |
|-------|-----------|
| 1 | O usuário insere o nome de usuário (login) e senha. |
| 2 | O sistema verifica as credenciais do usuário. |
| 3 | O sistema autentica o usuário e concede acesso às funcionalidades permitidas pelo perfil. |

#### Fluxo Alternativo

| Passo | Descrição |
| ------- | ------- |
| 2a |  credenciais inseridas são inválidas |
| 2a1 | Sistema informa as credenciais erradas |
| 2a2 | Retorna ao passo 1 do fluxo Principal |

#### Fluxo de Exceção

