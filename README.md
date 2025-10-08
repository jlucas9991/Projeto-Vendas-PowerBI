# Projeto Vendas Power BI

Este repositório contém um projeto completo de exemplo para um pipeline **SQL → ETL (Python) → Power BI**.

## Estrutura do repositório

```
Projeto-Vendas-PowerBI/
├── README.md
├── SQL/
│   ├── 01_Create_Tables.sql
│   ├── 02_Insert_Sample_Data.sql
│   └── 03_Views_e_Queries.sql
├── ETL/
│   ├── etl_vendas.py
│   └── requirements.txt
├── PowerBI/
│   └── (coloque aqui seu Dashboard.pbix)
├── Dados/
│   ├── clientes.csv
│   ├── produtos.csv
│   ├── pedidos.csv
│   └── itens.csv
├── imagens/
└── Dados_Processados/ (gerado pelo ETL)
```

## Como usar

1. **Criar o banco e tabelas**
   - Importe o script `SQL/01_Create_Tables.sql` no MySQL para criar as tabelas.
   - Importe os CSVs da pasta `Dados/` usando o MySQL Workbench ou outro cliente.
   - (Opcional) Edite `SQL/02_Insert_Sample_Data.sql` e realize inserts.

2. **Executar o ETL**
   - Ajuste as credenciais no arquivo `ETL/etl_vendas.py` (bloco CONFIG).
   - Crie um ambiente virtual e instale dependências:
     ```bash
     python -m venv venv
     source venv/bin/activate   # Linux/Mac
     venv\Scripts\activate    # Windows (PowerShell)
     pip install -r ETL/requirements.txt
     ```
   - Execute:
     ```bash
     python ETL/etl_vendas.py
     ```
   - Os CSVs processados aparecerão em `Dados_Processados/` (Vendas_Mensal.csv, Vendas_Produto.csv, Clientes_Resumo.csv)

3. **Power BI**
   - Abra Power BI Desktop e conecte-se aos CSVs em `Dados_Processados/` ou direto aos CSVs originais em `Dados/`.
   - Crie visuais: Receita por mês, Top produtos, Clientes mais ativos, Taxa de conversão por região, etc.

## Observações
- O arquivo `PowerBI/Dashboard.pbix` não está incluído neste gerador automático — adicione seu .pbix exportado do Power BI Desktop.
- Para projetos profissionais, considere usar ferramentas ETL como Airflow/SSIS e um Data Warehouse (ex: Amazon Redshift, Azure Synapse).

## Licença
Coloque aqui a licença desejada (ex: MIT).

*Gerado em: 2025-10-08T01:09:07.632680 UTC*
