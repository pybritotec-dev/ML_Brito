# TIPO DO PROBLEMA → MODELO RECOMENDADO

| Tipo de tarefa                          | O que você quer prever?                    | Modelos que começar            | Modelos mais fortes depois           |
|----------------------------------------|--------------------------------------------|--------------------------------|---------------------------------------|
| CLASSIFICAÇÃO                          | Categoria (sim/não, A/B/C, etc.)           | Logistic Regression             | Random Forest / XGBoost / SVM         |
|                                        |                                            | KNN                            | Redes Neurais (casos complexos)       |
|----------------------------------------|--------------------------------------------|--------------------------------|---------------------------------------|
| REGRESSÃO                              | Número (valor, preço, quantidade)          | Linear Regression              | RandomForestRegressor                 |
|                                        |                                            | KNN Regressor                  | XGBoost / LightGBM                    |
|----------------------------------------|--------------------------------------------|--------------------------------|---------------------------------------|
| CLUSTERIZAÇÃO (sem rótulos)            | Agrupar dados semelhantes                  | K-Means                        | DBSCAN / GMM / Hierarchical          |
|----------------------------------------|--------------------------------------------|--------------------------------|---------------------------------------|
| REDUÇÃO DE DIMENSIONALIDADE            | Diminuir variáveis, simplificar dados      | PCA                            | t-SNE / UMAP                          |
|----------------------------------------|--------------------------------------------|--------------------------------|---------------------------------------|
| DETECÇÃO DE ANOMALIA                   | Encontrar pontos fora do padrão            | Isolation Forest               | One-Class SVM / Autoencoders         |
|----------------------------------------|--------------------------------------------|--------------------------------|---------------------------------------|
| SÉRIES TEMPORAIS                       | Previsão por tempo (dia, mês, ano)         | ARIMA / Prophet                | LSTM / GRU (redes neurais)           |

---

## Fluxograma de Decisão

```
                           ┌──────────────────────────┐
                           │ O que você quer prever?   │
                           └─────────────┬────────────┘
                                         │
                   ┌─────────────────────┼─────────────────────┐
                   │                     │                     │
                   ▼                     ▼                     ▼
           Categoria?            Número contínuo?       Nada para prever?
      (sim/não, classes)            (valores)         (só quer agrupar?)
                   │                     │                     │
                   ▼                     ▼                     ▼
        ┌─────────────────┐     ┌──────────────────┐   ┌──────────────────┐
        │ CLASSIFICAÇÃO   │     │   REGRESSÃO       │   │   AGRUPAMENTO    │
        └───────┬─────────┘     └─────────┬────────┘   └─────────┬────────┘
                │                           │                    │
                ▼                           ▼                    ▼
    Comece com Logistic Reg.      Comece com Linear Reg.      Comece com K-Means
                │                           │                    │
                ▼                           ▼                    ▼
 Teste RF → XGBoost → SVM       Teste RF → XGBoost → LGBM   Teste DBSCAN / GMM
```

---

## Qual é o Tipo do Problema?

```
                                ┌─────────────────────┐
                                │   Tenho rótulos?     │
                                └─────────┬───────────┘
                                          │
                     ┌────────────────────┼────────────────────┐
                     │                    │                     │
                     ▼                    ▼                     ▼
         Sim, quero prever        Sim, mas quero prever     Não tenho rótulos,
         UMA CATEGORIA            UM NÚMERO                  quero agrupar
                     │                    │                     │
                     ▼                    ▼                     ▼
           → CLASSIFICAÇÃO        → REGRESSÃO            → CLUSTERING
                     │                    │                     │
                     ▼                    ▼                     ▼
     Começar com: Logistic            Começar com:             Começar com:
          Regression                Linear Regression             K-Means
                     │                    │                     │
                     ▼                    ▼                     ▼
      Evoluir para: RF, XGB,           Evoluir para:        Evoluir para:
           SVM, NN                    RF, XGB, LightGBM     DBSCAN, GMM
```

---

## Resumo Rápido

- **PREVER CATEGORIA** → Classificação → Logistic → Random Forest → XGBoost  
- **PREVER NÚMERO** → Regressão → Linear → RF → XGBoost  
- **AGRUPAR** → Clustering → K-Means → DBSCAN  
- **REDUZIR** → PCA → t-SNE / UMAP  
- **ANOMALIAS** → Isolation Forest  
- **SÉRIES TEMPORAIS** → ARIMA → Prophet → LSTM
