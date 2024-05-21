# Caso de Uso: Autenticação do Operador

## Objetivo
Verificar se o processo de autenticação do operador funciona corretamente, permitindo acesso com credenciais válidas e negando acesso com credenciais inválidas.

## Pré-condições
1. O operador deve estar registrado no sistema com um nome de usuário e senha válidos.

## Passos do Teste

### Passos Detalhados

| Nº  | Passo                         | Descrição                                                                                                                                                       | Dados de Teste                                 | Resultado Esperado                                                                   |
|-----|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------|
| 1   | **Acessar Página de Login**   | **Dado**: O sistema de login do operador está pronto para autenticar os usuários.<br> **Quando**: O operador acessa a página de login.<br> **Então**: O campo de login e senha devem estar visíveis. | -                                              | Página de login é exibida corretamente com campos de login e senha.                  |
| 2   | **Inserir Credenciais Válidas** | **Dado**: O operador insere seu nome de usuário e senha nos campos correspondentes.<br> **Quando**: O operador clica no botão "Entrar".<br> **Então**: As credenciais são enviadas para autenticação. | Nome de Usuário: "operador1", Senha: "senha123" | As credenciais são enviadas corretamente para o sistema de autenticação.             |
| 3   | **Validar Credenciais Válidas** | **Dado**: O sistema recebe as credenciais do operador.<br> **Quando**: O sistema valida as credenciais.<br> **Então**: O acesso é permitido se as credenciais forem válidas. | Nome de Usuário: "operador1", Senha: "senha123" | O sistema valida as credenciais e permite o acesso se forem válidas.                 |
| 4   | **Redirecionamento Após Sucesso** | **Dado**: O sistema valida as credenciais do operador.<br> **Quando**: As credenciais são consideradas válidas.<br> **Então**: O operador é redirecionado para a página inicial do sistema. | -                                              | O operador é autenticado com sucesso e redirecionado para a página inicial.          |
| 5   | **Inserir Credenciais Inválidas** | **Dado**: O operador insere um nome de usuário ou senha incorretos.<br> **Quando**: O operador clica no botão "Entrar".<br> **Então**: As credenciais são enviadas para autenticação. | Nome de Usuário: "operador1", Senha: "senha456" | As credenciais são enviadas corretamente para o sistema de autenticação.             |
| 6   | **Validar Credenciais Inválidas** | **Dado**: O sistema recebe as credenciais do operador.<br> **Quando**: O sistema valida as credenciais.<br> **Então**: O acesso é negado se as credenciais forem inválidas. | Nome de Usuário: "operador1", Senha: "senha456" | O sistema valida as credenciais e nega o acesso se forem inválidas.                  |
| 7   | **Mostrar Mensagem de Erro**   | **Dado**: O sistema considera as credenciais inválidas.<br> **Quando**: A validação falha.<br> **Então**: Uma mensagem de erro é exibida ao operador.           | -                                              | Uma mensagem de erro é exibida informando que as credenciais são inválidas.          |

## Resultados Esperados
- **Sucesso**: Quando o operador insere credenciais válidas, ele deve ser autenticado e redirecionado para a página inicial do sistema.
- **Falha**: Quando o operador insere credenciais inválidas, o sistema deve exibir uma mensagem de erro indicando que as credenciais são inválidas.

## Pós-condições
1. O operador autenticado deve ter acesso às funcionalidades do sistema conforme seu nível de privilégio.
2. O operador não autenticado deve permanecer na página de login até que insira credenciais válidas.

## Cenários de Teste

| Cenário                          | Nome de Usuário   | Senha       | Resultado Esperado                               |
|----------------------------------|-------------------|-------------|--------------------------------------------------|
| Credenciais Válidas              | operador1         | senha123    | Acesso permitido e redirecionamento              |
| Senha Inválida                   | operador1         | senha456    | Mensagem de erro informando credenciais inválidas|
| Nome de Usuário Inválido         | operador2         | senha123    | Mensagem de erro informando credenciais inválidas|
| Campos de Login Vazios           | -                 | -           | Mensagem de erro solicitando preenchimento       |

