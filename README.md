# Previsão de Risco de Diabetes com Machine Learning e SHAP

## 📌 Sobre o Projeto
Sistema que estima a probabilidade de uma pessoa ter diabetes com base em dados clínicos (idade, hipertensão, colesterol, hábitos de vida) usando dados do BRFSS (CDC).

> **Nota metodológica:** o IMC foi removido das features de treinamento dos modelos, permanecendo apenas como variável de decisão da baseline (regra IMC ≥ 30). Isso garante que a comparação entre modelos de Machine Learning e a baseline seja justa, evitando que os modelos "herdem" o mesmo sinal usado pela regra de corte.

## 🧠 Modelos Utilizados
Comparamos **dez modelos de famílias matemáticas distintas**, além de uma baseline simples:

| Família matemática | Modelo(s) |
|--------------------|-----------|
| Modelo linear | Regressão Logística |
| Ensemble de árvores (bagging) | Random Forest |
| Ensemble de árvores (extra-aleatório) | Extra Trees |
| Boosting de árvores | **Hist Gradient Boosting (vencedor)** |
| Probabilística / Bayesiana | Gaussian Naive Bayes |
| Baseada em instâncias / distância | K-Nearest Neighbors (KNN) |
| Redes neurais artificiais | MLP (Multilayer Perceptron) |
| Métodos de kernel / máxima margem | SVM (kernel RBF) |
| Análise discriminante (generativa gaussiana) | LDA (linear) e QDA (quadrática) |

**Modelo vencedor:** Hist Gradient Boosting (F1-Score = 0.46, AUC = 0.82).

Baseline de referência: regra simples baseada em IMC ≥ 30 (AUC = 0.64).

## 🔍 Diferenciais
- **SHAP** para explicar as predições do modelo vencedor
- Comparação com baseline (IMC ≥ 30)
- **Ajuste de hiperparâmetros** de todos os modelos via `GridSearchCV` (validação cruzada em subamostra estratificada, com retreino no conjunto de treino completo)
- **Otimização do limiar de decisão por modelo**: para cada modelo, o limiar que maximiza o F1 é escolhido em um conjunto de validação separado e aplicado ao teste final (sem vazamento), tornando a comparação justa entre modelos com e sem tratamento de desbalanceamento
- Avaliação com Acurácia, Precisão, Recall, F1 e AUC
- Modelo vencedor selecionado automaticamente pelo maior F1-Score

## 📊 Resultados
A **única comparação entre todos os modelos** é a **Tabela Comparativa de Desempenho** (Acurácia, Precisão, Recall, F1-Score, AUC e o limiar otimizado de cada modelo), gerada ao executar o notebook. As métricas são medidas em um **conjunto de teste final isolado**, com o limiar de cada modelo escolhido previamente na validação.

O **Hist Gradient Boosting** foi o modelo vencedor, com F1-Score de **0.46** e AUC de **0.82**, superando claramente a baseline (AUC = 0.64).

### 🔍 Features mais importantes (SHAP)

| Feature | Impacto médio |
|---------|---------------|
| Hipertensão | +0.67 |
| Autoavaliação de saúde | +0.67 |
| Idade | +0.36 |
| Colesterol | +0.32 |
| Sexo | +0.17 |

> O SHAP mostra que fatores clínicos (hipertensão, autoavaliação de saúde, colesterol) são os principais preditores, acima de fatores comportamentais isolados.

### ⚠️ Limitação: Falsos Negativos
O modelo apresenta **2.248 falsos negativos** (42,6% dos diabéticos reais). Em contexto clínico, esse é o erro mais grave — deixar de sinalizar alguém em risco. Trabalhos futuros podem explorar o ajuste do limiar para priorizar recall ou a coleta de dados adicionais (glicemia, histórico familiar).

## 📂 Como Executar
1. Abra o notebook no Google Colab
2. Execute todas as células em ordem
3. Os resultados serão exibidos automaticamente

## ⚠️ Aviso
Este projeto é **educacional e assistivo**. Não substitui diagnóstico médico.

## 👥 Autores
- Arthur Correia Leite
- Mateus Henrique Lima Arruda
- Matheus Costa Chaves

## 📚 Referências
- CDC BRFSS (2015)
- Lundberg, S. M., & Lee, S. I. (2017). SHAP
