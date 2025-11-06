# Store Sales - Time Series Forecasting

## 📊 Problema de Negócio
Previsão de vendas para a cadeia de supermercados Corporación Favorita. O objetivo é prever as vendas de lojas para planejamento de estoque, gestão de recursos e estratégias de vendas.

## 🎯 Objetivo
Desenvolver um modelo de machine learning para prever vendas de lojas com base em dados históricos, feriados e informações de transações.

## 📈 Metodologia

### Processo Analítico
1. **Coleta**: Download do dataset do Kaggle
2. **Limpeza**: Tratamento de missing values, outliers e engenharia de features
3. **Análise Exploratória**: Identificação de padrões, sazonalidades e correlações
4. **Modelagem**: Desenvolvimento de modelos de série temporal
5. **Visualização**: Dashboard interativo com resultados

### Técnicas Utilizadas
- Análise de séries temporais
- Feature engineering
- Modelos de forecasting (ARIMA, Prophet, XGBoost)
- Validação temporal
- Métricas: RMSE, MAE, MAPE

## 🛠️ Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/david-matias/store-sales-forecasting.git
Instale as dependências:

bash
pip install -r requirements.txt
Configure a API do Kaggle (opcional para download automático)

Execute os notebooks na ordem numérica
