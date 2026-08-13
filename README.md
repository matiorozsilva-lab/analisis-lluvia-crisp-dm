# Análisis Predictivo de Lluvia en Australia — Minería de Datos (CRISP-DM)

Proyecto académico — **Minería de Datos (BIY7121)**, Duoc UC · Trabajo en equipo

Aplicación de la metodología **CRISP-DM** sobre el dataset `weatherAUS.csv`, con foco en construir un modelo predictivo robusto para clasificar si lloverá al día siguiente (`RainTomorrow`), evitando fugas de información y sesgos por representatividad geográfica.

## Dataset

- **142.193 observaciones diarias** de **49 estaciones meteorológicas** en Australia (≈2007–2017).
- 19 variables originales (temperatura, humedad, presión, viento, precipitación, etc.).

## Fases cubiertas en este notebook

**Fase 1 — Comprensión del Negocio:** definición del problema, contexto (Australia como el continente habitado más seco), objetivos y criterios de éxito.

**Fase 2 — Comprensión de los Datos:**
- Diccionario de variables y tipado.
- Auditoría de valores nulos.
- Detección de **outliers por zona geográfica**.
- Verificación de consistencia física de los registros.
- Detección y eliminación de **data leakage** (`RISK_MM`).
- Matriz de correlación de Pearson y análisis de redundancia entre variables.
- Análisis de representatividad geográfica de la muestra por clúster de estaciones.

**Preparación de datos (hacia Fase 3):**
1. Eliminaciones mandatorias
2. Tratamiento de valores nulos
3. Tratamiento de outliers
4. Ingeniería de variables (feature engineering)
5. Codificación de variables categóricas
6. Eliminación de variables redundantes
7. División train/test
8. Balanceo de clases con **SMOTE**

## Metodología y buenas prácticas aplicadas

- Detección proactiva de **data leakage** antes de modelar (columna `RISK_MM` correlacionada directamente con el target).
- Tratamiento de outliers segmentado **por zona geográfica**, en vez de un criterio global único.
- Balanceo de clases con SMOTE para mitigar el desbalance típico de `RainTomorrow` (la mayoría de los días no llueve).

## Contenido de este repositorio

- `Tamayo_Oroz_Fase1y2_CORREGIDO.ipynb` — Notebook completo con código, visualizaciones y análisis narrado de las Fases 1 y 2 de CRISP-DM, más los pasos de preparación de datos.

## Cómo ejecutarlo

1. Clona el repositorio o descarga el notebook.
2. Ábrelo en Google Colab o Jupyter.
3. Instala dependencias si es necesario: `pandas`, `numpy`, `matplotlib`, `seaborn`, `imbalanced-learn` (para SMOTE).
4. Ejecuta las celdas en orden.

## Autores

Kevin Tamayo · **Matías Oroz**
