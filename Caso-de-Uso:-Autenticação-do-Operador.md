---

# Caso de Uso: Autenticação do Operador

## Objetivo
Testar o processo de autenticação do operador no sistema.

## Pré-condições
1. O operador deve estar registrado no sistema.

## Passos do Teste

### Passos Detalhados

| Nº  | Passo                           | Descrição                                                                                                 | Dados de Teste                                 | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------|
| 1   | **Início do Processo**          | **Dado**: O sistema de login do operador está pronto para autenticar os usuários. <br> **Quando**: O operador acessa a página de login. <br> **Então**: O campo de login e senha devem estar visíveis. | -                                              | Página de login é exibida corretamente com campos de login e senha.                  |
| 2   | **Envio das Credenciais**      | **Dado**: O operador insere seu nome de usuário e senha nos campos correspondentes. <br> **Quando**: O operador clica no botão "Entrar". <br> **Então**: As credenciais são enviadas para autenticação. | Nome de Usuário: "operador1", Senha: "senha123" | As credenciais são enviadas corretamente para o sistema de autenticação.             |
| 3   | **Validação das Credenciais**  | **Dado**: O sistema recebe as credenciais do operador. <br> **Quando**: O sistema valida as credenciais. <br> **Então**: O acesso é permitido se as credenciais forem válidas. | Nome de Usuário: "operador1", Senha: "senha123" | O sistema valida as credenciais e permite o acesso se forem válidas.                 |
| 4   | **Autenticação Bem-sucedida**  | **Dado**: O sistema valida as credenciais do operador. <br> **Quando**: As credenciais são consideradas válidas. <br> **Então**: O operador é redirecionado para a página inicial do sistema. | -                                              | O operador é autenticado com sucesso e redirecionado para a página inicial.          |

### Fluxo Alternativo - Autenticação Mal-sucedida

| Nº  | Passo                           | Descrição                                                                                                 | Dados de Teste                                 | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------|
| 3a  | **Credenciais Inválidas**       | **Dado**: O sistema recebe as credenciais do operador. <br> **Quando**: O sistema verifica que as credenciais são inválidas. <br> **Então**: Uma mensagem de erro é exibida ao operador. | Nome de Usuário: "operador1", Senha: "senha456" | Uma mensagem de erro é exibida informando que as credenciais são inválidas.          |
| 3b  | **Tentar Novamente**            | **Dado**: O operador visualiza a mensagem de erro. <br> **Quando**: O operador decide tentar novamente. <br> **Então**: O operador retorna ao passo 2. | -                                              | O operador retorna à página de login para inserir suas credenciais novamente.         |
| 3c  | **Terceira Tentativa**         | **Dado**: O operador insere novamente credenciais inválidas. <br> **Quando**: O operador clica no botão "Entrar". <br> **Então**: O sistema conta a terceira tentativa de login inválida. | Nome de Usuário: "operador1", Senha: "senha789" | O sistema conta a terceira tentativa inválida de login.                              |

### Fluxo Alternativo - Bloqueio do Usuário

| Nº  | Passo                           | Descrição                                                                                                 | Dados de Teste                                 | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------|
| 3d  | **Terceira Tentativa Inválida** | **Dado**: O sistema conta a terceira tentativa de login inválida. <br> **Quando**: O operador insere novamente credenciais inválidas. <br> **Então**: O sistema bloqueia o usuário e exibe uma mensagem. | Nome de Usuário: "operador1", Senha: "senha789" | O sistema bloqueia o usuário e exibe uma mensagem informando sobre o bloqueio.       |
### Fluxo Alternativo - Cancelamento do Login

| Nº  | Passo                           | Descrição                                                                                                 | Dados de Teste                                 | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------|
| 2a  | **Cancelamento do Login**       | **Dado**: O operador está na página de login. <br> **Quando**: O operador decide cancelar o login. <br> **Então**: O operador é redirecionado para a tela inicial do sistema sem autenticação. | -                                              | O operador é redirecionado para a tela inicial do sistema sem autenticação.          |

---
![Diagrama de Fluxo Principal](https://github.com/otaldoLOCK/ProjetoMVC_Projeto/blob/main/diagramas/C%20ASO_DE_TESTE_AUTENTICA%C3%87%C3%83O.png)
