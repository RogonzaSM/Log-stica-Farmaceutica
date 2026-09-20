# 🚚 Optimización de tiempos de entrega en logística farmacéutica  

## 📖 Introducción  
¿Cómo asegurar que los medicamentos lleguen a tiempo a hospitales y farmacias?  
Este proyecto simula un sistema de pedidos y entregas de medicamentos, aplicando **Machine Learning** para predecir los tiempos de entrega y evaluar costos de transporte. La idea es mostrar cómo los datos pueden ayudar a mejorar la eficiencia en la logística farmacéutica.  

---

## 📌 Planteamiento del problema  
La logística en salud es crítica: un retraso en la entrega puede afectar directamente a pacientes. Sin embargo, factores como distancia, cantidad de productos y urgencia influyen en los tiempos y costos. El reto es encontrar un modelo que permita anticipar los tiempos de entrega y optimizar recursos.  

---

## 🎯 Objetivos  
- **General:** Desarrollar un modelo predictivo para estimar tiempos de entrega en logística farmacéutica.  
- **Específicos:**  
  - Generar un dataset sintético de pedidos y entregas.  
  - Analizar la relación entre distancia, cantidad y urgencia con el tiempo de entrega.  
  - Entrenar y comparar distintos modelos de Machine Learning.  
  - Identificar el modelo más adecuado para escenarios simulados.  

---

## 🧩 Hipótesis  
1. La distancia y la cantidad de productos son los principales factores que determinan el tiempo de entrega.  
2. La urgencia del pedido introduce variabilidad adicional en los tiempos.  
3. Un modelo lineal puede ser suficiente para capturar la relación en escenarios simples, pero modelos más complejos podrían ser necesarios en entornos reales.  

---

## 📊 Metodología  
1. **Generación de datos sintéticos:** pedidos, distancias, cantidades, urgencia, tiempos y costos.  
2. **Exploración de datos:** histogramas y gráficos de dispersión para identificar patrones.  
3. **Preparación de datos:** separación en variables independientes (features) y dependientes (target).  
4. **Modelado:** entrenamiento de cuatro modelos distintos:  
   - Regresión Lineal  
   - Árbol de Decisión  
   - Random Forest  
   - Gradient Boosting  
5. **Evaluación:** métricas MAE, RMSE y R² para comparar desempeño.  

---

## 📓 Resultados  
- **Regresión Lineal** obtuvo el mejor desempeño (R² ≈ 0.47), mostrando que la relación entre distancia/cantidad y tiempo de entrega es suficientemente lineal en este escenario.  
- Modelos más complejos como Random Forest y Gradient Boosting no mejoraron significativamente el resultado en este dataset sintético.  
- La urgencia introdujo variabilidad, pero no fue suficiente para justificar modelos más avanzados en este caso.  

---

## 🚀 Conclusión  
El proyecto demuestra que, en escenarios simulados con variables simples, la **Regresión Lineal** es suficiente para predecir tiempos de entrega.  
Sin embargo, en un entorno real con más factores (clima, tráfico, disponibilidad de vehículos, regulaciones), modelos más complejos como Random Forest o Gradient Boosting podrían capturar mejor la complejidad.  
Este análisis evidencia cómo la analítica de datos puede ser aplicada en logística farmacéutica para mejorar eficiencia y reducir costos.  

---

## 🚀 Tecnologías utilizadas  
- Python (pandas, numpy, seaborn, matplotlib, scikit-learn)  
- Jupyter Notebook (Anaconda)  
- GitHub (portafolio)  

---

## 📌 Cómo usar  
1. Clonar este repositorio.  
2. Abrir el notebook en Jupyter.  
3. Ejecutar las celdas en orden para reproducir el análisis y comparaciones de modelos.  

---

## ✨ Autor  
**Roberto González Espinosa de los Monteros**  
