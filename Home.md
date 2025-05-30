# 🤖 Modelo de Clasificación: Ventas de Sillas de Auto

## 📘 Descripción del Modelo
Para predecir si las ventas de sillas de auto fueron altas o bajas, se implementó un modelo de clasificación utilizando el algoritmo **Random Forest**. Este enfoque permite manejar tanto variables numéricas como categóricas, y es robusto ante datos ruidosos o parcialmente irrelevantes.

La variable objetivo fue `HighSales`, generada a partir de la variable original `Sales`, etiquetando como **1** aquellas observaciones con ventas superiores a 8 mil unidades, y **0** en caso contrario.

## 🔧 Preprocesamiento
- Se unieron dos conjuntos de datos: uno en formato **CSV** (30%) y otro desde una base de datos **SQL** (70%).
- Se eliminaron duplicados para garantizar la calidad de los datos.
- Las variables categóricas se codificaron mediante **LabelEncoder**.
- Las variables numéricas fueron escaladas utilizando **StandardScaler**.

## 📊 Visualizaciones
- **Histograma**: Se analizó la distribución de precios con *Matplotlib*.
- **Gráfico de dispersión**: Se visualizó la relación entre `Price` y `Sales` usando *Bokeh*.
- **Análisis exploratorio automatizado**: Se utilizó *PyWalker* para una visión general rápida de los datos.

## 📈 Entrenamiento y Evaluación
- Los datos se dividieron en **entrenamiento (70%)** y **prueba (30%)**.
- El modelo `RandomForestClassifier` se entrenó con **100 árboles (estimadores)**.
- Se evaluó mediante un **reporte de clasificación** y una **matriz de confusión**.

## ✅ Resultados Obtenidos
El modelo logró una buena capacidad de predicción, evidenciada por los siguientes indicadores:

- **Precisión (accuracy)**: Alta proporción de clasificaciones correctas.
- **Precisión, Recall y F1-score**: Equilibrados para ambas clases (ventas altas y bajas).
- **Matriz de confusión**: Demuestra una baja tasa de falsos positivos y negativos.

## 💾 Guardado del Modelo
Finalmente, el modelo entrenado fue guardado como archivo `carseats_model.pkl` utilizando **pickle**, permitiendo su despliegue posterior en una aplicación web **Flask**.
