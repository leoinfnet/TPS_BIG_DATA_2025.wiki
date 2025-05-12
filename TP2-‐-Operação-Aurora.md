# 🛰️  Operação Aurora: A Sombra sobre Skopje

![Capa](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/main/apache_spark/tp2/city.png)

> *"Estamos lidando com um possível experimento de manipulação ambiental em larga escala. Sua missão é investigar os dados e descobrir a verdade por trás da Operação Aurora."*

---

## 💻 Instruções de Execução

Antes de começar a avaliação, siga os passos abaixo para subir o ambiente de dados.

### ✅ Requisitos:

- Docker instalado ([instruções](https://docs.docker.com/get-docker/))
- Docker Compose (v2 ou superior)
- Python 3 com PySpark (recomendado: Jupyter Notebook)

### ✅ Como subir os serviços com os dados:

   - [📄 docker-compose.yml](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/main/apache_spark/tp2/docker-compose.yml)
   - [🗂️ logs.csv](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/main/apache_spark/tp2/logs.csv)
   - [🗺️ coordenadas.csv](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/main/apache_spark/tp2/coordenadas.csv)

2. No terminal, navegue até a pasta e execute:

    ```bash
    docker-compose up 
    ```

3. Aguarde a inicialização completa. Você terá acesso a:

    - PostgreSQL em `localhost:5432`
    - MongoDB em `localhost:27017`

---

## 📁 Fontes de Dados Utilizadas

- **PostgreSQL**:
  - `sensores(id, cidade, tipo)`
  - `eventos(id, data, hora, cidade, tipo)`
- **MongoDB** (time-series):
  - `meteo(timestamp, cidade, campo_magnetico_microtesla, pressao_hpa)`
- **CSV**:
  - `logs.csv` – dados de transmissão (`data`, `hora`, `cidade`, `volume_transmitido_mb`)
  - `coordenadas.csv` – localização geográfica das cidades

---

## 🎯 Tarefas

### ✅ Parte 1 – Sensores e Eventos

1. Quantos sensores `aurora` existem por cidade?
2. Quais cidades registram mais eventos `jam_signal`?

📊 **Gráfico obrigatório**: histograma de eventos `jam_signal` por hora

---

### ✅ Parte 2 – Volume de Dados (logs.csv)

3. Qual cidade mais transmite dados entre 01h–04h?
4. Qual o volume médio por cidade nesse horário?

📊 **Gráfico obrigatório**: barras com volume médio por cidade

---

### ✅ Parte 3 – Join com coordenadas

5. Una `sensores` com `coordenadas` e gere um mapa com pontos proporcionais à quantidade de sensores `aurora`.

🗺️ **Gráfico obrigatório**: mapa interativo com Plotly + Mapbox

---

### ✅ Parte 4 – Meteorologia (MongoDB)

6. Qual cidade teve o maior pico de campo magnético (> 65 µT)?
7. Existe correlação entre campo magnético alto e presença de sensores `aurora`?

📈 **Gráfico obrigatório**: linha do tempo por cidade (3 cidades com mais sensores)

---

### ✅ Parte 5 – Análise Integrada (ajustada)

8. Com base em **dados agregados por cidade entre 01h e 04h**, analise se há correlação entre:

- Média de `campo_magnetico_microtesla` (MongoDB)
- Média de `volume_transmitido_mb` (logs.csv)
- Frequência de `jam_signal` (eventos)

📈 **Gráfico obrigatório**: scatter plot com `campo magnético` vs `volume`, colorido por cidade

---

## 🧠 PERGUNTA FINAL

> **Você confirma que Skopje está no centro da Operação Aurora?**  
> Justifique com base nas evidências encontradas, relacionando dados, cruzamentos e visualizações.

---

## ✍️ Conclusão Esperada

```markdown
### Conclusão

[ Apresente sua conclusão com clareza, linguagem técnica e com base em dados extraídos das fontes. ]
