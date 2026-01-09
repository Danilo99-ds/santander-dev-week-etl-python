# Desafio ETL - Santander Dev Week 2025

Este projeto é parte do Bootcamp Santander Dev Week. O objetivo é criar um pipeline de dados ETL (Extract, Transform, Load) utilizando Python.

## O Desafio
Devido à instabilidade da API original proposta no curso, optei por implementar a **Alternativa 1**, criando um pipeline robusto que não depende de disponibilidade externa.

## O Pipeline ETL

1.  **Extract:** Criação de uma base de dados simulada (lista de dicionários) contendo ID, Nome e Interesses dos clientes.
2.  **Transform:** Utilização de IA (via OpenAI API) para gerar mensagens de marketing personalizadas baseadas nos interesses de cada cliente.
3.  **Load:** Armazenamento dos dados enriquecidos em um arquivo CSV local (`campanha_marketing_final.csv`).

## Tecnologias
* Python
* Pandas
* OpenAI API (Opcional/Integrada)

## Como Executar
1. Clone o repositório.
2. Instale as dependências: `pip install -r requirements.txt`
3. Execute o notebook `notebook_etl.ipynb`.
   