# 🔮 Sales Forecasting — Predicción de Ventas con Machine Learning

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-1.x-orange?logo=scikit-learn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Status-Completado-brightgreen" alt="Status">
</p>

## 📋 Descripción del Proyecto

Proyecto end-to-end de **Machine Learning** enfocado en la **predicción de unidades vendidas** de productos deportivos. Se construye un pipeline completo que abarca desde la carga y exploración de datos hasta el entrenamiento, evaluación y exportación de un modelo de forecasting listo para producción.

El modelo predice las ventas semanales de **24 productos** distribuidos en **4 categorías** (Running, Fitness, Outdoor y Wellness), utilizando datos históricos de ventas propias y precios de la competencia (Amazon, Decathlon, Deporvillage).

---

## 🎯 Objetivo

> Construir un modelo de Machine Learning capaz de predecir con precisión las **unidades vendidas** de productos deportivos, incorporando información temporal, eventos comerciales y precios de la competencia.

---

## 📊 Datos

| Característica | Detalle |
|---|---|
| **Período** | Octubre 2021 — Noviembre 2024 |
| **Registros totales** | 3,552 |
| **Productos únicos** | 24 |
| **Categorías** | Running, Fitness, Outdoor, Wellness |
| **Fuentes** | Ventas internas + Precios de competencia |

### Datasets utilizados

- **`ventas.csv`** — Histórico de ventas con precio base, precio de venta, unidades vendidas e ingresos.
- **`competencia.csv`** — Precios de la competencia (Amazon, Decathlon, Deporvillage) por producto y fecha.

---

## 🛠️ Pipeline de Machine Learning

### 1. 📥 Carga de Datos
- Importación de datasets de ventas y competencia.
- Merge de ambos datasets por `fecha` y `producto_id`.

### 2. 🔍 Análisis Exploratorio (EDA)
- Análisis estadístico descriptivo.
- Distribución de ventas por categoría y producto.
- Detección de patrones temporales y estacionalidad.
- Análisis de correlaciones entre variables.

### 3. 🧪 Feature Engineering (46 features)

| Grupo | Variables | Descripción |
|---|---|---|
| **Temporales** | 13 + 4 cíclicas | Día, mes, trimestre, día de la semana, semana del año, transformaciones sin/cos |
| **Eventos** | 6 | Festivos nacionales (España), Black Friday, Cyber Monday, temporada navideña |
| **Competencia** | 8 | Precio medio/mín/máx competencia, ratio de precio, spread, descuento relativo |
| **Lags y Rolling** | 13 | Lags 1-7 días, medias móviles (3, 7, 14 días), desviación estándar, tendencia |
| **Categóricas** | 3 | Label encoding de producto, categoría y subcategoría |

### 4. 🤖 Modelado
Modelos evaluados con **TimeSeriesSplit** (validación temporal, 5 folds):

- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree
- **Random Forest**
- **Gradient Boosting** ✅ *(Mejor modelo)*

### 5. 📈 Evaluación

| Métrica | Resultado |
|---|---|
| **MAE** | 0.899 unidades |
| **RMSE** | 2.804 unidades |
| **R²** | 0.8315 |
| **MAPE** | 16.89% |

### 6. 🚀 Predicción y Exportación
- Re-entrenamiento del mejor modelo con todos los datos disponibles.
- Generación de predicciones sobre el conjunto de test.
- Exportación de predicciones y modelo serializado (`.joblib`).

---

## 📈 Resultados Destacados

- El **Gradient Boosting** superó consistentemente a los demás modelos en todas las métricas.
- El **R² de 0.83** indica que el modelo captura más del 83% de la variabilidad de las ventas.
- El **MAE < 1 unidad** demuestra una alta precisión en las predicciones diarias por producto.
- Las **features más importantes** incluyen lags recientes, medias móviles y variables de precio relativo frente a la competencia.

---

## 🛠️ Stack Tecnológico

| Tecnología | Uso |
|---|---|
| **Python 3.10** | Lenguaje principal |
| **Pandas** | Manipulación y análisis de datos |
| **NumPy** | Operaciones numéricas |
| **Matplotlib / Seaborn** | Visualización de datos |
| **scikit-learn** | Modelado, preprocesamiento y evaluación |
| **Joblib** | Serialización del modelo |
| **Jupyter Notebook** | Desarrollo interactivo y documentación |

---

## 📂 Estructura del Proyecto

```
forecasting-ventas/
│
├── forecasting_ventas.ipynb     # 📓 Notebook principal con pipeline completo
├── README.md                    # 📄 Documentación del proyecto
├── .gitignore                   # 🚫 Configuración de archivos ignorados
│
└── entrenamiento/               # 📁 Datos y artefactos (no versionados)
    ├── ventas.csv               #    Dataset de ventas históricas
    ├── competencia.csv          #    Dataset de precios de competencia
    ├── predicciones_forecast.csv#    Predicciones generadas
    └── modelo_forecast.joblib   #    Modelo entrenado serializado
```

---

## 🚀 Cómo Ejecutar

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/forecasting-ventas.git
   cd forecasting-ventas
   ```

2. **Instala las dependencias:**
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn joblib
   ```

3. **Coloca los datos** en la carpeta `entrenamiento/`:
   - `ventas.csv`
   - `competencia.csv`

4. **Ejecuta el notebook:**
   ```bash
   jupyter notebook forecasting_ventas.ipynb
   ```

---

## 📌 Próximos Pasos

- [ ] Incorporar **XGBoost** y **LightGBM** para comparar rendimiento.
- [ ] Implementar **hyperparameter tuning** con `Optuna` o `GridSearchCV`.
- [ ] Crear una **API REST** con FastAPI para servir predicciones en tiempo real.
- [ ] Desarrollar un **dashboard interactivo** con Streamlit o Dash.
- [ ] Añadir **datos exógenos** (clima, eventos deportivos, tendencias de Google).

---

## 👤 Autor

**Iván Álvarez**

---

<p align="center">
  <i>Proyecto de portafolio — Machine Learning aplicado al forecasting de ventas en retail deportivo</i>
</p>
