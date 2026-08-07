# Previsão de Risco de Diabetes com Machine Learning e SHAP

## 📌 Sobre o Projeto
Sistema que estima a probabilidade de uma pessoa ter diabetes com base em dados clínicos (IMC, idade, hipertensão, colesterol, hábitos de vida) usando dados do BRFSS (CDC).

## 🧠 Modelos Utilizados
Comparamos **dez modelos de famílias matemáticas distintas**, além de uma baseline simples:

| Família matemática | Modelo(s) |
|--------------------|-----------|
| Modelo linear | Regressão Logística |
| Ensemble de árvores (bagging) | Random Forest |
| Ensemble de árvores (extra-aleatório) | Extra Trees |
| Boosting de árvores | Hist Gradient Boosting |
| Probabilística / Bayesiana | Gaussian Naive Bayes |
| Baseada em instâncias / distância | K-Nearest Neighbors (KNN) |
| Redes neurais artificiais | MLP (Multilayer Perceptron) |
| Métodos de kernel / máxima margem | SVM (kernel RBF) |
| Análise discriminante (generativa gaussiana) | LDA (linear) e QDA (quadrática) |

Baseline de referência: regra simples baseada em IMC ≥ 30.

## 🔍 Diferenciais
- **SHAP** para explicar as predições do modelo vencedor
- Comparação com baseline (IMC ≥ 30)
- **Ajuste de hiperparâmetros** de todos os modelos via `GridSearchCV` (validação cruzada em subamostra estratificada, com retreino no conjunto de treino completo)
- **Otimização do limiar de decisão por modelo**: para cada modelo, o limiar que maximiza o F1 é escolhido em um conjunto de validação separado e aplicado ao teste final (sem vazamento), tornando a comparação justa entre modelos com e sem tratamento de desbalanceamento
- Avaliação com Acurácia, Precisão, Recall, F1 e AUC
- Modelo vencedor selecionado automaticamente pelo maior F1-Score

## 📊 Resultados
A **única comparação entre todos os modelos** é a **Tabela Comparativa de Desempenho** (Acurácia, Precisão, Recall, F1-Score, AUC e o limiar otimizado de cada modelo), gerada ao executar o notebook. As métricas são medidas em um **conjunto de teste final isolado**, com o limiar de cada modelo escolhido previamente na validação. A partir dessa tabela, o modelo vencedor é escolhido automaticamente pelo maior F1-Score, e apenas o **vencedor vs baseline** são exibidos nos gráficos (matriz de confusão e curva ROC).

> Os valores exatos e o nome do modelo vencedor devem ser lidos diretamente da Tabela Comparativa de Desempenho após a execução, pois dependem do treino e do ajuste de hiperparâmetros.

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
