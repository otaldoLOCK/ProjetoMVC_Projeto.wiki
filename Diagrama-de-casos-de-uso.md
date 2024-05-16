# Diagrama de Casos de Uso

## Descrição do Diagrama

Este diagrama de casos de uso mostra as interações entre os atores e os casos de uso no sistema. Ele descreve as funcionalidades principais disponíveis para os operadores e administradores do sistema.

## Diagrama

![Diagrama de Casos de Uso](https://github.com/otaldoLOCK/ProjetoMVC_Projeto/blob/main/diagramas/DIAGRAMA_DE_CASO_USO.jpg)

## Atores

- **Operador**: Usuário do sistema que pode efetuar vendas, cadastrar clientes e produtos.
- **Administrador**: Usuário com privilégios adicionais que pode emitir relatórios e tem todas as permissões do operador.

## Casos de Uso

### Efetuar Venda
- **Descrição**: Processo principal de venda realizado pelo operador.
- **Atores**: Operador
- **Relacionamentos**: Inclui autenticação

### Cadastrar Cliente
- **Descrição**: Processo de adicionar novos clientes ao sistema.
- **Atores**: Operador
- **Relacionamentos**: Estende Efetuar Venda, inclui autenticação

### Cadastrar Produto
- **Descrição**: Processo de adicionar novos produtos ao sistema.
- **Atores**: Operador
- **Relacionamentos**: Estende Efetuar Venda, inclui autenticação

### Emissão de Relatórios
- **Descrição**: Geração de relatórios administrativos e financeiros.
- **Atores**: Administrador
- **Relacionamentos**: Inclui autenticação

### Autenticação
- **Descrição**: Processo de login necessário para acessar as funcionalidades do sistema.
- **Atores**: Operador, Administrador
- **Relacionamentos**: Incluído por todos os outros casos de uso

## Relacionamentos

- **Include («include»)**: Indica que um caso de uso sempre invoca outro caso de uso.
- **Extend («extend»)**: Indica que um caso de uso opcionalmente estende o comportamento de outro caso de uso.

### Relacionamentos Específicos

- **Cadastrar Cliente**: Estende Efetuar Venda, inclui Autenticação
- **Cadastrar Produto**: Estende Efetuar Venda, inclui Autenticação
- **Efetuar Venda**: Inclui Autenticação
- **Emissão de Relatórios**: Inclui Autenticação

Com este markdown, você terá uma documentação clara e visual do diagrama de casos de uso, que pode ser facilmente compreendida pelos usuários e desenvolvedores que consultarem a wiki.
