📦 Optimización Logística Farmacéutica con Data Science.

📑 Planteamiento del problema

La industria farmacéutica enfrenta retos en la distribución de medicamentos: retrasos, altos costos y riesgo de desabasto. Este proyecto busca aplicar data science para predecir tiempos de entrega y optimizar la logística.

🎯 Hipótesis

Si analizamos variables como distancia, cantidad y urgencia de pedidos con modelos de machine learning, podremos predecir tiempos de entrega y costos con mayor precisión, mejorando la eficiencia de la cadena de suministro.

🧪 Metodología
- Generación de datos sintéticos.
- Exploración de datos (EDA).
- Preparación de variables predictoras y objetivo.
- Entrenamiento de modelos (Regresión Lineal, Árbol de Decisión, Random Forest, Gradient Boosting).
- Evaluación con métricas (MAE, RMSE, R²).
- Comparación y conclusiones.
  
📂 Estructura del proyecto

├── data/

│   └── logistica_farmaceutica.csv


├── notebooks/
│   └── proyecto_logistica.ipynb

├── requirements.txt

├── README.md


⚙️ Explicación del código
- Importación de librerías: pandas, numpy, matplotlib, seaborn, scikit-learn.
- Carga de datos: lectura del dataset sintético.
- EDA: histogramas y gráficos de dispersión.
- Preparación: división en train/test.
- Modelado: entrenamiento de 4 algoritmos.
- Evaluación: cálculo de MAE, RMSE y R².
- Comparación: tabla y gráfico de desempeño.

Conclusión: 

La regresión lineal es el modelo más adecuado en este escenario simulado. En entornos reales, con más variables, modelos más complejos podrían capturar mejor la variabilidad.
