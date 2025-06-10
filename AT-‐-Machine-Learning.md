# 📊 Prova Prática — Apache Spark ML com Feature Engineering

## 🎯 Objetivo
Avaliar sua capacidade de aplicar técnicas de *feature engineering*, modelagem preditiva e análise de agrupamento usando Apache Spark ML.

Você irá trabalhar com um conjunto de dados contendo informações de clientes e realizar duas tarefas distintas: **modelagem de regressão** e **segmentação por agrupamento (KMeans)**.

---

## 🧩 Parte 1 — Regressão: Previsão de Renda

### 🗂️ Dataset: `clientes.csv`

**Campos disponíveis:**
- `idade` (int)
- `escolaridade` (string)
- `estado_civil` (string)
- `gastos_mensais` (float)
- `cidade` (string)
- `genero` (string)
- `renda` (float)

### 📌 Tarefa
Você é cientista de dados de uma empresa de crédito. Seu objetivo é prever a **renda dos clientes** com base nos dados demográficos e de comportamento.

1. Faça a leitura do arquivo CSV com Spark.
2. Faça uma análise exploratória inicial:
   - Investigue a estrutura e os tipos dos dados.
   - Verifique se há valores ausentes ou inconsistentes.
   - Calcule estatísticas descritivas das colunas numéricas.
   - Analise a distribuição de variáveis categóricas.
   - Verifique correlações entre atributos numéricos, como idade, gastos e renda.
   - Elabore pelo menos 3 observações ou hipóteses sobre os dados com base na análise.

3. Aplique as seguintes transformações:
   - Converta as variáveis categóricas em formato numérico.
   - Monte um vetor de atributos para alimentar o modelo.
   - Escalone os atributos numéricos, se necessário.

4. Separe os dados em treino e teste (por exemplo, 80/20).

5. Escolha e aplique **um algoritmo de regressão**:
   - Linear Regression
   - Decision Tree Regressor
   - Gradient-Boosted Trees Regressor

6. Avalie o modelo com métricas adequadas, como erro quadrático médio e coeficiente de determinação.

7. Justifique sua escolha de modelo em uma célula de texto.

8. Salve o pipeline treinado para uso futuro.

---

## 🤖 Parte 2 — Agrupamento: Segmentação de Clientes com KMeans

### 🧠 Cenário
O time de marketing da empresa deseja segmentar os clientes com base em **padrões de comportamento de consumo**, como idade, gastos e escolaridade. O objetivo é identificar grupos homogêneos para campanhas personalizadas, **sem usar o valor da renda**.

### 📌 Tarefa

1. Remova a coluna `renda` do conjunto de dados.
2. Prepare os dados para agrupamento:
   - Trate valores ausentes ou inválidos.
   - Converta variáveis categóricas em numéricas.
   - Monte um vetor de atributos e normalize os dados, se necessário.

3. Aplique o algoritmo de agrupamento `KMeans`:
   - Escolha o número de clusters de forma justificada (por exemplo, 3 a 5).
   - Utilize uma métrica de avaliação de agrupamento para apoiar sua decisão.

4. Adicione uma coluna indicando a qual cluster cada cliente pertence.

5. Analise os resultados:
   - Descreva o perfil típico de pelo menos 3 clusters.
   - Use estatísticas como média de idade, gastos ou proporção por gênero para caracterizar os grupos.

6. Salve o resultado final com os clusters em um arquivo `.parquet`.

---

## ✅ Entregáveis

1. Um notebook `.ipynb` com todo o código e explicações em células Markdown.
2. Um arquivo `.parquet` com os dados dos clientes e a coluna `cluster_id`.
3. Duas respostas analíticas:
   - Qual modelo de regressão você escolheu e por quê?
   - Quantos clusters usou e qual foi sua justificativa para esse número?

---

## ⚠️ Observação Importante
**Envie o notebook com todas as células executadas e resultados visíveis.** Provas entregues com células em branco ou sem evidência de execução serão desconsideradas.

---

## 💡 Dica
Organize seu notebook em seções claras, com títulos, comentários e análises. Seja objetivo nas respostas analíticas e evite simplesmente descrever comandos — interprete os resultados.

Boa sorte! 🚀
