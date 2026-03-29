# 📊 Inteligência de Vendas e Logística E-commerce (Olist)

Este projeto apresenta uma análise profunda de uma operação de marketplace, utilizando **SQL** para transformar dados brutos em decisões estratégicas. Estruturei um ambiente de banco de dados relacional para investigar o comportamento de compra, performance regional e eficiência na entrega.

## 🛠️ Stack Técnica
* **Linguagem:** Python
* **Bibliotecas:** Pandas, SQLite3
* **Banco de Dados:** SQLite
* **Ferramenta:** Jupyter Notebook

## 🔍 O que foi desenvolvido
Nesta primeira etapa do ecossistema de dados, foquei na extração e tratamento via SQL:
* **Modelagem de Dados:** Criação de um banco de dados `.db` a partir de múltiplos arquivos CSV, estabelecendo chaves primárias e relacionamentos.
* **Consultas Avançadas:** Uso de `JOINs` complexos, subqueries e funções de agregação para consolidar informações de pedidos, pagamentos e clientes.
* **Métricas de Negócio:** Criação de lógica de cálculo para taxas de cancelamento e performance logística.

## 📈 Principais Achados (Insights)

### 1. Saúde da Operação
Identifiquei que a taxa de cancelamento de pedidos é de apenas **0,89%**. Este índice é extremamente positivo, indicando que o processo de checkout e a intenção de compra dos usuários possuem baixa fricção.

### 2. Oportunidade Geográfica
Embora São Paulo detenha o maior volume total de vendas, notei que o **Rio de Janeiro** apresenta um ticket médio superior. Isso sugere um público com maior poder aquisitivo ou preferência por produtos de categorias Premium, sendo um alvo estratégico para campanhas de marketing segmentadas.

### 3. Gargalo Logístico
A análise revelou uma taxa de atraso nas entregas de **8,11%** (comparando a data de entrega real com a estimada). Este é o principal ponto de atenção identificado, pois impacta diretamente a experiência do cliente e pode ser o foco de uma futura auditoria de transportadoras.

## 🚀 Próximos Passos
Este repositório é a base de um projeto de ponta a ponta. As próximas fases incluem:
1.  **Visualização (BI):** Criação de um Dashboard interativo no Power BI conectado a este banco de dados.
2.  **Ciência de Dados:** Aplicação de modelos de Machine Learning para segmentação de clientes (RFM).

---
**Dados originais:** [Dataset Público da Olist no Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
