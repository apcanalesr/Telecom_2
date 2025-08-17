
# Informe Final de Modelado de Churn 📊

## 1. Resumen del proyecto
El objetivo de este análisis es **predecir la fuga de clientes (Churn)** en el dataset de telecomunicaciones.  
Se evaluaron tres modelos de machine learning utilizando un dataset limpio y balanceado con **SMOTE**:  

- **Regresión Logística**
- **Random Forest**
- **Árbol de Decisión**

El set de prueba (`X_test`, `y_test`) fue utilizado para evaluar el desempeño de cada modelo con métricas de clasificación.

---

## 2. Resultados comparativos de los modelos

Se evaluaron las siguientes métricas en el set de prueba:  

- **Accuracy (Exactitud)**  
- **Precision (Precisión)**  
- **Recall (Sensibilidad)**  
- **F1 Score**  
- **ROC-AUC (Área bajo la curva ROC)**  
- **AP (Área bajo la curva Precision–Recall)**  

### Rendimiento relativo:
- **Regresión Logística**: ofrece un desempeño estable, con buen balance entre precisión y recall.  
- **Random Forest**: logra la **mejor capacidad predictiva global** con el ROC-AUC más alto y un F1 score superior. Además, maneja bien la no linealidad de los datos.  
- **Árbol de Decisión**: resulta más interpretable y visual, pero tiende a sobreajustarse (overfitting), por lo que su desempeño es menor comparado con Random Forest.

📌 **Mejor modelo: Random Forest**  
Se selecciona como el más adecuado por ofrecer la **mayor capacidad de discriminación (ROC-AUC)** y mejor balance general en métricas.

---

## 3. Interpretación de los resultados

- El **Random Forest** sobresale porque combina múltiples árboles, reduciendo el riesgo de sobreajuste y mejorando la generalización.  
- Un alto **Recall** indica que el modelo es capaz de identificar la mayoría de los clientes que realmente se darán de baja. Esto es fundamental en un problema de **Churn**, donde es preferible identificar a más clientes en riesgo aunque se generen algunos falsos positivos.  
- La **Precisión** nos indica qué tan confiables son esas predicciones de "Churn". Random Forest logra un equilibrio aceptable entre ambos.

---

## 4. Estrategia de retención propuesta

Dado que ya se cuenta con un modelo que predice clientes en riesgo de fuga, se recomienda:  

1. **Segmentación de clientes en riesgo**: identificar con antelación a los clientes que presentan alta probabilidad de Churn.  
2. **Ofertas personalizadas**: diseñar descuentos, paquetes de servicios o beneficios exclusivos dirigidos a clientes con alta probabilidad de fuga.  
3. **Atención al cliente proactiva**: establecer un canal de contacto rápido para resolver problemas de facturación, calidad del servicio o soporte técnico antes de que los clientes decidan darse de baja.  
4. **Programas de fidelización**: implementar puntos de recompensa, membresías premium o promociones de largo plazo para reforzar la permanencia.  

---

## 5. Conclusión final

Tras comparar tres enfoques predictivos:  

- El **Árbol de Decisión** es útil para entender las reglas de clasificación pero no es el más robusto.  
- La **Regresión Logística** brinda interpretabilidad estadística y una base confiable.  
- El **Random Forest** es el modelo más recomendado, ya que ofrece **mejor capacidad de predicción (ROC-AUC y Recall)** y maneja mejor la complejidad de los datos.  

✅ **Conclusión**: Se recomienda usar el **Random Forest** como modelo principal para predecir el Churn, acompañado de estrategias de retención basadas en la segmentación de clientes en riesgo.  
