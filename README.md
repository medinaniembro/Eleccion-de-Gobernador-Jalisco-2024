# Elección de Gobernador en Jalisco 2024

Estudio sobre el comportamiento y la participación electoral en el estado de Jalisco, México, durante la elección para la gubernatura del año 2024.

## ¿De qué trata este proyecto?
Este repositorio reúne un análisis integral de los resultados electorales de Jalisco en 2024 (`JALISCO_.csv`). A lo largo de 11 cuadernos de trabajo, se explora cómo se comportó la votación, qué relaciones existen entre las variables electorales y qué tan bien distintos modelos estadísticos y de aprendizaje automático logran explicar y predecir la participación ciudadana.

## Estructura del estudio
1. **Diagnóstico (`1. DIAGNÓSTICO.ipynb`):** Revisión inicial, limpieza y estructura de la base de datos electoral.
2. **Regresiones Lineales (`2. REGRESIONES LINEALES.ipynb` y `8. REGRESIONES LINEALES II.ipynb`):** Análisis de relaciones lineales entre variables electorales.
3. **Bases de Datos (`3. SQLITE.ipynb`):** Consultas y manejo de los datos electorales mediante SQLite.
4. **Visualización (`4. VISUALIZACIÓN.ipynb`):** Gráficas exploratorias sobre distribución de votos y participación.
5. **Agrupamiento (`5. AGRUPAMIENTO.ipynb`):** Identificación de grupos o perfiles similares dentro de los datos.
6. **Estadística Descriptiva (`6. FRECUENCIAS Y MEDIDAS.ipynb`):** Cálculo de frecuencias, tendencias centrales y dispersión.
7. **Probabilidad y Muestreo (`7. PROBABILIDAD Y MUESTREO.ipynb`):** Análisis probabilístico y comportamiento de muestras.
8. **Modelado Avanzado y Machine Learning (`9. TÉCNICAS AVANZADAS DE MODELADO.ipynb` y `10. MACHINE LEARNING.ipynb`):** Entrenamiento de modelos predictivos sobre participación electoral.
9. **Validación de Modelos (`11. VALIDACIÓN DE MODELOS Y MÉTRICAS DE...ipynb`):** Evaluación del desempeño real de los modelos y detección de variables con fuga de información (*data leakage*).

## Herramientas utilizadas
* **Python** (Pandas, NumPy, Scikit-learn, Statsmodels, Matplotlib, Seaborn)
* **SQLite**
* **Jupyter Notebook**
