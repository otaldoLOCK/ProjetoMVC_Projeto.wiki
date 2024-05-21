## Cenários de Teste
### Cenário 1: Autenticação com Credenciais Válidas
**Pré-condições:** O operador possui credenciais válidas registradas no sistema.<br>
**Passos:**
1. O operador acessa a página de login.
2. O operador insere o nome de usuário "operador1" e a senha "senha123".
3. O operador clica no botão "Entrar".
4. O sistema valida as credenciais.
5. O sistema redireciona o operador para a página inicial.

**Resultado Esperado:** O operador é autenticado com sucesso e redirecionado para a página inicial do sistema.

### Cenário 2: Autenticação com Senha Inválida
**Pré-condições:** O operador possui um nome de usuário válido, mas insere uma senha incorreta.<br>
**Passos:**
1. O operador acessa a página de login.
2. O operador insere o nome de usuário "operador1" e a senha "senha456".
3. O operador clica no botão "Entrar".
4. O sistema valida as credenciais.
5. O sistema exibe uma mensagem de erro.

**Resultado Esperado:** O sistema exibe uma mensagem de erro indicando que a senha está incorreta.

### Cenário 3: Autenticação com Nome de Usuário Inválido
**Pré-condições:** O operador insere um nome de usuário que não existe no sistema.<br>
**Passos:**
1. O operador acessa a página de login.
2. O operador insere o nome de usuário "operador2" e a senha "senha123".
3. O operador clica no botão "Entrar".
4. O sistema valida as credenciais.
5. O sistema exibe uma mensagem de erro.

**Resultado Esperado:** O sistema exibe uma mensagem de erro indicando que o nome de usuário está incorreto.

### Cenário 4: Campos de Login Vazios
**Pré-condições:** O operador não insere nenhum dado nos campos de login.<br>
**Passos:**
1. O operador acessa a página de login.
2. O operador deixa os campos de nome de usuário e senha vazios.
3. O operador clica no botão "Entrar".
4. O sistema valida os campos.
5. O sistema exibe uma mensagem de erro solicitando o preenchimento dos campos.

**Resultado Esperado:** O sistema exibe uma mensagem de erro solicitando que os campos de nome de usuário e senha sejam preenchidos.

## Exceções
- Problemas de conexão com o servidor de autenticação.
- Tentativas de acesso não autorizado (ex.: ataque de força bruta).

## Frequência de Uso
Este caso de uso é executado sempre que um operador tenta acessar o sistema.

## Observações
- As mensagens de erro não devem fornecer detalhes específicos sobre qual parte da autenticação falhou para evitar a exposição de informações sensíveis.
