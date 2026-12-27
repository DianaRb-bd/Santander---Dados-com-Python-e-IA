# Santander - Dados com Python e IA

💳 Detecção de Fraudes em Cartões de Crédito

Projeto desenvolvido como desafio prático do bootcamp Santander - Dados com Python e IA, em parceria com a DIO (Digital Innovation One).

🎯 Objetivo

Construir e comparar modelos de Machine Learning para identificar transações fraudulentas (Class = 1) em cartões de crédito, lidando com dados altamente desbalanceados e priorizando métricas da classe minoritária (Precision, Recall, F1-Score e PR-AUC).

🛠️ Tecnologias Utilizadas

• Linguagem: Python (Google Colab / Jupyter Notebook)
• Análise e Visualização: Pandas, NumPy, Matplotlib
• Machine Learning e Balanceamento: Scikit-Learn, Imbalanced-Learn (SMOTE, RandomUnderSampler), XGBoost
• Explicabilidade: SHAP

📊 Etapas do Projeto

1. Análise Exploratória: Verificação do volume de dados (284.807 transações), nulos, duplicatas e proporção de fraudes (0,17%).
2. Pré-processamento: Criação da variável Amount_log, remoção de Amount e divisão estratificada entre treino (70%) e teste (30%) antes da padronização (StandardScaler).
3. Balanceamento de Dados: Uso de RandomUnderSampler, SMOTE e ajuste de pesos (class_weight e scale_pos_weight).
4. Modelagem e Otimização: Treinamento de Logistic Regression, Random Forest e XGBoost, com ajuste de hiperparâmetros via GridSearchCV.
5. Avaliação e Explicabilidade: Análise das métricas da classe de fraude, curvas ROC e Precision-Recall, e interpretação das variáveis mais importantes com SHAP.

📁 Estrutura do Repositório

• Projeto_Desafio_Deteccao_Fraudes_Cartão_Crédito.ipynb: Notebook completo com código, análises gráficas e comparação dos modelos.
Desenvolvido por Diana Ribeiro 🚀
