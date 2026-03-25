# 📊 Credit Score Prediction (Machine Learning)

Projeto desenvolvido em Python durante um **intensivão de Análise de Dados e Machine Learning**, com o objetivo de prever o **score de crédito de clientes** com base em informações financeiras e comportamentais.

---

## 🚀 Sobre o projeto

Neste projeto, foi construída uma solução completa de Machine Learning, passando pelas principais etapas:

- Importação e análise de dados
- Tratamento e preparação da base
- Conversão de variáveis categóricas
- Separação entre treino e teste
- Treinamento de modelos
- Avaliação de performance
- Previsão de novos dados

---

## 🧠 Modelos utilizados

Foram utilizados dois algoritmos de classificação:

- Random Forest (Árvore de decisão)
- K-Nearest Neighbors (KNN)

A escolha do modelo foi baseada na comparação de desempenho utilizando a métrica de acurácia.

---

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## 📂 Estrutura do projeto

📁 Projeto
 ┣ 📄 inicial.ipynb
 ┣ 📄 clientes_sample.csv
 ┣ 📄 README.md
 ┗ 📄 .gitignore

---

## ⚙️ Etapas do projeto

### 1. Importação dos dados
Leitura da base de clientes utilizando Pandas.

### 2. Tratamento de dados
Conversão de variáveis categóricas para valores numéricos com `LabelEncoder`:
- profissão
- mix_credito
- comportamento_pagamento

### 3. Definição de variáveis
- **X** → variáveis utilizadas para previsão  
- **y** → variável alvo (`score_credito`)

### 4. Divisão dos dados
Separação em:
- Treino (75%)
- Teste (25%)

### 5. Treinamento dos modelos
Treinamento dos modelos Random Forest e KNN.

### 6. Avaliação
Comparação dos modelos utilizando:

accuracy_score

### 7. Previsão
Aplicação do modelo para prever o score de crédito de novos clientes.

---

## 📈 Exemplo de uso

previsao = modelo_arvore_decisao.predict(novos_clientes)

---

## 📊 Dados

Foi utilizada uma versão reduzida da base de dados (`clientes_sample.csv`) para fins de demonstração.

Os arquivos completos não foram incluídos no repositório devido ao tamanho.

---

## ▶️ Como executar

1. Clone o repositório:

git clone https://github.com/Thalysinho/Projeto-de-Previs-o-com-Machine-Learning.git

2. Instale as dependências:

pip install pandas scikit-learn

3. Execute o projeto:

jupyter notebook

---

## 👨‍💻 Autor

**Thalys Cotta**

- GitHub: https://github.com/Thalysinho  
- LinkedIn: https://www.linkedin.com/in/thalys-cotta/

---

## 📢 Observação

Este projeto foi desenvolvido com fins educacionais durante um intensivão, com foco no aprendizado prático de análise de dados e Machine Learning.
