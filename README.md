# 🏗️ E-commerce Data Pipeline

Mini projeto de **Engenharia de Dados** desenvolvido em Python com **NumPy, Pandas e Matplotlib**.

O objetivo é simular um pipeline ETL completo para dados de vendas de um e-commerce, passando por ingestão, validação, limpeza, enriquecimento, transformação e disponibilização de dados para análise.

---

## 🎯 Objetivo do projeto

Este projeto foi desenvolvido para praticar conceitos fundamentais de Engenharia de Dados em um ambiente simples e didático.

O pipeline simula arquivos mensais de vendas e executa as seguintes etapas:

```text
Dados brutos
    ↓
RAW
    ↓
BRONZE
    ↓
Data Quality
    ↓
SILVER
    ↓
GOLD
    ↓
Análise e visualização
```

---

## 🧰 Tecnologias utilizadas

* Python
* NumPy
* Pandas
* Matplotlib
* Jupyter Notebook
* CSV
* Parquet
* PyArrow
* Git
* GitHub

---

## 🧠 Conceitos praticados

Durante o projeto são trabalhados conceitos como:

* ETL
* Data Pipeline
* Batch Processing
* Data Quality
* Data Validation
* Data Cleaning
* Medallion Architecture
* Bronze / Silver / Gold
* Tabelas fato
* Tabelas dimensão
* Chave primária
* Chave estrangeira
* Integridade referencial
* JOIN
* Operações vetorizadas
* Agregações
* Data Mart
* CSV
* Parquet
* Idempotência básica

---

## 🏛️ Arquitetura

O pipeline utiliza uma versão simplificada da **Medallion Architecture**.

### RAW

Contém os arquivos exatamente como foram gerados pela fonte.

Exemplos:

```text
produtos.csv
clientes.csv
vendas_2026_01.csv
vendas_2026_02.csv
...
```

---

### Bronze

A camada Bronze contém os arquivos de vendas consolidados.

Os dados ainda podem possuir problemas como:

* valores ausentes;
* duplicados;
* IDs inválidos;
* quantidades negativas;
* datas inválidas.

---

### Silver

A camada Silver contém dados:

* limpos;
* validados;
* tipados;
* sem duplicados;
* com integridade referencial;
* enriquecidos com informações de produtos e clientes.

---

### Gold

A camada Gold contém dados preparados para consumo analítico.

São geradas métricas como:

* faturamento mensal;
* quantidade de pedidos;
* unidades vendidas;
* número de clientes;
* ticket médio;
* faturamento por categoria.

---

## 📁 Estrutura do projeto

```text
ecommerce-data-pipeline/
│
├── data/
│   ├── raw/
│   │   ├── produtos.csv
│   │   ├── clientes.csv
│   │   └── vendas_2026_XX.csv
│   │
│   ├── bronze/
│   │   └── vendas_bronze.parquet
│   │
│   ├── silver/
│   │   └── vendas_silver.parquet
│   │
│   └── gold/
│       ├── vendas_mensais.csv
│       ├── vendas_mensais.parquet
│       ├── vendas_categoria.csv
│       ├── vendas_categoria.parquet
│       └── data_quality_report.csv
│
├── notebooks/
│   └── pipeline_vendas.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📓 Notebook

O pipeline principal está disponível em:

```text
notebooks/pipeline_vendas.ipynb
```

O notebook contém explicações teóricas e todo o desenvolvimento passo a passo.

---

## 🔄 Fluxo do pipeline

### 1. Geração dos dados

São criadas dimensões de:

* produtos;
* clientes.

Depois são simuladas vendas mensais.

---

### 2. Inserção de problemas de qualidade

Alguns erros são adicionados propositalmente para simular dados reais:

* `NaN`;
* registros duplicados;
* quantidades negativas;
* produtos inexistentes;
* clientes inexistentes;
* datas inválidas.

---

### 3. Ingestão

Os arquivos mensais são encontrados automaticamente:

```python
RAW_DIR.glob("vendas_*.csv")
```

E carregados utilizando:

```python
pd.read_csv()
```

---

### 4. Bronze

Os arquivos são consolidados com:

```python
pd.concat()
```

E armazenados em formato Parquet.

---

## 🔍 Data Quality

Antes da limpeza é executada uma auditoria de qualidade.

São verificadas métricas como:

```text
Total de registros
IDs duplicados
Quantidades ausentes
Quantidades inválidas
Datas inválidas
Produtos inexistentes
Clientes inexistentes
```

São utilizadas funções como:

```python
duplicated()
isna()
isin()
pd.to_numeric()
pd.to_datetime()
```

---

## 🧹 Limpeza dos dados

Na camada Silver são aplicadas regras como:

```python
drop_duplicates()
dropna()
isin()
astype()
```

Também são removidos registros com:

```text
quantity <= 0
```

---

## 🔗 JOIN com dimensões

Os dados de vendas são enriquecidos com informações das tabelas de produtos e clientes.

Exemplo:

```python
silver = silver.merge(
    produtos,
    on="product_id",
    how="left",
    validate="many_to_one"
)
```

Isso adiciona informações como:

* nome do produto;
* categoria;
* preço;
* região do cliente.

---

## 💰 Receita

A receita é calculada utilizando operação vetorizada:

```python
silver["revenue"] = (
    silver["quantity"]
    * silver["unit_price"]
)
```

---

## 🔢 NumPy

NumPy é utilizado para:

### Gerar IDs

```python
np.arange()
```

### Representar valores ausentes

```python
np.nan
```

### Gerar valores aleatórios

```python
rng.choice()
rng.integers()
```

### Criar condições

```python
np.where()
```

### Criar classificações

```python
np.select()
```

---

## 🐼 Pandas

Entre as principais funções utilizadas estão:

```python
pd.DataFrame()
pd.read_csv()
pd.concat()
pd.to_datetime()
pd.to_numeric()
merge()
groupby()
agg()
dropna()
drop_duplicates()
isin()
astype()
to_csv()
to_parquet()
```

---

## 📊 Matplotlib

Matplotlib é utilizado para visualizar:

* problemas de qualidade;
* faturamento mensal;
* faturamento por categoria;
* ticket médio mensal.

Entre as funções utilizadas estão:

```python
plt.figure()
plt.plot()
plt.bar()
plt.title()
plt.xlabel()
plt.ylabel()
plt.xticks()
plt.grid()
plt.tight_layout()
plt.show()
```

---

## 📈 Camada Gold

Uma das tabelas Gold produz métricas mensais:

```python
gold_mensal = (
    silver
    .groupby("month", as_index=False)
    .agg(
        revenue=("revenue", "sum"),
        orders=("sale_id", "nunique"),
        units=("quantity", "sum"),
        customers=("customer_id", "nunique")
    )
)
```

Também é calculado o ticket médio:

```python
gold_mensal["average_ticket"] = (
    gold_mensal["revenue"]
    / gold_mensal["orders"]
)
```

---

## 📦 CSV e Parquet

O projeto utiliza dois formatos.

### CSV

Formato simples e de fácil visualização.

### Parquet

Formato colunar bastante utilizado em Engenharia de Dados.

Principais vantagens:

* compressão;
* armazenamento eficiente;
* preservação de tipos;
* leitura analítica mais eficiente.

---

## ▶️ Como executar

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/ecommerce-data-pipeline.git
```

Entre na pasta:

```bash
cd ecommerce-data-pipeline
```

Crie um ambiente virtual:

```bash
python -m venv .venv
```

### Windows

```bash
.venv\Scripts\activate
```

### Linux / macOS

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Inicie o Jupyter:

```bash
jupyter notebook
```

Abra:

```text
notebooks/pipeline_vendas.ipynb
```

E execute as células em ordem.

---

## 📦 requirements.txt

O projeto utiliza:

```text
numpy
pandas
matplotlib
pyarrow
jupyter
```

---

## 📊 Algumas métricas produzidas

O pipeline permite responder perguntas como:

* Qual foi o faturamento total?
* Qual categoria gerou maior receita?
* Quantos pedidos foram processados?
* Quantos clientes realizaram compras?
* Qual foi o ticket médio mensal?
* Quantos registros foram rejeitados?
* Qual foi a taxa de registros válidos?
* Quais problemas de qualidade apareceram na origem?

---

## 🚀 Próximas melhorias

Este projeto pode evoluir com:

* PostgreSQL;
* SQL;
* Docker;
* Airflow;
* Prefect;
* processamento incremental;
* particionamento por data;
* logging;
* testes automatizados;
* Great Expectations;
* dbt;
* Data Warehouse;
* Power BI;
* CI/CD com GitHub Actions.

Uma futura estrutura poderia separar o pipeline em:

```text
src/
├── extract.py
├── transform.py
├── load.py
└── quality.py
```

---

## 📚 Aprendizados

Este projeto foi desenvolvido para consolidar conhecimentos de Python aplicados à Engenharia de Dados.

O principal objetivo não é apenas realizar análises, mas compreender todo o ciclo de vida dos dados:

```text
Origem
↓
Ingestão
↓
Validação
↓
Transformação
↓
Armazenamento
↓
Disponibilização
↓
Consumo
```

---

## 👨‍💻 Autor

**Caio Moreno**

Projeto desenvolvido como parte dos meus estudos em **Ciência, Análise e Engenharia de Dados**.

GitHub: [CaioMoreno461](https://github.com/CaioMoreno461)

---

## 📄 Licença

Projeto desenvolvido para fins educacionais e de portfólio.
