```markdown
### Cenário de Teste: Emissão de Relatório

#### Objetivo
Verificar o processo de emissão, visualização e exportação de relatórios no sistema, incluindo fluxos alternativos para erros.

#### Pré-condições
1. O operador deve estar autenticado no sistema com permissões para emitir relatórios.
2. Devem haver dados válidos no sistema para a geração do relatório.

#### Passos do Teste

##### Fluxo Principal

| Nº  | Passo                      | Descrição                                                                                           | Dados de Teste                                           | Resultado Esperado                                                                   |
|-----|----------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------------------------------|
| 1   | **Autenticação do Operador** | **Dado**: Um operador autenticado no sistema. <br> **Quando**: O operador tenta emitir um relatório. <br> **Então**: O sistema permite a emissão do relatório. | Operador: "admin", Senha: "senha123"                     | O operador é autorizado a realizar a emissão do relatório.                          |
| 2   | **Seleção dos Parâmetros**  | **Dado**: O operador está na tela de emissão de relatório. <br> **Quando**: Seleciona os parâmetros necessários (data inicial, data final, tipo de relatório). <br> **Então**: O sistema exibe opções válidas. | Data Inicial: "01/06/2024", Data Final: "30/06/2024", Tipo: "Vendas" | Parâmetros são selecionados e válidos.                                              |
| 3   | **Geração do Relatório**   | **Dado**: Parâmetros selecionados para o relatório. <br> **Quando**: O operador gera o relatório. <br> **Então**: O sistema processa e exibe o relatório. | -                                                        | O relatório é gerado e exibido corretamente.                                          |
| 4   | **Exportação do Relatório** | **Dado**: O operador visualiza o relatório gerado. <br> **Quando**: Opta por exportar o relatório para PDF. <br> **Então**: O sistema exporta o relatório. | Formato: PDF                                            | O relatório é exportado para PDF com sucesso.                                         |

##### Fluxo Alternativo - Erro na Exportação

| Nº  | Passo                           | Descrição                                                                                           | Dados de Teste                                           | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------------------------------|
| 4a  | **Erro na Exportação**           | **Dado**: O operador tenta exportar o relatório para um formato inválido. <br> **Quando**: Seleciona um formato inexistente. <br> **Então**: O sistema exibe uma mensagem de erro. | Formato: XLSX                                           | O sistema exibe uma mensagem informando que o formato é inválido.                     |

##### Fluxo Alternativo - Erro na Visualização

| Nº  | Passo                           | Descrição                                                                                           | Dados de Teste                                           | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------------------------------|
| 3a  | **Erro na Visualização**         | **Dado**: O operador tenta visualizar um relatório que não existe. <br> **Quando**: Seleciona um relatório inexistente. <br> **Então**: O sistema exibe uma mensagem de erro. | Relatório: "Relatório de Vendas de Junho de 2024"         | O sistema exibe uma mensagem informando que o relatório não existe.                    |

##### Fluxo Alternativo - Cancelamento

| Nº  | Passo                           | Descrição                                                                                           | Dados de Teste                                           | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------------------------------|
| 1a  | **Cancelamento da Emissão**      | **Dado**: O operador está na tela de seleção de parâmetros. <br> **Quando**: Opta por cancelar a emissão do relatório. <br> **Então**: O sistema retorna à página inicial. | -                                                        | O sistema retorna à página inicial sem emitir o relatório.                            |
```