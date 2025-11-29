

## 📚 Projeto **Catálogo** Saber — Scripts SQL

Este repositório **engloba** os arquivos SQL desenvolvidos para a **cadeira** **"Modelagem e Manipulação de Informação"**, utilizando MySQL, com o objetivo de **edificar**, **preencher** e **analisar** um banco de dados **integralmente** baseado no mini-mundo de uma **loja** de livros e papelaria. **Abarca** comandos para a **formação** de tabelas, **inserção** de dados, **investigações**, **modificações** e **remoções**.

-----

## 📁 **Disposição** do Repositório

├── 01\_create\_tables.sql $\quad \to$ **Geração** das tabelas
├── 02\_insert.sql $\quad \quad \quad \to$ **Preenchimento** dos dados
├── 03\_select.sql $\quad \quad \quad \to$ **Consultas de** **Busca** (`SELECT`)
├── 04\_update\_delete.sql $\quad \to$ **Instruções** `UPDATE` e `DELETE`
└── README.md $\quad \quad \quad \quad \to$ **Documento** **Principal**

-----

## 🗂️ **Conteúdo** dos Arquivos

**01\_create\_tables.sql**
**Reúne** os comandos SQL **necessários** para a **formação** de todas as tabelas do **esquema** **"Catálogo Saber"**. Inclui a **definição** de chaves primárias, estrangeiras, **vínculos** e **tipagens** de dados.

**02\_insert.sql**
**Código** responsável pela **carga** inicial das tabelas:

  * Cliente
  * Vendedor
  * Fornecedor
  * Autor
  * Editora
  * Livro
  * Papelaria
  * Livro\_Autor (**tabela de ligação** N:N)
  * Venda
  * Item\_Venda
    Os dados foram **idealizados** de forma coerente com o mini-mundo proposto.

**03\_select.sql**
Contém **uma variedade de** consultas SQL utilizando:

  * `WHERE`
  * `LIKE`
  * `ORDER BY`
  * `JOIN`
  * `GROUP BY`
  * `LIMIT`
    As consultas **possibilitam** **a visualização** de clientes, **transações**, livros, itens de venda, **artigos** de papelaria, autores e editoras.

**04\_update\_delete.sql**
Inclui **instruções**:

  * `UPDATE` (**ajuste** e correção de registros)
  * `DELETE` (**eliminação** segura de dados com **critérios**)
    Todos os comandos **estão em conformidade** com as restrições de integridade referencial do banco.

-----

## 🛠️ `dump_livraria.sql` (**Facultativo**)

Caso **esteja presente**, este arquivo **apresenta** o **backup** completo **produzido** pelo MySQL Workbench, **viabilizando** a **reconstituição** de **toda a base** em **outra plataforma**.

-----

## 💻 **Tecnologias** Utilizadas

  * MySQL Server
  * MySQL Workbench
  * VS Code
  * Git & GitHub

-----

## ▶️ Como **Iniciar** os Arquivos

1.  **Constituir** o Banco de Dados
    No MySQL Workbench:

    ```sql
    CREATE DATABASE catalogo_saber;
    USE catalogo_saber;
    ```

-----