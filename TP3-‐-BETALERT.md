# 🎯 Prova Prática – Apache Spark e Detecção de Fraudes em Apostas
![Sala de Operações](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/main/apache_spark/tp3/img1.png?raw=true)
Bem-vindo(a) à sua missão investigativa.

Nos bastidores de grandes partidas esportivas, existe um universo oculto de movimentações suspeitas que nem sempre aparecem nos holofotes. Seu papel é analisar transações e apostas em tempo real para detectar padrões irregulares, perfis de apostadores fora do comum e atividades automatizadas.

Você terá à disposição:

- Dados de apostas em um banco PostgreSQL  
- Transações financeiras com timestamps precisos  
- Um arquivo secreto de apostadores hospedado num servidor obscuro (S3/MinIO)  
- E claro, um stream em tempo real de apostas que *não para nunca*

---

💡 **Dica confidencial**:

Durante as análises, observe com atenção os apostadores **U27** e **U7**. Há rumores de que um deles repete padrões que lembram certas partidas da Premier League... outros dizem que um atacante veloz, conhecido por mudar de direção em alta frequência, também tem movimentações financeiras curiosas.

> "*Tudo começou quando um meia carioca decidiu 'tocar de lado' com frequência...*"  
> "*...e um ponta-esquerda passou a correr mais fora do campo do que dentro dele.*"

Boa sorte, detetive.
![Jogadores Misteriosos](https://github.com/leoinfnet/TPS_BIG_DATA_2025/blob/main/apache_spark/tp3/img2.png?raw=true)

---

## 📂 Parte 1 – Análise Estática (Spark SQL + PostgreSQL + S3)

1. Realize a leitura da tabela `apostas` do PostgreSQL e transforme a coluna `timestamp` corretamente.  
2. Realize a leitura da tabela `transacoes_financeiras` e normalize o nome da coluna de valor.  
3. Faça o join entre `apostas` e o arquivo `apostadores.csv` do S3 para incluir o país e dados extras.  

---

## 🔍 Parte 2 – Detecção de Padrões

4. Identifique apostas-relâmpago, ou seja, apostas feitas até **10 segundos** após depósitos.  
5. Exiba apostas-relâmpago com valor **acima de R$500**.  
6. Exiba apostas-relâmpago com valor **acima de R$10.000**.  
7. Detecte jogadores que realizaram **10 ou mais apostas em um mesmo jogo**.  
8. Exiba o **total e a média de valores apostados por país**.  

---

## 📡 Parte 3 – Streaming em Tempo Real (Kafka + Spark Structured Streaming)

9. Consuma o tópico Kafka `stream_apostas` e transforme os dados conforme o schema.  
10. Enriqueça o stream com os dados de apostadores do S3.  
11. Crie uma coluna booleana `suspeita` para apostas com valor > R$12.000 e odd > 15.  
12. A cada batch de 1 minuto, acumule:
    - Média de valor por país  
    - Contagem de apostas suspeitas por país  
    - Volume total de apostas  
    - Contagem de apostas suspeitas por apostador  
13. Após += 15 minutos, exiba o consolidado de todos os dados acumulados.  

---

🧾 Certifique-se de justificar as decisões e mostrar as queries ou expressões utilizadas em cada passo. Seu trabalho será avaliado pela clareza na análise e pela capacidade de conectar os pontos.

Boa sorte.

# 🎯 Prova Prática – Apache Spark e Detecção de Fraudes em Apostas

Bem-vindo(a) à sua missão investigativa.

Nos bastidores de grandes partidas esportivas, existe um universo oculto de movimentações suspeitas que nem sempre aparecem nos holofotes. Seu papel é analisar transações e apostas em tempo real para detectar padrões irregulares, perfis de apostadores fora do comum e atividades automatizadas.

Você terá à disposição:

- Dados de apostas em um banco PostgreSQL  
- Transações financeiras com timestamps precisos  
- Um arquivo secreto de apostadores hospedado num servidor obscuro (S3/MinIO)  
- E claro, um stream em tempo real de apostas que *não para nunca*

---

💡 **Dica confidencial**:

Durante as análises, observe com atenção os apostadores **U27** e **U7**. Há rumores de que um deles repete padrões que lembram certas partidas da Premier League... outros dizem que um atacante veloz, conhecido por mudar de direção em alta frequência, também tem movimentações financeiras curiosas.

> "*Tudo começou quando muitas pessoas de uma ilha fizeram apostas suspeitas*"  
> "*...e um ponta-esquerda passou a correr mais fora do campo do que dentro dele.*"

Boa sorte, detetive.

---

## 📂 Parte 1 – Análise Estática (Spark SQL + PostgreSQL + S3)

1. Realize a leitura da tabela `apostas` do PostgreSQL e transforme a coluna `timestamp` corretamente.  
2. Realize a leitura da tabela `transacoes_financeiras` e normalize o nome da coluna de valor.  
3. Faça o join entre `apostas` e o arquivo `apostadores.csv` do S3 para incluir o país e dados extras.  

---

## 🔍 Parte 2 – Detecção de Padrões

4. Identifique apostas-relâmpago, ou seja, apostas feitas até **10 segundos** após depósitos.  
5. Exiba apostas-relâmpago com valor **acima de R$500**.  
6. Exiba apostas-relâmpago com valor **acima de R$10.000**.  
7. Detecte jogadores que realizaram **10 ou mais apostas em um mesmo jogo**.  
8. Exiba o **total e a média de valores apostados por país**.  

---

## 📡 Parte 3 – Streaming em Tempo Real (Kafka + Spark Structured Streaming)
> ⚠️ **Alerta:** Você só precisa inicializar o streaming para realizar a Parte 3.



9. Consuma o tópico Kafka `stream_apostas` e transforme os dados conforme o schema.  
10. Enriqueça o stream com os dados de apostadores do S3.  
11. Crie uma coluna booleana `suspeita` para apostas com valor > R$12.000 e odd > 15.  
12. A cada batch de 1 minuto, acumule:
    - Média de valor por país  
    - Contagem de apostas suspeitas por país  
    - Volume total de apostas  
    - Contagem de apostas suspeitas por apostador  
13. Após 5 minutos, exiba o consolidado de todos os dados acumulados.  

---

🧾 Certifique-se de justificar as decisões e mostrar as queries ou expressões utilizadas em cada passo. Seu trabalho será avaliado pela clareza na análise e pela capacidade de conectar os pontos.

Boa sorte.
---

## 📦 Como Executar o Ambiente (Docker Compose)

1. Certifique-se de ter o **Docker** e o **Docker Compose v2+** instalados.
2. Baixe a pasta compose [https://github.com/leoinfnet/TPS_BIG_DATA_2025/tree/main/apache_spark/tp3]
3. No terminal, dentro da pasta do projeto, execute:

   ```bash
   docker compose up --build
4. Aguarde alguns minutos até toda infraestrutura estar pronta.
5. Para começar a emitir o streaming utilize o seguinte comando:
  
   ```bash
   docker run --network=rede_kafka --rm -e SCRIPT=producer_threaded.py leogloriainfnet/aposta-producer:adm

Obs: se vc utiliza mac com arquitetura M1,M2 ou M3 use :

    docker run --network=rede_kafka --rm -e SCRIPT=producer_threaded.py leogloriainfnet/aposta-producer:adm

Se seu pc não possuir muito recurso, utlize a opcao:
        
    docker run --network=rede_kafka --rm leogloriainfnet/aposta-producer:mac

Ele rodará uma versão do script sem multithread.


## 📛 Credenciais de Acesso

Durante a prova, você pode precisar acessar bancos de dados, serviços de mensageria e armazenamento de arquivos. Use as credenciais abaixo conforme o serviço:

---

### 🐘 PostgreSQL

- **Host:** `localhost:5432`
- **Banco:** `betalert`
- **Usuário:** `admin`
- **Senha:** `admin`

---

### 🧱 Kafka (via Kafka UI)

- **Kafka UI:** [http://localhost:8080](http://localhost:8080)
- **Cluster Name:** `cluster-local`
- **Brokers:**
  - `kafka1:9092`
  - `kafka2:9093`
- **Zookeeper:** `zookeeper:2181`
- **Tópico criado automaticamente:** `stream_apostas`

> A criação do tópico é feita pelo serviço `kafka-init-topics`.

---

### 🪣 MinIO (S3 local)

- **Console:** [http://localhost:9001](http://localhost:9001)
- **Endpoint S3:** `http://localhost:9000`
- **Usuário (access key):** `admin`
- **Senha (secret key):** `admin123`
- **Bucket criado automaticamente:** `betalogs`

> Arquivos CSV são automaticamente copiados para o bucket pelo serviço `create-minio-bucket`.

---

Se desejar, essas variáveis podem ser reconfiguradas nos arquivos `docker-compose.yml`, `.env` ou diretamente no código do notebook.

⚠️ **Importante:** Não compartilhe essas credenciais fora do ambiente de avaliação.
  