# Previsão de Risco de Diabetes com Machine Learning e SHAP

## 📌 Sobre o Projeto
Sistema que estima a probabilidade de uma pessoa ter diabetes com base em dados clínicos (IMC, idade, hipertensão, colesterol, hábitos de vida) usando dados do BRFSS (CDC).

## 🧠 Modelos Utilizados
- Random Forest
- Regressão Logística
- Extra Trees
- Hist Gradient Boosting

## 🔍 Diferenciais
- **SHAP** para explicar cada predição
- Comparação com baseline (IMC ≥ 30)
- Avaliação com Acurácia, Precisão, Recall, F1 e AUC

## 📊 Resultados
| Modelo | Acurácia | F1 | AUC |
|--------|----------|----|-----|
| Random Forest | 0.81 | 0.46 | 0.82 |
| Regressão Logística | 0.74 | 0.46 | 0.83 |
| Extra Trees | 0.72 | 0.45 | 0.82 |
| Hist Gradient Boosting | 0.72 | 0.45 | 0.83 |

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
