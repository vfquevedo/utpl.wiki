# 🛠️ 4. Descripción de los pasos realizados en el proyecto

1. **Carga de datos**:
   - Se descargaron los archivos `Carseats_30percent.csv` y `Carseats_70percent.sql` desde GitHub.
   - Se unieron los datos usando `pandas` y `sqlite3`.

2. **Preprocesamiento**:
   - Se eliminaron duplicados.
   - Se creó la variable binaria `HighSales` como objetivo.
   - Las variables categóricas fueron codificadas con `LabelEncoder`.
   - Los datos numéricos fueron escalados usando `StandardScaler`.

3. **División del dataset**:
   - 70% para entrenamiento y 30% para prueba.

4. **Entrenamiento del modelo**:
   - Se usó un `RandomForestClassifier` con 100 árboles y una semilla de reproducibilidad.

5. **Evaluación del modelo**:
   - Se generó un `classification_report` y una `confusion_matrix` para evaluar el rendimiento.

6. **Serialización**:
   - El modelo fue guardado como archivo `carseats_model.pkl` usando `pickle`.