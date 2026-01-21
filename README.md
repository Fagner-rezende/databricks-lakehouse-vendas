# 🧱 Enterprise Data Lakehouse com Databricks & Delta Lake

![Databricks](https://img.shields.io/badge/Databricks-Serverless-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Spark](https://img.shields.io/badge/Apache%20Spark-Analytics-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Python](https://img.shields.io/badge/Python-Logging-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-Storage-00ADEF?style=for-the-badge&logo=deltalake&logoColor=white)

Este projeto implementa um pipeline de dados **End-to-End** robusto utilizando a arquitetura **Lakehouse** no Databricks. O foco principal foi simular um ambiente corporativo real, priorizando **Observabilidade (Logging)**, **Qualidade de Dados** e **Entrega de Valor (Dashboards)**.

---

## 🏗️ Arquitetura Medalhão (Medallion Architecture)

O pipeline transforma dados brutos em inteligência de negócio seguindo as 3 camadas clássicas:

1.  **🥉 Bronze (Raw):** Ingestão de arquivos JSON simulando um E-commerce em tempo real. Os dados são persistidos no formato **Delta** mantendo o histórico completo.
2.  **🥈 Silver (Trusted):** Limpeza e refinamento.
    * *Regra de Negócio 1:* Remoção de pedidos duplicados.
    * *Regra de Negócio 2:* Filtragem de pedidos cancelados.
    * *Audit:* Contagem e log de quantos registros foram descartados.
3.  **🥇 Gold (Business):** Agregação de dados para Analytics.
    * Cálculo de receita total por produto.
    * Total de vendas canceladas.


---

## ⚠️ Decisões de Arquitetura & Infraestrutura

Durante o desenvolvimento neste ambiente de laboratório (Databricks Community/Serverless), encontramos restrições de segurança que exigiram adaptações inteligentes:

### Por que não usamos o DBFS Root?
Em ambientes Databricks modernos (Secure by Default), o acesso de escrita à raiz do sistema de arquivos distribuído (`dbfs:/`) é bloqueado para prevenir exposição de dados.
* **O Erro Encontrado:** `java.lang.SecurityException: Public DBFS root is disabled.`
* **A Solução:** Utilizamos o armazenamento efêmero do Driver Local (`file:/`) como **Landing Zone Temporária**.
* **Cenário Real:** Em um ambiente de produção (Enterprise), substituiríamos esta etapa por uma montagem de **AWS S3 Bucket** ou **Azure Data Lake Gen2** via Unity Catalog External Volumes.

---

## 🛠️ Destaques Técnicos (Enterprise Level)

Diferente de scripts básicos, este projeto segue padrões de engenharia de software:

* **🚫 Zero Prints:** Substituição de `print()` por um sistema de **Logging Estruturado** (`INFO`, `WARN`, `ERROR`), permitindo rastreabilidade total do pipeline.
* **🛡️ Error Handling:** Uso de blocos `try/except` para garantir que falhas sejam capturadas e reportadas sem derrubar o cluster silenciosamente.
* **⚡ Spark Optimization:** Uso de DataFrames Spark e formato Delta Lake para performance em grandes volumes.

---

## 📊 Resultados Visuais (Dashboards)

O output final do projeto são painéis visuais nativos do Databricks para suporte à decisão executiva.

### 1. Análise de Receita
*Identificação dos produtos "campeões" de venda*

![Gráfico de Barras - Receita](docs/images/grafico_barras.png)

### 2. Monitoramento Operacional
*Visão da saúde das vendas (Aprovados vs. Cancelados) consumindo dados da camada Bronze.*

![Gráfico Donut - Status](docs/images/grafico_pizza.png)

### 3. Logs de Execução
*Exemplo de log estruturado gerado durante a execução do pipeline.*

![Logs do Console](docs/images/logs_execution.png)

---

## 🚀 Como Executar

Este projeto foi desenvolvido no **Databricks Community Edition**.

1.  Importe o notebook `notebooks/etl_pipeline.ipynb` para seu Workspace.
2.  Execute as células sequencialmente. O script possui um gerador de dados embutido que cria arquivos falsos na hora.
3.  Analise os logs de saída para verificar a saúde do processamento.

---

## 🚀 Melhorias Futuras (Roadmap)

Para evoluir este MVP para um produto de escala massiva, os próximos passos seriam:

1.  **Orquestração:** Migrar a execução do Notebook para **Databricks Workflows (Jobs)**, permitindo agendamento e retry automático.
2.  **Storage Cloud Native:** Implementar conexão com **AWS S3** ou **Azure Blob Storage** para persistência definitiva dos arquivos JSON brutos (evitando perda se o cluster desligar).
3.  **Streaming:** Converter a leitura batch (`spark.read`) para **Spark Structured Streaming** (`spark.readStream`) e **Auto Loader**, processando vendas no milissegundo em que chegam.
4.  **Data Quality Framework:** Implementar **Great Expectations** ou **Soda** para testes de contrato de dados automatizados antes da ingestão.

---

## 📞 Contato

**Fagner Rezende** Engenharia de Dados | Databricks | AWS | Python  
[LinkedIn](https://www.linkedin.com/in/fagnerabrezende) | [GitHub](https://github.com/Fagner-rezende)