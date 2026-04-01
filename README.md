# 🏦 Detecção de Fraudes Bancárias com Machine Learning

## 📌 Visão Geral

Este projeto tem como objetivo detectar transações bancárias fraudulentas utilizando técnicas de Machine Learning. A solução analisa padrões em transações financeiras para identificar comportamentos suspeitos e auxiliar na prevenção de fraudes.

O modelo foi desenvolvido utilizando Python no Google Colab, com foco em classificação supervisionada.

---

## 🚀 Tecnologias Utilizadas

* Python 3.x
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Plotly
* Dataprep (EDA automatizada)
* Google Colab

---

## 📊 Dataset

Este projeto utiliza o dataset **PaySim - Synthetic Financial Dataset for Fraud Detection**.

📥 **Download do dataset:**
https://www.kaggle.com/datasets/ealaxi/paysim1

⚠️ O dataset não está incluído neste repositório devido ao seu tamanho (superior a 400MB).

### 📌 Descrição dos dados

O dataset contém informações sobre transações financeiras simuladas, incluindo:

* Tipo de transação (`type`)
* Valor da transação (`amount`)
* Saldo antes da transação (`oldbalanceOrg`)
* Saldo após a transação (`newbalanceOrig`)
* Indicador de fraude (`isFraud`)

---

## 🔍 Etapas do Projeto

### 1. 📥 Importação e Tratamento de Dados

* Leitura do dataset via CSV
* Tratamento de valores nulos
* Conversão de variáveis categóricas em numéricas

---

### 2. 📊 Análise Exploratória de Dados (EDA)

* Distribuição dos tipos de transação
* Correlação entre variáveis
* Visualizações com Plotly
* Relatório automatizado com Dataprep

---

### 3. ⚙️ Pré-processamento

* Seleção de features relevantes:

  * `type`
  * `amount`
  * `oldbalanceOrg`
  * `newbalanceOrig`
* Separação entre variáveis independentes (X) e dependente (y)
* Divisão em treino e teste (90/10)

---

### 4. 🤖 Modelagem

Modelo utilizado:

* **Decision Tree Classifier**

Treinamento realizado com:

* `train_test_split`
* Ajuste direto sem tuning inicial

---

### 5. 📈 Avaliação do Modelo

Métricas utilizadas:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

---

## 🧪 Testes

O modelo foi testado com entradas simuladas para prever se uma transação é fraudulenta ou não.

Exemplo:

```python
features = np.array([[4, 9000.60, 9000.60, 0.0]])
model.predict(features)
```

---

## ⚠️ Limitações

* Dataset altamente desbalanceado (fraudes são raras)
* SMOTE foi importado, mas não aplicado no treinamento
* Modelo simples (Decision Tree) pode sofrer overfitting
* Falta de validação cruzada

---

## 🔥 Possíveis Melhorias

* Aplicar **SMOTE** para balanceamento
* Testar modelos mais robustos:

  * Random Forest
  * XGBoost
  * Logistic Regression
* Implementar Grid Search / Random Search
* Feature Engineering mais avançado
* Pipeline com `Pipeline` do sklearn
* Deploy como API (FastAPI)

---

## 🧠 Insights

* Tipos de transação como `TRANSFER` e `CASH OUT` tendem a concentrar fraudes
* Variáveis de saldo são altamente relevantes para detecção
* Modelos simples já conseguem capturar padrões importantes

---

## 📦 Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repo.git
```

2. Baixe o dataset no link acima e coloque na pasta:

```
data/
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Execute o notebook no Google Colab ou localmente

---

## 📌 Estrutura do Projeto

```
├── data/
├── notebooks/
│   └── fraude_bancaria.ipynb
├── README.md
└── requirements.txt
```

---

## 👨‍💻 Autor

Lucas Alves Martins

* LinkedIn: https://www.linkedin.com/in/lucas-martins-43aa5419b/
* GitHub Repositórios: https://github.com/Lukealveshow?tab=repositories

---

## ⭐ Objetivo do Projeto

Este projeto faz parte do meu portfólio com foco em:

* Machine Learning aplicado ao mercado financeiro
* Detecção de anomalias
* Modelagem preditiva

---
