### Caso de Uso: Emissão de Relatórios

- **Identificador:** UC005
- **Atores:** Administrador, Operador
- **Sumário:** Este caso de uso descreve o processo de geração de relatórios administrativos e financeiros no sistema.
- **Complexidade:** Média
- **Pré-Condições:** 
  1. O administrador deve estar autenticado no sistema.
- **Pós-Condições:** 
  - O relatório é gerado e exibido para o administrador.
- **Ponto de Inclusão:** UC004 - Efetuar Autenticação
- **Ponto de Extensão:** Não há

#### Fluxo Principal

| Passo | Descrição |
|-------|-----------|
| 1 | O administrador seleciona a opção de emissão de relatórios. |
| 2 | O sistema exibe uma lista de tipos de relatórios disponíveis para geração. |
| 3 | O administrador seleciona o tipo de relatório desejado. |
| 4 | O administrador informa os dados para criação do relatório |
| 5 | O sistema valida os dados informados |
| 6 | O sistema gera o relatório conforme o tipo selecionado. |
| 7 | O sistema exibe o relatório para o administrador. |

#### Fluxo Alternativo

| Passo | Descrição |
|-------|-----------|
| 5a | dados insuficientes |
| 5a1 | O sistema informa dados insuficientes |
| 5a2 | Retorna ao passo 4 do fluxo principal |

#### Fluxo de Exceção

| Exceção | Descrição |
|---------|-----------|
| O administrador cancela o processo | O administrador cancela a criação de relatório |
