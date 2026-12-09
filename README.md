# Quantitative Financial Risk Analysis and Volatility Forecasting

Комплексный аналитический подход к исследованию финансовых временных рядов, количественной оценке рыночных рисков, оптимизации инвестиционных портфелей и прогнозированию волатильности с применением методов Deep Learning.

### Реализованные методы

- **Data Acquisition & Processing:** получение биржевых данных через REST API, предобработка временных рядов, расчёт доходностей и формирование признакового пространства.
- **Financial Risk Analysis:** оценка исторической волатильности, Downside Deviation, Maximum Drawdown, VaR, CVaR, коэффициентов Sharpe, Sortino и Calmar.
- **Statistical Analysis:** исследование распределений доходностей, оценка асимметрии и эксцесса, тестирование нормальности с помощью Jarque–Bera, корреляционный анализ.
- **Extreme Value Theory:** моделирование хвостовых рисков методом Peaks Over Threshold с использованием Generalized Pareto Distribution, оценка EVT VaR и CVaR.
- **Financial Econometrics:** построение OLS-факторной модели относительно индекса IMOEX, оценка Alpha, Beta, R² и остаточной волатильности.
- **Portfolio Optimization:** построение портфелей Equal Weight, Minimum Variance и Risk Parity, численная оптимизация с помощью SLSQP, анализ вкладов активов в совокупный риск.
- **Time Series Analysis:** исследование автокорреляции, кластеризации волатильности и долгосрочной зависимости с использованием R/S-анализа и показателя Херста.
- **Deep Learning:** разработка многомерной регрессионной нейросети на PyTorch для прогнозирования реализованной волатильности шести активов на горизонте 20 торговых дней. Реализованы Feature Engineering, хронологическое разделение выборки, стандартизация признаков, обучение с Early Stopping и оценка качества по MSE и MAE.

### Технологии

Python, Pandas, NumPy, SciPy, Statsmodels, Scikit-learn, PyTorch, Matplotlib, MOEX ISS API.


