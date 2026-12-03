# Elección de Gobernador en Jalisco 2024

Estudio sobre el comportamiento y la participación electoral en el estado de Jalisco, México, durante la elección para la gubernatura del año 2024.

## ¿De qué trata este proyecto?
Este repositorio reúne el análisis de los resultados y patrones de votación en Jalisco en 2024. El objetivo principal es explorar cómo se distribuyó la participación ciudadana y evaluar modelos predictivos en Python (árboles de decisión) para identificar qué factores ayudan a explicar si una sección o zona tiene alta o baja participación electoral.

## Hallazgos principales
* **El cuidado con los datos contables:** Al entrenar un modelo usando cifras que están directamente ligadas al cálculo del porcentaje de participación (como la lista nominal, las abstenciones y los votos válidos), el modelo obtiene resultados artificialmente altos (~95.5% de acierto) porque prácticamente deduce la fórmula matemática en lugar de aprender patrones de fondo.
* **Evaluación realista:** Al retirar esas variables directas y poner a prueba el modelo con el resto de la información disponible, el acierto baja a un rango más realista (~68%–72%), mostrando el verdadero alcance predictivo de los datos sin atajos.

## Contenido del repositorio
* `notebooks/` — Cuadernos de Jupyter con la limpieza de datos, exploración visual y entrenamiento de los modelos.
* `data/` — Información y referencia sobre los conjuntos de datos electorales utilizados.

## Herramientas utilizadas
* **Python** (Pandas, Scikit-learn, Matplotlib / Seaborn)
* **Jupyter Notebook**
