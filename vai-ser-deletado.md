## Efetuar Venda

### Objetivo
Este caso de uso descreve o processo de realização de uma venda pelo operador.

### Pré-condições
1. O operador deve estar autenticado no sistema.
2. Produtos devem estar disponíveis no estoque.
3. O cliente deve estar cadastrado no sistema.

### Fluxo Principal
| Passo | Descrição | 
|-------|-----------|
| 1 | O operador seleciona a opção de efetuar venda. |
| 2 | O sistema solicita ao operador que selecione o cliente para a venda. |
| 3 | O operador adiciona produtos à venda, especificando a quantidade de cada item. |
| 4 | O sistema calcula o total da venda e aplica descontos, se aplicável. | 
| 5 | O operador registra o pagamento e finaliza a venda. |

### Exceções
| Exceção | Descrição | Decisões |
|---------|-----------|----------|
| 3.1 | Se um produto selecionado estiver temporariamente indisponível no estoque. | O sistema informa que não tem o produto desejado, volta pro passo 3 |
| 2.1 | Se o cliente fornecido pelo operador não estiver cadastrado no sistema. | O sistema avisa que o cliente não esta cadastrado,  volta pro passo 2 |

## Cadastrar Cliente

### Objetivo
Este caso de uso descreve o processo de cadastramento de um novo cliente no sistema.

### Pré-condições
1. O operador deve estar autenticado no sistema.

### Fluxo Principal
| Passo | Descrição | 
|-------|-----------|
| 1 | O operador seleciona a opção de cadastrar cliente. |
| 2 | O sistema solicita ao operador que insira os dados do novo cliente. | 
| 3 | O operador insere os dados do cliente, incluindo nome, CPF/CNPJ e outras informações relevantes. |
| 4 | O sistema valida os dados e registra o novo cliente no sistema. |

### Exceções
| Exceção | Descrição | Decisões |
|---------|-----------|----------|
| 4.1 | dados fornecidos para o cadastro do cliente forem inválidos ou incompletos. | Sistema informa os dados inválidos, volta pro passo 2 |
| 3.1 | operador tentar cadastrar um cliente que já está cadastrado no sistema. | Informar ao operador que o cliente já está cadastrado. Volta pro passo 1 |

## Cadastrar Produto

### Objetivo
Este caso de uso descreve o processo de cadastramento de um novo produto no sistema.

### Pré-condições
1. O operador deve estar autenticado no sistema.

### Fluxo Principal
| Passo | Descrição | 
|-------|-----------|
| 1 | O operador seleciona a opção de cadastrar produto. | 
| 2 | O sistema solicita ao operador que insira os dados do novo produto. |
| 3 | O operador insere os dados do produto, incluindo descrição e valor. | 
| 4 | O sistema valida os dados e registra o novo produto no sistema. |

### Exceções
| Exceção | Descrição | Decisões |
|---------|-----------|----------|
| 4.1 | Dados fornecidos para o cadastro do produto forem inválidos ou incompletos. | Informa que os dados estão errados, volta pro passo 2 |
| 4.2 | Operador tentar cadastrar um produto que já está cadastrado no sistema. | Informar ao operador que o produto já está cadastrado, volta pro passo 1 |

## Emissão de Relatórios

### Objetivo
Este caso de uso descreve o processo de geração de relatórios administrativos e financeiros.

### Pré-condições
1. O administrador deve estar autenticado no sistema.

### Fluxo Principal
| Passo | Descrição | 
|-------|-----------|
| 1 | O administrador seleciona a opção de emitir relatório. | 
| 2 | O sistema exibe opções para o tipo de relatório a ser gerado (administrativo ou financeiro). | 
| 3 | O administrador seleciona o tipo de relatório desejado. |
| 4 | O sistema solicita ao administrador que especifique os critérios do relatório, como período de tempo ou outras opções específicas. |
| 5 | O administrador fornece os critérios do relatório. | 
| 6 | O sistema gera o relatório com base nos critérios fornecidos. | 

### Exceções
| Exceção | Descrição | Decisões |
|---------|-----------|----------|
| 5.1 | Os critérios fornecidos para gerar o relatório não são suficientes ou inválidos. | Informar do erro, voltar ao passo 4. |
| 6.1 | Ocorrer um erro durante a geração do relatório. | Notificar o administrador sobre a falha Voltar ao passo 5 |

