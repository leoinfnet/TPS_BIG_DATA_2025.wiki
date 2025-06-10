# 📊 Prova Prática — Apache Spark ML com Feature Engineering

## 🎯 Objetivo
Avaliar sua capacidade de aplicar técnicas robustas de *feature engineering*, modelagem preditiva, tuning e avaliação com Apache Spark ML.

---

## 🧩 Parte 1 — Regressão: Previsão de Renda

### 🗂️ Dataset: `clientes.csv` [Download](https://raw.githubusercontent.com/leoinfnet/TPS_BIG_DATA_2025/refs/heads/main/apache_spark/at/clientes.csv)

**Atributos disponíveis:**
- `idade` (int)
- `escolaridade` (string)
- `estado_civil` (string)
- `gastos_mensais` (float)
- `cidade` (string)
- `genero` (string)
- `renda` (float)

---

### 📌 Tarefas

#### 🔍 1. Análise Exploratório-Estatística
- Investigue tipos, valores nulos e estatísticas descritivas.
- Avalie distribuições e correlações entre atributos.
- Elabore pelo menos 3 observações significativas com base nos dados.

#### 🧠 2. Engenharia de Atributos Avançada
Crie novas variáveis que possam melhorar a previsão, por exemplo:
- `faixa_etaria` (categorias por idade)
- `cidade_grande` (binário para SP e RJ)
- `gastos_por_idade` (razão entre gastos e idade)
- `interações` entre variáveis (ex: escolaridade × cidade)

Justifique brevemente a criação de cada nova variável.

#### 🧹 3. Limpeza e Balanceamento dos Dados
- Elimine ou trate outliers em `renda` e `gastos_mensais`.
- Considere agrupar classes raras (ex: cidades ou escolaridades com pouca frequência).
- Garanta um conjunto balanceado para o modelo, evitando viés estatístico.

#### ⚙️ 4. Pré-processamento Aprimorado
- Converta as variáveis categóricas em numéricas.
- Normalize os atributos numéricos se necessário.
- Monte um vetor de atributos final com `VectorAssembler`.

#### 🔄 5. Ajuste de Hiperparâmetros
- Escolha e treine **um modelo de regressão** entre:
  - Linear Regression
  - Decision Tree Regressor
  - Gradient-Boosted Trees Regressor
- Realize ajuste de hiperparâmetros com `ParamGridBuilder`.
- Use validação cruzada (`CrossValidator`) com no mínimo `3 folds`.

#### 📈 6. Avaliação do Modelo
- Utilize métricas como **RMSE** e **R²** para medir desempenho.
- Compare diferentes configurações e justifique a melhor.

#### 💾 7. Entrega Final
- Salve o pipeline final.
- Inclua uma célula explicando a escolha do modelo, atributos e resultados.

---

## 🤖 Parte 2 — Agrupamento com KMeans

### 🧠 Cenário
Você precisa identificar perfis distintos de clientes com base em idade, escolaridade e hábitos de consumo — sem considerar a renda.

---

### 📌 Tarefas

1. Remova a coluna `renda`.
2. Reaplique as etapas de pré-processamento e feature engineering.
3. Treine um modelo com `KMeans`, variando `k` de 3 a 5.
4. Utilize métricas como **Silhouette Score** para escolher o melhor `k`.
5. Descreva os perfis de pelo menos 3 clusters usando estatísticas agregadas.
6. Salve o resultado final (DataFrame com `cluster_id`) em `.parquet`.

---

## ✅ Entregáveis

1. Notebook `.ipynb` com células executadas, código e comentários analíticos.
2. Arquivo `.parquet` com os dados clusterizados.
3. Células Markdown contendo:
   - Justificativa da engenharia de atributos
   - Justificativa da escolha do modelo e dos hiperparâmetros
   - Interpretação dos clusters

---

## ⚠️ Observação
**Entregue o notebook com todas as células executadas e resultados visíveis. Provas sem evidência de execução serão desconsideradas.**

---

## 💡 Dica
Seja criativo e crítico na construção de atributos. A análise de dados vai além de aplicar modelos: reflita sobre a lógica por trás dos padrões.

Boa sorte! 🚀
