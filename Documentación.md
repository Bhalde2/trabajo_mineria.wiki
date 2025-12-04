## Propósito del proyecto

El propósito de este proyecto es desarrollar un sistema capaz de **predecir el precio estimado de viviendas** utilizando información estructural y de ubicación.  
Mediante técnicas de *Machine Learning* y herramientas modernas de desarrollo, el sistema permite generar estimaciones rápidas y confiables que pueden ser consumidas tanto por una **API REST** como por un **dashboard interactivo**.

Este proyecto busca facilitar el análisis del mercado inmobiliario y servir como base para futuras mejoras, integraciones o implementaciones más avanzadas.

---

## Objetivos Específicos

1. **Entrenar un modelo de Machine Learning robusto**  
   Construir un modelo basado en *Random Forest Regressor* para estimar precios de viviendas con un buen desempeño, evaluado mediante métricas como **MAE** y **R²**.

2. **Desarrollar una API REST con FastAPI**  
   Ofrecer un servicio que permita realizar predicciones en tiempo real mediante solicitudes HTTP, habilitando la integración con sistemas externos o aplicaciones web.

3. **Crear un dashboard interactivo con Streamlit**  
   Proporcionar una interfaz fácil de usar para cargar datos, visualizar gráficos y obtener predicciones sin necesidad de conocimientos avanzados en programación.

4. **Aplicar pruebas unitarias para asegurar calidad**  
   Validar el funcionamiento de las funciones clave: preprocesamiento, predicción y endpoints de la API.

5. **Mantener una arquitectura modular y escalable**  
   Organizar el proyecto en carpetas y módulos que faciliten el mantenimiento, la extensión futura y la colaboración.

---

## Impacto Esperado

- **Mejora en la estimación del valor de propiedades**, apoyando decisiones de compra, venta o inversión inmobiliaria.  
- **Acceso simplificado a predicciones**, gracias a la API y al dashboard, permitiendo su uso por usuarios técnicos y no técnicos.  
- **Base sólida para futuros desarrollos**, como modelos más avanzados, integración con sistemas de gestión o aplicaciones web.  
- **Fortalecimiento de habilidades técnicas**, especialmente en Machine Learning, análisis de datos y desarrollo backend/frontend.

---

## Descripción del Proyecto

El proyecto **Housing Price Prediction** es una aplicación que utiliza técnicas de *Machine Learning* para **estimar el precio de una vivienda** a partir de sus características principales, como superficie, número de habitaciones y ubicación.  
El sistema combina tres componentes clave:

1. **Modelo de Machine Learning (Random Forest Regressor)** para realizar las predicciones.
2. **API REST con FastAPI**, que permite consultar el precio de una vivienda desde cualquier aplicación externa.
3. **Dashboard interactivo en Streamlit**, donde el usuario puede visualizar datos, explorar el dataset y generar predicciones sin necesidad de programar.

Este proyecto está pensado como una herramienta educativa y práctica que demuestra cómo construir un flujo completo de *Machine Learning*: desde la preparación de datos, el entrenamiento del modelo, su despliegue y el consumo de predicciones.

---

## Solución Propuesta

La solución se diseñó de manera modular y escalable, y se compone de los siguientes elementos:

### 1. **Preprocesamiento de Datos**
- Se utiliza `pandas` y `numpy` para la limpieza y preparación del dataset.
- Las variables categóricas se convierten a formato numérico mediante **One-Hot Encoding**.
- Se genera un dataset final listo para ser usado por el modelo.

### 2. **Entrenamiento del Modelo**
- Se implementa un **Random Forest Regressor** usando `scikit-learn`.
- Parámetros principales:
  - `n_estimators=100`  
  - `n_jobs=-1`  
  - `random_state=42`  
- Se evalúa el rendimiento usando **MAE** y **R²**, logrando un desempeño sólido sin necesidad de hiperparámetros complejos.
- El modelo entrenado se guarda como `model.pkl` usando `joblib`.

### 3. **API REST con FastAPI**
- Permite realizar predicciones enviando los datos de una vivienda mediante una solicitud HTTP.
- Carga automáticamente el modelo entrenado.
- Responde con el precio estimado en formato JSON.
- Listo para integrarse con cualquier frontend, sistema externo o aplicación móvil.

### 4. **Dashboard Interactivo en Streamlit**
- Interfaz amigable para usuarios no técnicos.
- Permite:
  - Cargar datos del dataset.
  - Visualizar gráficos exploratorios.
  - Probar el modelo ingresando las características de una vivienda.
- Todo se ejecuta localmente sin necesidad de comandos complejos.

### 5. **Pruebas Automatizadas**
- Incluye tests unitarios para:
  - Funciones de preprocesamiento.
  - Lógica de predicción.
  - Endpoints de la API.

### 6. **Arquitectura Limpia y Escalable**
- Código organizado por módulos (`src/`, `dashboard/`, `tests/`, `models/`, `data/`).
- Facilita mantenimiento, depuración y ampliación futura.

---

## 📝 Descripción del Proyecto

El proyecto **Housing Price Prediction** es una aplicación que utiliza técnicas de *Machine Learning* para **estimar el precio de una vivienda** a partir de sus características principales, como superficie, número de habitaciones y ubicación.  
El sistema combina tres componentes clave:

1. **Modelo de Machine Learning (Random Forest Regressor)** para realizar las predicciones.
2. **API REST con FastAPI**, que permite consultar el precio de una vivienda desde cualquier aplicación externa.
3. **Dashboard interactivo en Streamlit**, donde el usuario puede visualizar datos, explorar el dataset y generar predicciones sin necesidad de programar.

Este proyecto está pensado como una herramienta educativa y práctica que demuestra cómo construir un flujo completo de *Machine Learning*: desde la preparación de datos, el entrenamiento del modelo, su despliegue y el consumo de predicciones.

---

## Solución Propuesta

La solución se diseñó de manera modular y escalable, y se compone de los siguientes elementos:

### 1. **Preprocesamiento de Datos**
- Se utiliza `pandas` y `numpy` para la limpieza y preparación del dataset.
- Las variables categóricas se convierten a formato numérico mediante **One-Hot Encoding**.
- Se genera un dataset final listo para ser usado por el modelo.

### 2. **Entrenamiento del Modelo**
- Se implementa un **Random Forest Regressor** usando `scikit-learn`.
- Parámetros principales:
  - `n_estimators=100`  
  - `n_jobs=-1`  
  - `random_state=42`  
- Se evalúa el rendimiento usando **MAE** y **R²**, logrando un desempeño sólido sin necesidad de hiperparámetros complejos.
- El modelo entrenado se guarda como `model.pkl` usando `joblib`.

### 3. **API REST con FastAPI**
- Permite realizar predicciones enviando los datos de una vivienda mediante una solicitud HTTP.
- Carga automáticamente el modelo entrenado.
- Responde con el precio estimado en formato JSON.
- Listo para integrarse con cualquier frontend, sistema externo o aplicación móvil.

### 4. **Dashboard Interactivo en Streamlit**
- Interfaz amigable para usuarios no técnicos.
- Permite:
  - Cargar datos del dataset.
  - Visualizar gráficos exploratorios.
  - Probar el modelo ingresando las características de una vivienda.
- Todo se ejecuta localmente sin necesidad de comandos complejos.

### 5. **Pruebas Automatizadas**
- Incluye tests unitarios para:
  - Funciones de preprocesamiento.
  - Lógica de predicción.
  - Endpoints de la API.

### 6. **Arquitectura Limpia y Escalable**
- Código organizado por módulos (`src/`, `dashboard/`, `tests/`, `models/`, `data/`).
- Facilita mantenimiento, depuración y ampliación futura.

---