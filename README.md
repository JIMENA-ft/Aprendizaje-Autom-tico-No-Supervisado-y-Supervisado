🍄 Análisis de Setas: Aprendizaje Automático No Supervisado y Supervisado
https://img.shields.io/badge/Python-3.8%252B-blue
https://img.shields.io/badge/Scikit--learn-1.2%252B-orange
https://img.shields.io/badge/License-MIT-green

📋 Descripción del Proyecto
Este proyecto implementa un análisis completo de machine learning sobre el Mushroom Dataset, combinando técnicas de aprendizaje no supervisado (PCA, K-Means) y supervisado (Random Forest) para clasificar setas como comestibles o venenosas.

Hallazgo principal: ¡Logramos 100% de precisión con solo 10 componentes principales tras aplicar PCA!

🎯 Objetivos
🔍 Objetivos Principales
Análisis exploratorio de datos (EDA) de variables categóricas

Preprocesamiento y limpieza de datos

Reducción de dimensionalidad con PCA

Clustering no supervisado con K-Means

Clasificación supervisada con Random Forest

Comparativa entre métodos supervisados y no supervisados

🗂️ Dataset
Mushroom Dataset - UCI Machine Learning Repository

Instancias: 8,124 hongos

Características: 22 variables categóricas

Variable objetivo: class (e: comestible, p: venenoso)

Balance: 4,208 comestibles (52%) vs 3,916 venenosos (48%)

Variables Principales
cap-shape, cap-surface, cap-color (forma, superficie, color del sombrero)

odor (olor) - característica más predictiva

gill-color, spore-print-color (color de branquias y esporas)

habitat, population (hábitat y población)

📊 Resultados Destacados
🎯 Efectividad de PCA
Componentes	Precisión	Reducción
2	92.7%	98%
5	99.8%	95%
10	100%	90%
20	99.96%	82%
111	100%	0%
📈 Visualizaciones Clave
PCA - Varianza Explicada: 59 componentes para 95% de varianza

Clustering K-Means: ARI de 0.6186 con las clases reales

Matriz de Confusión: Clasificación perfecta con Random Forest

🔍 Hallazgos Importantes
💡 Insights del Análisis
El dataset es linealmente separable - 100% de precisión achievable

El olor es la característica más predictiva para distinguir setas

PCA revela alta redundancia en las características

K-Means descubre estructura natural sin supervisión (ARI 0.62)

🚀 Optimizaciones Descubiertas
Reducción óptima: 111 → 10 características

Punto de rendimientos decrecientes: 10 componentes

Máxima eficiencia: 100% precisión con 90% menos datos

🧪 Métodos Implementados
🔧 Preprocesamiento
Limpieza de valores faltantes (stalk-root eliminada)

One-Hot Encoding (111 variables binarias)

Estandarización con StandardScaler

📉 Reducción de Dimensionalidad
PCA (Análisis de Componentes Principales)

Método del codo para componentes óptimos

Visualización 2D/3D de componentes

🤖 Algoritmos de ML
No supervisado: K-Means Clustering

Supervisado: Random Forest Classifier

Métricas: Precisión, ARI, Matriz de Confusión

📈 Gráficas y Visualizaciones
El proyecto incluye visualizaciones para:

✅ Distribución de variables categóricas

✅ Varianza explicada por componentes PCA

✅ Clustering en espacio 2D reducido

✅ Importancia de características

✅ Matrices de confusión

🎯 Conclusiones
✅ Logros Principales
Clasificación perfecta de setas comestibles vs venenosas

Reducción drástica de dimensionalidad sin pérdida de precisión

Validación de técnicas no supervisadas para descubrir patrones naturales

Pipeline reproducible para análisis de datos categóricos