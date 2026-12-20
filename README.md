
<h1 align="center">Bank Churn Analysis (Análise de Evasão Bancária)</h1>


  Projeto de análise de dados com foco na identificação dos principais fatores associados à evasão de clientes (<i>customer churn</i>) em uma carteira bancária de 10.000 clientes.
</p>


  O objetivo foi investigar padrões de comportamento relacionados ao cancelamento de contas, estimar o impacto financeiro da evasão e desenvolver recomendações que possam auxiliar estratégias de retenção de clientes.
</p>

---

Tecnologias e ferramentas

PostgreSQL: estruturação do banco de dados, criação e organização de tabelas.</br>
SQL: consultas, exploração, tratamento e análise dos dados.</br>
pgAdmin: gerenciamento e administração do banco de dados.</br>
Power BI: criação de dashboards e visualização dos indicadores e resultados da análise.</br>

Etapas do projeto

1. Importação e estruturação dos dados no PostgreSQL.
2. Verificação da integridade dos dados, incluindo valores nulos, tipos de dados e inconsistências.
3. Tratamento e preparação dos dados para análise.
4. Exploração dos dados por meio de consultas SQL.
5. Identificação de padrões relacionados ao churn e avaliação dos impactos financeiros.
6. Desenvolvimento de dashboards interativos no Power BI.

Fonte de dados

O projeto utiliza três datasets fictícios disponibilizados na plataforma Kaggle, utilizados para fins de estudo e análise.



| Dataset 1 | [Acessar no Kaggle](https://www.kaggle.com/datasets/bhuviranga/customer-churn-data?resource=download) |
| Dataset 2 | [Acessar no Kaggle](https://www.kaggle.com/datasets/shivamb/bank-customer-segmentation) |
| Dataset 3 | [Acessar no Kaggle](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers) |

---

## Principais indicadores

| Indicador | Resultado |
|---|---:|
| Total de clientes analisados | 10.000 |
| Clientes perdidos (churn) | 2.037 (20,37%) |
| Saldo total da carteira | US$ 764,86 milhões |
| Saldo associado aos clientes que saíram | US$ 185,59 milhões (24,3%) |
| Receita anual perdida | US$ 3,37 milhões (23,78%) |

## Principais Insights

A análise identificou os seguintes padrões relacionados à evasão de clientes:

### 1. Concentração geográfica e demográfica

A Alemanha concentra aproximadamente 40% dos casos de churn, apesar de representar cerca de 25% da base de clientes. Dentro desse mercado, as mulheres apresentam uma taxa de evasão superior à dos homens.

### 2. Faixa etária

Clientes entre 40 e 49 anos representam o maior volume absoluto de evasão. Já a faixa de 50 a 59 anos apresenta a maior taxa proporcional de churn, indicando um risco elevado nesse segmento.

### 3. Inatividade e saldo bancário

Clientes inativos que ainda possuem saldo apresentam uma taxa de churn de 31,63% e representam quase metade de todas as saídas identificadas. Esse grupo se destaca pelo potencial impacto financeiro associado à evasão.

### 4. Quantidade de produtos e impacto financeiro

Clientes com apenas um produto representam a maior parcela da receita anual perdida. Em contrapartida, clientes com dois produtos apresentam a menor taxa de churn (7,58%). Os segmentos Prime e Private apresentam taxas de evasão elevadas, mas possuem bases menores, exigindo uma investigação mais aprofundada.

### 5. Variáveis com baixa associação ao churn

Credit Score, utilização de cartão de crédito e tempo de relacionamento apresentaram diferenças pouco expressivas entre clientes retidos e clientes que abandonaram o banco, não se destacando como fatores relevantes de diferenciação nesta análise.


---


