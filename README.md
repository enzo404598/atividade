## Requisitos Funcionais (RF)

Os requisitos funcionais descrevem o que o sistema deverá fazer.

### RF01 — Cadastro de Produtos

O sistema deverá permitir o cadastro de produtos da padaria contendo:

* Nome do produto;
* Categoria;
* Data de validade;
* Quantidade atual em estoque;
* Quantidade mínima esperada.

### RF02 — Cadastro de Categorias

O sistema deverá permitir cadastrar categorias de produtos, como:

* Pães;
* Bolos;
* Bebidas;
* Frios.

### RF03 — Relacionamento entre Produto e Categoria

O sistema deverá associar cada produto a uma categoria específica.

### RF04 — Consulta de Produtos

O sistema deverá permitir visualizar todos os produtos cadastrados no estoque.

### RF05 — Controle de Estoque

O sistema deverá permitir:

* Aumentar a quantidade de produtos em estoque;
* Diminuir a quantidade de produtos em estoque.

### RF06 — Alerta de Estoque Baixo

O sistema deverá informar quando a quantidade atual de um produto estiver abaixo da quantidade mínima definida.

### RF07 — Filtro por Categoria

O sistema deverá permitir filtrar produtos de acordo com a categoria.

### RF08 — Controle de Validade

O sistema deverá permitir consultar:

* Produtos vencidos;
* Produtos próximos do vencimento.

### RF09 — Atualização de Produtos

O sistema deverá permitir atualizar informações dos produtos cadastrados.

### RF10 — Exclusão de Produtos

O sistema deverá permitir remover produtos do sistema.

### RF11 — Persistência de Dados

O sistema deverá armazenar os dados em um banco de dados relacional utilizando MySQL.

---

## Requisitos Não Funcionais (RNF)

Os requisitos não funcionais descrevem como o sistema deverá funcionar.

### RNF01 — Linguagem de Programação

O sistema deverá ser desenvolvido utilizando Java versão 17 ou 21.

### RNF02 — Ambiente de Desenvolvimento

O sistema deverá ser desenvolvido utilizando a IDE IntelliJ IDEA.

### RNF03 — Estrutura do Projeto

O projeto deverá utilizar o padrão Maven para gerenciamento de dependências.

### RNF04 — Banco de Dados

O sistema deverá utilizar o SGBD MySQL.

### RNF05 — Conexão com Banco

O sistema deverá utilizar o driver JDBC MySQL Connector versão 8.4.0.

### RNF06 — Organização do Código

O sistema deverá possuir separação em camadas:

* Model;
* DAO;
* Conexão;
* Classe principal.

### RNF07 — Tratamento de Exceções

O sistema deverá tratar erros de conexão com banco de dados utilizando `try-catch`.

### RNF08 — Integridade dos Dados

O banco de dados deverá garantir:

* Chaves primárias;
* Chaves estrangeiras;
* Relacionamentos consistentes.

### RNF09 — Desempenho

As consultas de estoque deverão retornar resultados rapidamente para facilitar o controle da padaria.

### RNF10 — Usabilidade

O sistema deverá possuir comandos simples e organizados para facilitar o uso.

### RNF11 — Compatibilidade

O sistema deverá funcionar em computadores com suporte ao Java e MySQL.

### RNF12 — Segurança Básica

O acesso ao banco de dados deverá utilizar usuário e senha configurados na classe de conexão.
