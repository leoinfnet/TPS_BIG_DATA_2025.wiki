# 🛸 Avaliação Big Data — Análise de Grafos com GraphFrames

![Capa do Projeto](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/7255b913cf2c7724dbba1cce54e80dbb58e72766/apache_spark/tp1/u3828981747_Rick_Sanchez_and_Morty_depicted_in_a_manga_style__b2ecf412-93c2-4fb1-b403-26168c066648_3.png)

---

## 📜 Introdução

A Cidadela dos Ricks precisa analisar as conexões do multiverso utilizando tecnologias de Big Data.  
Você foi contratado para aplicar algoritmos de grafos em ambientes massivos de dados usando **Apache Spark** e **GraphFrames**.

---

## 🔗 Grafo Principal — Multiverso de Rick and Morty

### Vértices

| ID  | Nome            | Tipo     |
|----|------------------|----------|
| r1 | Rick C-137        | Rick     |
| m1 | Morty C-137       | Morty    |
| r2 | Rick D-99         | Rick     |
| m2 | Morty D-99        | Morty    |
| s1 | Summer C-137      | Summer   |
| b1 | Birdperson        | Aliado   |
| t1 | Tammy             | Inimigo  |
| p1 | Phoenixperson     | Inimigo  |

### Arestas

| De (src) | Para (dst) | Relação     |
|----------|------------|-------------|
| r1       | m1         | protege     |
| r1       | s1         | protege     |
| m1       | s1         | amigo       |
| r2       | m2         | protege     |
| b1       | r1         | amigo       |
| t1       | b1         | traiu       |
| p1       | r1         | inimigo     |
| r1       | r2         | conhece     |
| m1       | m2         | conhece     |
| r2       | t1         | suspeita    |

---

# 🧠 Parte 1 — Análise Inicial do Grafo

### 1. Criação do GraphFrame

Construa os DataFrames de vértices e arestas e monte o GraphFrame representando a rede de conexões.  
Mostre `gf.vertices` e `gf.edges`.

---

### 2. Cálculo de Grau dos Personagens

Utilize `inDegrees` e `outDegrees`:
- Liste grau de entrada e grau de saída
- Identifique o personagem com maior grau de saída

---

### 3. Busca de Padrões Específicos (Motif Finding)

Use `gf.find` para localizar padrões:
- Rick protege um Morty que é amigo de uma Summer.

---

### 4. Personagens Mais Influentes (PageRank)

Execute o PageRank com `resetProbability=0.15`.
- Liste os 3 personagens mais influentes.

---

### 5. Caminho Limitado entre Rick C-137 e Phoenixperson (BFS)

Utilize `bfs` para encontrar um caminho de até 3 passos entre Rick C-137 e Phoenixperson.

---

### 6. Análise de Componentes Conectados

Utilize `connectedComponents`:
- Quantos componentes existem
- Quais personagens pertencem a cada componente

---

### 7. Detecção de Triângulos

Usando `motif finding`, encontre todos os triângulos formados no grafo.

---

### 8. Reflexão Crítica

Como o aumento de novos Mortys impactaria:
- Os graus dos vértices
- A estrutura dos componentes
- O resultado do PageRank

---

# 🚀 Parte 2 — Desafios Avançados no Multiverso

## 🔗 Grafo 2 — Cidadela dos Ricks

### Vértices

| ID  | Nome             |
|-----|------------------|
| r1  | Rick C-137        |
| r2  | Rick D-99         |
| r3  | Rick X-25         |
| m1  | Morty C-137       |
| m2  | Morty D-99        |
| m3  | Morty X-25        |
| p1  | Presidente Morty |

### Arestas

| De (src) | Para (dst) | Relação     |
|----------|------------|-------------|
| r1       | m1         | protege     |
| r2       | m2         | protege     |
| r3       | m3         | protege     |
| m1       | p1         | desconfia   |
| m2       | p1         | desconfia   |
| m3       | p1         | desconfia   |
| p1       | r1         | controla    |
| p1       | r2         | controla    |

---

### 9. Vulnerabilidade dos Ricks (Shortest Paths)

Utilize `shortestPaths`:
- Calcule a menor distância de cada Rick até o Presidente Morty
- Identifique o Rick mais vulnerável

---

## 🔗 Grafo 3 — Dimensão Colapsada

### Vértices

| ID  | Nome          |
|-----|---------------|
| r1  | Rick C-137     |
| e1  | Evil Rick      |
| m1  | Morty C-137    |
| m4  | Evil Morty     |
| t1  | Tammy          |

### Arestas

| De (src) | Para (dst) | Relação     |
|----------|------------|-------------|
| r1       | e1         | suspeita    |
| e1       | m4         | controla    |
| m4       | r1         | manipula    |
| m1       | m4         | inveja      |
| t1       | e1         | aliado      |
| t1       | m4         | espionagem  |

---

### 10. Ciclos de Controle (SCC)

Utilize `stronglyConnectedComponents`:
- Identifique os componentes fortemente conectados
- Analise o ciclo entre Rick C-137, Evil Rick e Evil Morty

---

# 📚 Observações

- Comente seu código.
- Justifique todas as respostas textuais.
- Pode usar a documentação oficial do GraphFrames.

---

# 🚀 Boa sorte!

