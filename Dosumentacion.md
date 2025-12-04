
# 🏠 Proyecto: Predicción de Precios de Viviendas (Housing Price Prediction)

Este proyecto consiste en un sistema de Machine Learning diseñado para **estimar el valor de propiedades residenciales** utilizando información estructural, geográfica y contextual de cada vivienda. El modelo analiza múltiples características para generar una predicción precisa y confiable, ideal para análisis inmobiliarios, dashboards o aplicaciones web.

---

## 🛠️ Especificaciones Técnicas

El sistema está desarrollado en **Python** y combina técnicas de ciencia de datos, aprendizaje automático e interfaces web para entregar predicciones en tiempo real.

### 🔍 Modelo de Machine Learning
- **Algoritmo:** Random Forest Regressor (Bosque Aleatorio)  
- **Librería:** `scikit-learn`  
- **Métricas:**  
  - **MAE** (Mean Absolute Error)  
  - **R² Score**  

---

## 🌐 Interfaces del Sistema

### API REST
Implementada con **FastAPI** (`src/app.py`).  
Permite consumir el modelo a través de endpoints para obtener predicciones en tiempo real.

### Dashboard Interactivo
Construido con **Streamlit** (`dashboard/app.py`).  
Ofrece una interfaz sencilla y visual para cargar datos, graficar variables y generar predicciones sin código.

---

## 🧮 Procesamiento de Datos y Visualización
- **Manejo de datos:** `pandas`, `numpy`  
- **Visualización:** `matplotlib`, `seaborn`  

---

## 🗂️ Diagrama de la Estructura del Proyecto

<img width="900" height="500" alt="Mineria" src="https://github.com/user-attachments/assets/10e997f3-ac7f-464d-8c7a-3d4ce0c1f72b" />

## Explicación

La organización del proyecto está diseñada para mantener el código modular, ordenado y fácil de mantener. Cada carpeta cumple un propósito específico dentro del flujo de trabajo de Machine Learning y la aplicación web.

### 📁 Principales Directorios

- **dashboard/**  
  Contiene la aplicación desarrollada en *Streamlit*, que funciona como interfaz gráfica para visualizar datos y generar predicciones de forma interactiva.

- **data/**  
  Almacena el dataset principal (`Housing.csv`) utilizado para el entrenamiento y las pruebas del modelo.

- **docs_pruebas/**  
  Carpeta destinada a almacenar imágenes, gráficos o archivos de apoyo utilizados en documentación o análisis (por ejemplo, `precio_vs_area.png`).

- **models/**  
  Guarda el modelo entrenado en formato `.pkl`, generado por el script de entrenamiento.

- **notebooks/**  
  Incluye notebooks utilizados para el análisis exploratorio de datos (EDA) y experimentación.

- **src/**  
  Contiene la lógica central del proyecto:
  - `train.py` → Entrena el modelo  
  - `preprocess.py` → Preprocesamiento de datos  
  - `predict.py` → Lógica de predicción  
  - `app.py` → API REST con FastAPI  
  - Otros scripts relacionados al análisis y generación de datos  

- **tests/**  
  Conjunto de pruebas unitarias que validan:
  - API  
  - Predicciones  
  - Preprocesamiento  


---

# 🌲 Algoritmo Utilizado: Random Forest Regressor

El modelo utilizado es un **Random Forest Regressor**, una técnica basada en múltiples árboles de decisión que trabajan en conjunto para mejorar la precisión y la estabilidad de las predicciones.

## ⚙️ Detalles de Implementación

- **Librería:** `sklearn.ensemble.RandomForestRegressor`
- **Parámetros definidos (según `src/train.py`):**
  - `n_estimators = 100`  
    Construye 100 árboles de decisión y promedia sus resultados.
  - `n_jobs = -1`  
    Utiliza todos los núcleos disponibles para acelerar el entrenamiento.
  - `random_state = 42`  
    Asegura que los resultados sean reproducibles.

---

# 💡 Razones para Elegir Random Forest

Aunque el código no especifica directamente el motivo, este algoritmo es una elección común y muy efectiva para predicción de precios debido a:

### 1. Manejo de relaciones no lineales  
Permite modelar combinaciones complejas de variables como superficie, ubicación, número de habitaciones y características adicionales.

### 2. Robustez y reducción de sobreajuste  
Al promediar múltiples árboles, disminuye el riesgo de que el modelo memorice los datos de entrenamiento.

### 3. Buen desempeño con datos mixtos  
Funciona bien con variables numéricas y categóricas (tras aplicar One-Hot Encoding durante el preprocesamiento).

### 4. Alta precisión sin demasiada configuración  
Generalmente ofrece resultados sólidos desde el inicio, como un **R² cercano a 0.85** en las pruebas del proyecto.

