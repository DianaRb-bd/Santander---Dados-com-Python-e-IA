# Santander - Dados com Python e IA

# 💳 Detecção de Fraudes em Cartões de Crédito

Projeto desenvolvido como desafio prático do bootcamp **Santander - Dados com Python e IA**, em parceria com a **DIO (Digital Innovation One)**.

## 🎯 Objetivo
Construir um modelo de Machine Learning capaz de identificar transações fraudulentas em cartões de crédito, lidando com o desafio de dados altamente desbalanceados.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python
* **Ambiente:** Google Colab / Jupyter Notebook
* **Manipulação e Análise de Dados:** Pandas, NumPy
* **Visualização de Dados:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn

## 📊 Etapas do Projeto
1. **Análise Exploratória (EDA):** Inspeção da distribuição das classes (transações normais vs. fraudulentas) e identificação de padrões.
2. **Pré-processamento:** Tratamento de variáveis, normalização/padronização de escala e divisão entre treino e teste.
3. **Balanceamento de Dados:** Aplicação de técnicas para lidar com o desbalanceamento entre transações legítimas e fraudes.
4. **Modelagem e Treinamento:** Treinamento de algoritmos de classificação.
5. **Avaliação de Desempenho:** Análise de métricas adequadas para cenários de fraude, como **Matriz de Confusão**, **Precision**, **Recall** e **F1-Score**.
-------------------------------------------------------------------------------------------------------------------------------------


# 💳 Detecção de Fraudes em Transações de Cartão de Crédito

Projeto prático desenvolvido para o bootcamp **Santander - Dados com Python e IA** em parceria com a **DIO (Digital Innovation One)**.

## 🎯 Objetivo
Construir e comparar modelos de Machine Learning para identificar transações fraudulentas (`Class = 1`) em uma base altamente desbalanceada (apenas **0,1727%** de fraudes em 284.807 registros), priorizando métricas focadas na classe minoritária (**Recall**, **Precision**, **F1-Score** e **PR-AUC**) em vez da acurácia tradicional.

## 🛠️ Tecnologias e Bibliotecas
* **Linguagem:** Python
* **Ambiente:** Google Colab / Jupyter Notebook
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização:** Matplotlib
* **Machine Learning & Balanceamento:** Scikit-Learn, Imbalanced-Learn (`SMOTE`, `RandomUnderSampler`), XGBoost
* **Explicabilidade (XAI):** SHAP

## ⚙️ Metodologia e Pipeline
1. **Exploração dos Dados:** Análise de volume (`284.807` transações e `31` variáveis), valores nulos (`0`), duplicatas (`1.081`) e proporção das classes (`99,83%` legítimas vs. `0,17%` fraudes).
2. **Preparação sem Vazamento de Dados (*Data Leakage*):**
   * Criação da variável `Amount_log` (`np.log1p(Amount)`) e remoção da coluna `Amount` original.
   * Divisão estratificada (`70%` treino / `30%` teste) aplicada **antes** de qualquer etapa de padronização (`StandardScaler`) ou reamostragem.
3. **Modelagem e Tratamento de Desbalanceamento:**
   * **Logistic Regression** (Baseline com `StandardScaler` e testes de limiar em `0.5` e `0.3`)
   * **Logistic Regression + RandomUnderSampler** (via `ImbPipeline`)
   * **Logistic Regression + SMOTE** (via `ImbPipeline`)
   * **Random Forest Classifier** (com `class_weight="balanced"`)
   * **XGBoost Classifier** (com `scale_pos_weight` ajustado pela razão entre classes)
4. **Otimização de Hiperparâmetros:** Ajuste do `XGBClassifier` via `GridSearchCV` (`cv=3`) otimizado para `recall`.
5. **Explicabilidade:** Uso de **SHAP (`TreeExplainer`)** em uma amostra estratificada de 200 transações para identificar as variáveis com maior impacto nas decisões do modelo.

## 📊 Resultados Obtidos (Conjunto de Teste)

| Modelo | Limiar | Precision (1) | Recall (1) | F1-Score (1) | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **XGBoost** | **0.5** | **0.8915** | **0.7770** | **0.8303** | **0.8346** |
| Random Forest (balanced) | 0.5 | 0.8370 | 0.7635 | 0.7986 | 0.7786 |
| Logistic Regression | 0.5 | 0.8598 | 0.6216 | 0.7216 | 0.7095 |
| Logistic Regression | 0.3 | 0.7951 | 0.6554 | 0.7185 | 0.7095 |
| XGBoost Tuned | 0.5 | 0.3443 | 0.8514 | 0.4903 | 0.7863 |
| XGBoost Tuned | 0.3 | 0.1987 | 0.8514 | 0.3223 | 0.7863 |
| LogReg + SMOTE | 0.5 | 0.0620 | 0.8716 | 0.1159 | 0.7061 |
| LogReg + Undersampling | 0.5 | 0.0584 | 0.8784 | 0.1095 | 0.5471 |

### 💡 Principais Conclusões
* **Melhor equilíbrio geral:** O **XGBoost** (limiar `0.5`) alcançou o maior **F1-Score (0.8303)** e **PR-AUC (0.8346)**, mantendo alta precisão (`89,15%`) e boa captura de fraudes (`77,70%`).
* **Trade-off Precision vs. Recall:** Técnicas como **SMOTE**, **Undersampling** e o **XGBoost Tuned** (otimizado para recall) elevaram a detecção de fraudes para **85%–88%**, mas aumentaram significativamente os falsos positivos (queda na precisão).

## 📁 Estrutura do Repositório
* `Projeto_Desafio_Deteccao_Fraudes_Cartão_Crédito.ipynb`: Notebook completo com código, curvas ROC e Precision-Recall, tabela comparativa e gráficos SHAP.

---
Desenvolvido por **Diana Ribeiro** 🚀


## 📁 Estrutura do Repositório
* `Projeto_Desafio_Deteccao_Fraudes_Cartão_Crédito.ipynb`: Notebook completo com todo o código, análises gráficas e resultados do modelo.

---
Desenvolvido por [Diana](https://github.com) 🚀
