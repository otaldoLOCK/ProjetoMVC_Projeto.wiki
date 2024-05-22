# Caso de Uso: Emissão de Relatório

## Identificação
**ID:** UC005<br>
**Nome:** Emissão de Relatório

## Atores
- **Operador**: Usuário que gera o relatório.
- **Sistema de Relatórios**: Sistema responsável por processar e gerar o relatório.

## Objetivo
Permitir que o operador gere relatórios baseados em dados específicos do sistema.

## Pré-condições
- O operador deve estar autenticado no sistema.
- O operador deve ter permissão para gerar relatórios.

## Pós-condições
- O relatório é gerado e apresentado ao operador.
- O operador pode salvar ou imprimir o relatório.

## Fluxo Principal
1. **O operador acessa a funcionalidade de geração de relatórios.**
   - O sistema exibe as opções de parâmetros para a geração de relatórios.
2. **O operador seleciona os parâmetros do relatório.**
   - O operador escolhe os critérios e o formato do relatório (por exemplo, período de tempo, tipo de dados).
3. **O operador envia a solicitação para gerar o relatório.**
   - O operador clica no botão para gerar o relatório.
4. **O sistema processa a solicitação.**
   - O sistema coleta os dados com base nos parâmetros fornecidos.
5. **O sistema gera o relatório.**
   - O sistema cria o relatório no formato especificado.
6. **O relatório é exibido ao operador.**
   - O operador pode visualizar, salvar ou imprimir o relatório.

## Fluxo Alternativo
### Fluxo Alternativo 1: Falha na Geração do Relatório
A1. **Erro durante a geração do relatório.**
   - O sistema exibe uma mensagem de erro ao operador.
   - O operador pode tentar ajustar os parâmetros e gerar o relatório novamente.

## Requisitos Especiais
- O sistema deve ser capaz de processar grandes volumes de dados sem comprometer o desempenho.
- O relatório deve ser gerado em formatos comuns, como PDF e Excel.
