# Previsão de diabetes com dados do BRFSS 2015

## O que é

Comparação de dez modelos de aprendizado de máquina para estimar quem tem diagnóstico de diabetes. Os dados são respostas da pesquisa telefônica BRFSS 2015, do CDC, o centro de controle de doenças dos Estados Unidos.

É um trabalho acadêmico. **Não é uma ferramenta de diagnóstico** e não substitui avaliação médica.

Todo o código e os resultados estão em [diabetes_risk_prediction.ipynb](diabetes_risk_prediction.ipynb).

## Resultado

Medidas no teste final: 38.344 pessoas, das quais 5.551 (14,48%) têm diabetes.

| Modelo | Acurácia | Precisão | Recall | F1 | AUC | Limiar |
|---|---|---|---|---|---|---|
| Hist Gradient Boosting | 0,80 | 0,37 | 0,60 | 0,46 | 0,82 | 0,65 |
| Regressão Logística | 0,78 | 0,35 | 0,64 | 0,46 | 0,81 | 0,59 |
| MLP (rede neural) | 0,79 | 0,37 | 0,60 | 0,46 | 0,81 | 0,25 |
| Random Forest | 0,79 | 0,36 | 0,59 | 0,45 | 0,81 | 0,57 |
| Extra Trees | 0,79 | 0,36 | 0,60 | 0,45 | 0,81 | 0,60 |
| SVM (RBF) | 0,77 | 0,35 | 0,62 | 0,44 | 0,79 | 0,23 |
| LDA | 0,77 | 0,34 | 0,62 | 0,44 | 0,80 | 0,21 |
| QDA | 0,75 | 0,33 | 0,67 | 0,44 | 0,78 | 0,23 |
| Naive Bayes | 0,75 | 0,33 | 0,66 | 0,44 | 0,79 | 0,22 |
| KNN | 0,76 | 0,31 | 0,52 | 0,39 | 0,70 | 0,22 |
| Regra IMC >= 30, sem aprendizado | 0,70 | 0,25 | 0,55 | 0,35 | 0,64 | não se aplica |

Com duas casas decimais, Hist Gradient Boosting, Regressão Logística e MLP empatam em F1 (0,46). A diferença de AUC também é pequena: 0,82 para o primeiro e 0,81 para os outros dois. A Regressão Logística é a mais simples dos três.

O notebook escolheu o Hist Gradient Boosting porque ele tem o maior F1 sem arredondar.

## Como ler

Os números abaixo são do Hist Gradient Boosting:

- **Precisão 0,37:** cerca de 63 em cada 100 alertas são falsos, ou seja, apontam alguém que não tem diagnóstico de diabetes.
- **Recall 0,60:** cerca de 40,5% das pessoas com diabetes não são sinalizadas (2.248 de 5.551).
- **Acurácia 0,80:** engana se vista sozinha. Como 85,52% das pessoas do teste não têm diabetes, responder sempre "não tem" acertaria mais, sem encontrar ninguém.

## Método

1. **Divisão dos dados:** 178.938 linhas para treino, 38.344 para validação e 38.344 para o teste final, com a mesma proporção de diabetes em cada parte.
2. **Hiperparâmetros:** a busca usou validação cruzada em 25.000 linhas do treino. Depois, cada modelo foi treinado com o treino completo.
3. **SVM, a exceção:** a busca e o treino usaram só 12.000 linhas, porque esse modelo fica lento demais com muitos dados.
4. **Limiar:** é a pontuação a partir da qual o modelo sinaliza diabetes. O de cada modelo foi escolhido na validação, pelo maior F1, e só então aplicado ao teste final.

Os modelos usam 15 variáveis: hipertensão, colesterol alto, doença cardíaca, autoavaliação de saúde, dificuldade de locomoção, idade, sexo, escolaridade, renda, plano de saúde, tabagismo, atividade física, consumo de frutas, consumo de vegetais e consumo excessivo de álcool.

## Por que o IMC ficou fora dos modelos

A regra de comparação usa só o IMC (>= 30). O IMC foi retirado dos modelos para que eles não usassem a mesma informação da regra.

Essa escolha pode limitar o desempenho dos modelos, já que eles deixam de usar um dado disponível. A versão com IMC não está comparada aqui, então não sabemos o tamanho dessa diferença.

## O que pesa no modelo (SHAP)

As cinco variáveis com maior peso no Hist Gradient Boosting:

| Variável | Impacto médio (valor absoluto) |
|---|---|
| Hipertensão | 0,67 |
| Autoavaliação de saúde | 0,67 |
| Idade | 0,36 |
| Colesterol | 0,32 |
| Sexo | 0,17 |

O cálculo usou 200 linhas do teste final. Ele mostra o que pesa na resposta do modelo, não o que causa diabetes.

## Limitações

- Os dados são autorrelatados: dependem do que cada pessoa respondeu por telefone.
- A limpeza removeu 173.734 das 429.360 linhas (cerca de 40%) por falta de alguma resposta válida. Isso pode enviesar a amostra.
- Pré-diabetes e diabetes gestacional foram descartados.
- Os dados são de 2015 e dos Estados Unidos. O resultado pode não valer para outros anos ou países.
- Não há análise por grupo, como sexo, idade ou renda. O modelo pode errar mais em alguns deles.
- Não há intervalo de confiança, então diferenças pequenas entre modelos podem ser acaso.
- O modelo destacado foi escolhido pelo F1 do próprio teste final, e não da validação. Isso pode favorecer um pouco o resultado dele.

## Como executar

1. Abra o [notebook no Google Colab](https://colab.research.google.com/github/iMathCC/diabetes_risk_prediction/blob/main/diabetes_risk_prediction.ipynb).
2. Execute as células em ordem. A primeira parte baixa os dados do Kaggle, cerca de 414 MB.

As versões das bibliotecas não foram fixadas. Uma execução nova pode dar números um pouco diferentes ou exigir ajustes no código.

## Autores

- Arthur Correia Leite
- Mateus Henrique Lima Arruda
- Matheus Costa Chaves

Trabalho em grupo: os três autores contribuíram em todas as etapas.

## Referências

- CDC. [2015 BRFSS Survey Data and Documentation](https://www.cdc.gov/brfss/annual_data/annual_2015.html).
- Kaggle. [Behavioral Risk Factor Surveillance System](https://www.kaggle.com/datasets/cdc/behavioral-risk-factor-surveillance-system), a cópia dos dados usada no notebook.
- Lundberg, S. M.; Lee, S.-I. (2017). [A Unified Approach to Interpreting Model Predictions](https://arxiv.org/abs/1705.07874), o artigo do SHAP.
