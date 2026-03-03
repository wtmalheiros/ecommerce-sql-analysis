Projeto: Análise de Dados com PostgreSQL
Objetivo

Desenvolver um banco de dados relacional simulando um e-commerce e realizar análises estratégicas utilizando SQL, com foco em geração de insights para suporte à tomada de decisão.

Este projeto demonstra habilidades em modelagem de dados, construção de consultas analíticas e interpretação de métricas de negócio.

Tecnologias Utilizadas

PostgreSQL

SQL

Git

GitHub

Modelagem do Banco de Dados

O sistema foi estruturado com as seguintes tabelas:

clientes

produtos

pedidos

itens_pedido

A modelagem utiliza:

Chaves primárias (Primary Keys)

Chaves estrangeiras (Foreign Keys)

Relacionamentos entre tabelas por meio de JOINs

A estrutura garante integridade referencial e organização consistente dos dados.

Estrutura do Repositório
ecommerce-sql-analysis/
├── 01_create_tables.sql        # Script de criação das tabelas
├── 02_insert_data.sql          # Inserção de dados simulados
├── 03_business_queries.sql     # Consultas analíticas
└── README.md                   # Documentação do projeto
Análises Realizadas

Foram desenvolvidas consultas SQL para responder às seguintes questões de negócio:

Faturamento total

Receita por estado

Produto mais vendido (quantidade)

Produto que mais gera receita

Cliente com maior volume de compras

Receita mensal

As consultas utilizam:

JOIN

GROUP BY

ORDER BY

Funções agregadas (SUM, COUNT)

Manipulação de datas (DATE_TRUNC)

Principais Insights

Produtos de maior valor unitário possuem impacto significativo no faturamento total.

Há variação relevante na receita ao longo dos meses.

Alguns estados concentram maior volume de vendas, indicando oportunidades estratégicas regionais.

Competências Demonstradas

Modelagem de banco de dados relacional

Escrita de consultas SQL para análise de dados

Interpretação de indicadores de negócio

Organização de projeto com Git

Documentação técnica em GitHub

## Como Executar o Projeto

1. Criar um banco de dados no PostgreSQL.
2. Executar o script 01_create_tables.sql.
3. Executar o script 02_insert_data.sql.
4. Executar o script 03_business_queries.sql.

Autor

William T Malheiros