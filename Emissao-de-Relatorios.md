---

# Caso de Teste: Emissão de Relatórios

## Objetivo
Testar o processo de emissão de relatórios administrativos e financeiros.

## Pré-condições
1. O operador deve estar autenticado no sistema como administrador.

## Passos do Teste

### Passos Detalhados

| Nº  | Passo                           | Descrição                                                                                                 | Dados de Teste                                 | Resultado Esperado                                                                   |
|-----|---------------------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------|--------------------------------------------------------------------------------------|
| 1   | **Seleção do Tipo de Relatório** | **Dado**: O operador está autenticado como administrador no sistema. <br> **Quando**: O operador acessa a página de emissão de relatórios. <br> **Então**: O operador pode selecionar o tipo de relatório desejado. | -                                              | Página de emissão de relatórios é exibida corretamente com opções de tipos de relatórios disponíveis.                  |
| 2   | **Seleção de Parâmetros**      | **Dado**: O operador escolhe o tipo de relatório desejado. <br> **Quando**: O operador seleciona os parâmetros específicos para o relatório. <br> **Então**: Os parâmetros são enviados para a geração do relatório. | Tipo de Relatório: "Vendas por Período"        | Parâmetros selecionados são enviados corretamente para a geração do relatório.             |
| 3   | **Geração do Relatório**      | **Dado**: O sistema recebe os parâmetros selecionados pelo operador. <br> **Quando**: O sistema gera o relatório com base nos parâmetros fornecidos. <br> **Então**: O relatório é gerado com sucesso. | Período: "01/01/2024 - 31/01/2024"          | O relatório é gerado corretamente com os dados específicos do período selecionado.          |
| 4   | **Visualização do Relatório**  | **Dado**: O relatório foi gerado com sucesso. <br> **Quando**: O operador visualiza o relatório na tela. <br> **Então**: O relatório é exibido corretamente na tela para análise. | -                                              | O relatório é exibido corretamente na tela com todos os dados relevantes.                    |
| 5   | **Exportação do Relatório**    | **Dado**: O relatório está disponível para exportação. <br> **Quando**: O operador decide exportar o relatório. <br> **Então**: O relatório é exportado com sucesso no formato desejado. | Formato: PDF                                   | O relatório é exportado corretamente no formato PDF e pode ser salvo ou impresso.           |

