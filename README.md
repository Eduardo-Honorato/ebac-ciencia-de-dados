# EBAC - Profissão: Cientista de Dados

Repositório com os exercícios práticos que desenvolvo durante o curso de Cientista de Dados da EBAC. Cada módulo fica em uma pasta própria, com o notebook e os dados necessários para executá-lo.

## Estrutura

```
ebac-ciencia-de-dados/
├── README.md
└── modulo-24-sql/
    ├── Profissao_Cientista_de_Dados_M24_Pratique.ipynb
    └── TB_VENDAS_TAREFA.csv
```

## Módulo 24 - Bancos de Dados + SQL

Exercício de introdução ao SQL usando SQLite dentro de um notebook do Google Colab. A tabela `TB_Vendas` é carregada de um CSV para um banco em memória, e as consultas são executadas com `pandas.read_sql_query`.

### Base de dados

`TB_VENDAS_TAREFA.csv` (separador `;`, 24 registros de vendas):

| Coluna       | Descrição                         |
|--------------|-----------------------------------|
| `ID_COMPRA`  | Identificador da compra           |
| `ID_CLIENTE` | Identificador do cliente          |
| `PRODUTO`    | Produto vendido (camiseta, calça, bermuda...) |
| `VALOR_UNID` | Valor unitário do produto         |
| `UNIDADES`   | Quantidade vendida                |

### Consultas desenvolvidas

1. Todas as linhas e colunas da tabela:
   ```sql
   SELECT * FROM TB_Vendas
   ```
2. Apenas a coluna `PRODUTO`, limitada a 10 linhas:
   ```sql
   SELECT PRODUTO FROM TB_Vendas LIMIT 10
   ```
3. Média do valor por unidade e média das unidades vendidas, com colunas renomeadas via `AS`:
   ```sql
   SELECT
       AVG(CAST(REPLACE(VALOR_UNID, ',', '.') AS REAL)) AS "média de unidade",
       AVG(UNIDADES) AS "média de unidade vendida"
   FROM TB_Vendas
   ```
4. Valor total gasto por compra (valor unitário x unidades):
   ```sql
   SELECT
       ID_COMPRA,
       ID_CLIENTE,
       CAST(REPLACE(VALOR_UNID, ',', '.') AS REAL) * UNIDADES AS "valor total gasto"
   FROM TB_Vendas
   ```
5. Desafio: média do valor total gasto:
   ```sql
   SELECT
       AVG(CAST(REPLACE(VALOR_UNID, ',', '.') AS REAL) * UNIDADES) AS "média do valor total gasto"
   FROM TB_Vendas
   ```

Resultados das agregações: média do valor unitário de aproximadamente 64,00, média de 1,83 unidades por compra e média do valor total gasto de aproximadamente 109,71.

O notebook também traz três respostas escritas comparando SQL e Python, bancos de dados relacionais e não relacionais, e a praticidade do SQL em consultas rápidas.

### Observação sobre o tratamento do valor unitário

O CSV usa vírgula como separador decimal (por exemplo, `34,5`). Como o arquivo é lido com `delimiter=';'` e sem o parâmetro `decimal=','`, a coluna `VALOR_UNID` entra no SQLite como texto, e o SQLite interpreta `34,5` como `34`, o que distorce as médias e os totais (a média do valor total sairia 108,63 em vez de 109,71). Para manter o código de configuração do notebook intacto, o tratamento foi feito dentro das próprias consultas, com `REPLACE` para trocar a vírgula por ponto e `CAST` para converter em número.

## Como executar

1. Abra o notebook no [Google Colab](https://colab.research.google.com/) (ou em qualquer ambiente Jupyter).
2. Faça upload do arquivo `TB_VENDAS_TAREFA.csv` para o mesmo diretório do notebook.
3. Execute as células em ordem.

Para rodar localmente:

```bash
pip install pandas jupyter
jupyter notebook
```

O módulo `sqlite3` já vem com o Python.

## Tecnologias

- Python
- SQLite (`sqlite3`)
- pandas
- Google Colab / Jupyter Notebook

## Autor

**Eduardo Honorato**

- GitHub: [Eduardo-Honorato](https://github.com/Eduardo-Honorato)
- LinkedIn: [eduardo-henrique-dias](https://www.linkedin.com/in/eduardo-henrique-dias-a47871380)
