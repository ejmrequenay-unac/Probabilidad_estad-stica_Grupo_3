# Estimación del rendimiento de cultivos agrícolas

**Proyecto académico | Tema 7 · Grupo 3**

## Descripción y objetivo

Este estudio analiza y estima el rendimiento agrícola (toneladas por hectárea) a partir de la precipitación, la temperatura, el uso de pesticidas, el año y el tipo de cultivo. Compara modelos estadísticos y de aprendizaje automático para evaluar su capacidad de generalización temporal y geográfica.

## Dataset

El análisis utiliza el archivo original `dataset_preparado_tema7.csv`, que integra las variables disponibles por país, cultivo y año. La fuente indicada en la consigna es [Crop Yield Prediction Dataset — Kaggle](https://www.kaggle.com/datasets/patelris/crop-yield-prediction-dataset), atribuido a registros de la FAO; la procedencia exacta y la licencia del consolidado no están verificadas.

| Característica | Resultado |
|---|---:|
| Observaciones | 15 794 |
| Columnas originales | 18 |
| Países | 119 |
| Cultivos | 10 |
| Periodo | 1990–2013 (sin 2003) |
| Valores nulos | 0 |
| Duplicados de fila y de clave | 0 |
| Atípicos IQR por cultivo | 476 (3,01 %) |

Se evaluaron los siete criterios de calidad: precisión, completitud, validez, consistencia, unicidad, relevancia y puntualidad, con las limitaciones propias de una base histórica. No se imputaron datos ni se eliminaron los atípicos; se conservaron las observaciones originales.

## Metodología

1. **Preparación:** auditoría de calidad, conversión de hg/ha a t/ha, transformación logarítmica de pesticidas `ln(1 + P)` y codificación de cultivos.
2. **EDA:** estadísticos descriptivos, histogramas, boxplots, dispersión, evolución temporal y correlaciones de Pearson y Spearman.
3. **Inferencia:** Kruskal–Wallis exploratorio, Wilcoxon y prueba de signos; intervalos de confianza al 95 % mediante Bootstrap agrupado por país.
4. **Modelado:** referencia por cultivo, regresiones lineales simple y múltiple, y Random Forest. Evaluación mediante R², RMSE, colinealidad (VIF) y diagnóstico de residuos.
5. **Validación:** separación temporal (entrenamiento 1990–2009; prueba 2010–2013) y geográfica (95 países de entrenamiento; 24 países de prueba).

**Herramientas:** Python, Google Colab, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn y Plotly.

## Resultados principales

| Modelo | R² temporal | RMSE temporal (t/ha) | R² geográfico | RMSE geográfico (t/ha) |
|---|---:|---:|---:|---:|
| Media por cultivo | 0,533 | 5,826 | 0,569 | 5,379 |
| Regresión simple | −0,008 | 8,561 | 0,026 | 8,089 |
| Regresión múltiple original | 0,579 | 5,533 | 0,149 | 7,561 |
| Regresión múltiple log1p | 0,603 | 5,375 | **0,640** | **4,918** |
| Random Forest | **0,876** | **3,006** | 0,511 | 5,730 |

El rendimiento medio fue de **6,93 t/ha** y la mediana de **3,94 t/ha**. Se observaron asociaciones individuales débiles entre el rendimiento y las variables climáticas y de pesticidas. Random Forest obtuvo el mejor desempeño temporal, mientras que la regresión múltiple log1p presentó el mejor desempeño geográfico.

El modelo más adecuado depende del escenario de validación; los resultados no demuestran causalidad ni garantizan predicciones en otras poblaciones.

## Contenido del repositorio

| Recurso | Descripción |
|---|---|
| [Cuaderno de Colab](Estudio_agricola_Tema7_Colab.ipynb) | Código, análisis y resultados |
| [Diccionario de datos](Diccionario_de_datos.md) | Variables, unidades y transformaciones |
| [Figuras estadísticas](figuras_eda/) | Visualizaciones del estudio |
| [Gráficos interactivos](graficos_interactivos/) | Visualizaciones HTML de Plotly |
| [Resultados](resultados/) | Tablas de resultados agregados |
| [Artículo científico](documentos/Articulo_cientifico_rendimiento_agricola_IMRyD.pdf) | Artículo en formato IMRyD |
| [Dependencias](requirements.txt) | Entorno de ejecución |
| [Verificación](VERIFICACION.md) | Evidencia de ejecución local y controles |

## Reproducibilidad

1. Abrir el cuaderno en [Google Colab](https://colab.research.google.com/).
2. Obtener el CSV original del Grupo 3, previa autorización, y conservar su nombre exacto.
3. Instalar las dependencias de `requirements.txt` si fuera necesario.
4. Ejecutar todas las celdas en orden y comprobar el mensaje **VALIDACIÓN COMPLETA**.

El código se comprobó mediante una ejecución local completa; la ejecución en Colab puede depender de las versiones instaladas. Los gráficos HTML se pueden visualizar descargando la carpeta completa y abriendo `index.html` en un navegador.

## Limitaciones y acceso a datos

El dataset no contiene variables edáficas, superficie cultivada, riego ni fertilización. La precipitación es constante por país, y los pesticidas representan totales nacionales, no dosis por hectárea. La cobertura desigual reduce el alcance de las inferencias.

Por protección de los datos y falta de verificación de su licencia, **el CSV original y su versión traducida no se distribuyen en GitHub**. La reproducción completa requiere acceso autorizado al consolidado. No se ha establecido una licencia de redistribución del código ni de los datos.

*Trabajo académico desarrollado por el Grupo 3.*
