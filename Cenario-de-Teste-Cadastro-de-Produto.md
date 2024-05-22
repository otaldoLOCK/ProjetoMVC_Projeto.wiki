# Cenários de Teste para Cadastro de Produto

## Cenário 1: Cadastro de Produto com Dados Válidos
**Pré-condições:** O operador está autenticado e tem permissão para cadastrar produtos.

**Passos:**
1. O operador acessa a funcionalidade de cadastro de produto.
2. O operador preenche todos os campos obrigatórios com dados válidos.
3. O operador clica no botão "Cadastrar".
4. O sistema valida os dados inseridos.
5. O sistema cadastra o produto e exibe uma mensagem de sucesso.

**Resultado Esperado:** O produto é cadastrado com sucesso e o sistema exibe uma mensagem de confirmação.

## Cenário 2: Cadastro de Produto com Campos Obrigatórios Vazios
**Pré-condições:** O operador está autenticado e tem permissão para cadastrar produtos.

**Passos:**
1. O operador acessa a funcionalidade de cadastro de produto.
2. O operador deixa um ou mais campos obrigatórios vazios.
3. O operador clica no botão "Cadastrar".
4. O sistema valida os dados inseridos.
5. O sistema exibe uma mensagem de erro indicando os campos que precisam ser preenchidos.

**Resultado Esperado:** O sistema exibe uma mensagem de erro solicitando o preenchimento dos campos obrigatórios.

## Cenário 3: Cadastro de Produto com Dados Inválidos
**Pré-condições:** O operador está autenticado e tem permissão para cadastrar produtos.

**Passos:**
1. O operador acessa a funcionalidade de cadastro de produto.
2. O operador preenche os campos com dados inválidos (por exemplo, um preço negativo ou um código de produto em formato incorreto).
3. O operador clica no botão "Cadastrar".
4. O sistema valida os dados inseridos.
5. O sistema exibe uma mensagem de erro indicando os campos com dados inválidos.

**Resultado Esperado:** O sistema exibe uma mensagem de erro solicitando a correção dos dados inválidos.

## Cenário 4: Cadastro de Produto com Dados Duplicados
**Pré-condições:** O operador está autenticado e tem permissão para cadastrar produtos. Um produto com os mesmos dados já está cadastrado no sistema.

**Passos:**
1. O operador acessa a funcionalidade de cadastro de produto.
2. O operador preenche os campos com dados de um produto já existente.
3. O operador clica no botão "Cadastrar".
4. O sistema valida os dados inseridos.
5. O sistema exibe uma mensagem de erro informando que os dados do produto já existem no sistema.

**Resultado Esperado:** O sistema exibe uma mensagem de erro indicando que o produto já está cadastrado.

## Cenário 5: Falha de Conexão ao Banco de Dados
**Pré-condições:** O operador está autenticado e tem permissão para cadastrar produtos. O sistema enfrenta problemas de conexão com o banco de dados.

**Passos:**
1. O operador acessa a funcionalidade de cadastro de produto.
2. O operador preenche os campos com dados válidos.
3. O operador clica no botão "Cadastrar".
4. O sistema tenta validar e salvar os dados, mas encontra um problema de conexão com o banco de dados.
5. O sistema exibe uma mensagem de erro informando sobre a falha de conexão.

**Resultado Esperado:** O sistema exibe uma mensagem de erro indicando problemas de conexão com o banco de dados.

## Cenário 6: Cadastro de Produto com Formato de Dados Incorreto
**Pré-condições:** O operador está autenticado e tem permissão para cadastrar produtos.

**Passos:**
1. O operador acessa a funcionalidade de cadastro de produto.
2. O operador preenche os campos com dados em um formato incorreto (por exemplo, texto em um campo numérico).
3. O operador clica no botão "Cadastrar".
4. O sistema valida os dados inseridos.
5. O sistema exibe uma mensagem de erro indicando o formato incorreto dos dados.

**Resultado Esperado:** O sistema exibe uma mensagem de erro solicitando a correção dos dados com formato incorreto.
