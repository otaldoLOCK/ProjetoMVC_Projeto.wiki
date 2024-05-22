# Caso de Uso: Autenticação do Operador

## Identificação
**ID:** UC004<br>
**Nome:** Autenticação do Operador

## Atores
- **Operador**: Usuário que tenta acessar o sistema.
- **Sistema de Autenticação**: Sistema que valida as credenciais do operador.

## Objetivo
Permitir que o operador acesse o sistema mediante a validação de suas credenciais de login (nome de usuário e senha).

## Pré-condições
- O operador deve ter um registro válido no sistema.
- O operador deve ter um nome de usuário e senha previamente cadastrados.

## Pós-condições
- O operador é autenticado e redirecionado para a página inicial do sistema.
- Se a autenticação falhar, o operador é informado e permanece na página de login.

## Fluxo Principal
1. **O operador acessa a página de login.**
   - O sistema exibe os campos de nome de usuário e senha.
2. **O operador insere suas credenciais de login.**
   - O operador fornece o nome de usuário e a senha.
3. **O operador envia as credenciais.**
   - O operador clica no botão "Entrar".
4. **O sistema valida as credenciais.**
   - O sistema verifica se o nome de usuário e a senha correspondem a um registro válido.
5. **Autenticação bem-sucedida.**
   - Se as credenciais são válidas, o operador é redirecionado para a página inicial do sistema.

## Fluxo Alternativo
### Fluxo Alternativo 1: Autenticação Mal-sucedida
A1. **As credenciais são inválidas.**
   - O sistema exibe uma mensagem de erro indicando que o nome de usuário ou a senha estão incorretos.
   - O operador permanece na página de login para tentar novamente.

## Requisitos Especiais
- A senha do operador deve ser armazenada de forma segura (por exemplo, usando hashing).
- O sistema deve fornecer feedback adequado sobre a razão da falha de autenticação (sem revelar informações sensíveis).

