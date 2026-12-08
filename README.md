# SARS-CoV-2 Mining Dashboard — Evaluación 4 (Minería de Datos)

Interfaz web interactiva en formato de **Dashboard Ejecutivo** desarrollada para consolidar, visualizar y explorar los resultados reales de las **Evaluaciones 2 y 3** de la asignatura **Minería de Datos** (INACAP), aplicados sobre más de **550.000 registros** genómicos y epidemiológicos del virus SARS-CoV-2 enriquecidos mediante la API pública `disease.sh`.

---

## Información Académica

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Instituto Profesional INACAP |
| **Carrera** | Ingeniería en Informática |
| **Asignatura** | Minería de Datos |
| **Docente** | Roberto Fica Domke |
| **Estudiantes** | Camilo Núñez y Diego Poblete |
| **Evaluación** | Evaluación N° 4 (11/12/2026) |

---

## Enlaces del Proyecto

* **Dashboard Web interactivo (GitHub Pages):** [Abrir Dashboard en vivo](https://camilonunez141.github.io/dashboard-sars-cov2-mineria-datos/)
* **Cuaderno ejecutable (Google Colab):** [Abrir `CodigoEv4_MineriaDatos_v2.ipynb`](https://colab.research.google.com/drive/1avAfuyIFiIxPQQsJzoxbZ7utPuRFvyly)
* **Dataset original (Kaggle):** [COVID-19 Metadata (`SARSCov2Metadata.csv`)](https://www.kaggle.com/datasets/tavoglc/covid19-metadata?select=SARSCov2Metadata.csv)
* **Fuente externa integrada (API REST):** [disease.sh — COVID-19 Countries](https://disease.sh/v3/covid-19/countries)

---

## Arquitectura y Flujo de Datos

El proyecto separa el procesamiento analítico de la capa de visualización para asegurar trazabilidad completa y cero datos simulados en el frontend:

1. **Procesamiento y Modelado (`CodigoEv4_MineriaDatos_v2.ipynb`):** Unifica el pipeline de las Evaluaciones 2 y 3 en Google Colab (ingesta del CSV, consumo de la API `disease.sh`, limpieza, codificación con `LabelEncoder`, estandarización con `StandardScaler`, estadísticos descriptivos, Apriori, Regresión Lineal, CART, K-NN, Regresión Logística Multinomial y K-Means).
2. **Exportación Estructurada (`dashboard_data.json`):** Consolida todas las métricas, tablas, series de prueba y una muestra 2D optimizada de 3.000 puntos para K-Means en un archivo compacto (~239 KB).
3. **Interfaz Web (`index.html`):** Dashboard autocontenido en HTML5/CSS3/JS + Plotly.js que carga automáticamente `./dashboard_data.json` bajo HTTPS (GitHub Pages / servidor local) o permite la ingesta manual mediante *Drag & Drop* al ejecutarse localmente.

---

## Estructura del Repositorio

```text
.
├── index.html                       # Interfaz del Dashboard Web interactivo
├── dashboard_data.json              # Resultados reales exportados desde Google Colab (239 KB)
├── CodigoEv4_MineriaDatos_v2.ipynb  # Pipeline unificado Ev. 2 + Ev. 3 y exportador JSON
└── README.md                        # Documentación del proyecto
```

> **Nota:** El archivo `SARSCov2Metadata.csv` (>550.000 registros) no se almacena en este repositorio por su tamaño y debe descargarse desde el enlace oficial de Kaggle indicado arriba.

---

## Módulos y Resultados Desplegados

### 1. Dataset, API y Estadísticos (Base Común + Ev. 2)
* **Volumen y limpieza:** `550.755` registros procesados, `17` columnas, `0` duplicados eliminados y `1.422` nulos remanentes en columnas temporales no modeladas.
* **Descriptivos globales:** Cepa modal `B.1.1.7`, latitud media `33,35°`, longitud mediana `-82,38°`, rango de altitud `4.886 m`, varianza de `PCA_A = 0,1909` y desviación estándar de `PCA_B = 0,2276`.
* **Integración `disease.sh`:** Selector interactivo para alternar el gráfico Top 10 entre `Secuencias`, `Casos API` y `Muertes API` (ej. USA: `111.820.082` casos y `1.219.487` muertes; Germany: `38.828.995` casos).
* **Correlación de Pearson:** Mapa de calor interactivo destacando la redundancia inversa crítica entre `PCA_A` y `VAE_A` (`r = -0,930`).

### 2. Asociación y Regresión Lineal (Modelos Ev. 2)
* **Reglas de Asociación (Apriori):** Muestra de `20.000` registros (`min_support = 0.03`, `min_confidence = 0.50`) con `7` reglas descubiertas y deslizadores dinámicos de **Confianza** y **Lift**. Destaca `SimplifiedGEO_Germany → Pangolin_B.1.1.7` (`Lift = 3,169`) y los linajes Delta (`AY.3`, `AY.44`, `AY.25`, `AY.103`) asociados a `USA` con confianza cercana al `100%`.
* **Regresión Lineal (`ConvVAE_A ~ PCA_A + PCA_B`):** División 80/20 con `MSE = 0,9528` y `R² = 0,0465` (`4,65%`), evidenciando un comportamiento **No Lineal**. Incluye control interactivo para ajustar la ventana de registros de prueba graficados (`20` a `100`).

### 3. Clasificación Supervisada (Modelos Ev. 3)
Entrenados sobre muestra representativa de `50.000` registros (`random_state = 42`, división 80/20) y desplegados mediante velocímetros semicirculares SVG, gráfico comparativo y ficha técnica interactiva al seleccionar cada modelo:

| Modelo | Algoritmo / Parámetros | Variable Objetivo (`y`) | Accuracy | Desempeño |
| :--- | :--- | :--- | :---: | :--- |
| **Regresión Logística** | Multinomial (`solver='lbfgs'`, `max_iter=500`) | `SimplifiedGEO_code` (País) | **84,41%** | Muy Alto |
| **Árbol de Decisión** | CART (`max_depth=10`, Gini) | `SimplifiedGEO_code` (País) | **83,80%** | Alto |
| **K-Vecinos Más Cercanos** | K-NN (`n_neighbors=5`, Euclidiana) | `Pangolin_code` (Linaje) | **45,53%** | Moderado / Bajo |

### 4. Clustering No Supervisado K-Means (`k = 4`, Ev. 3)
Segmentación en el espacio bidimensional estandarizado (`PCA_A` vs `PCA_B`) sobre `50.000` registros (`Inercia = 18.032`), proyectada interactivamente con centroides marcados en rojo (`X`) y filtros para aislar cada clúster:

| Clúster | Registros | Participación | Centroide (`PCA_A`, `PCA_B`) | País Dominante | Cepa Dominante |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Cluster 0** | 8.885 | 17,8% | `(-0,66, 1,09)` | USA | `AY.47` |
| **Cluster 1** | 12.651 | 25,3% | `(0,81, 0,83)` | USA | `B.1.2` |
| **Cluster 2** | 18.527 | 37,0% | `(-0,96, -0,57)` | USA | `AY.103` |
| **Cluster 3** | 9.937 | 19,9% | `(1,36, -0,96)` | USA | `B.1.1.7` |

---

## Cómo Ejecutar Localmente

1. **Carga directa en navegador (sin servidor):**
   * Descarga `index.html` y `dashboard_data.json`.
   * Abre `index.html` en tu navegador y arrastra o selecciona `dashboard_data.json` en la zona de **Ingesta de Datos**.
2. **Con servidor local (carga automática):**
   ```bash
   python3 -m http.server 8000
   ```
   Luego abre `http://localhost:8000` en tu navegador.
3. **Regenerar los datos desde Google Colab:**
   * Abre `CodigoEv4_MineriaDatos_v2.ipynb` en Google Colab, ubica `SARSCov2Metadata.csv` en tu Google Drive (`/content/drive/MyDrive/`) y ejecuta **Entorno de ejecución → Ejecutar todo** para obtener una nueva copia de `dashboard_data.json`.

---

## Tecnologías Utilizadas

* **Backend analítico:** Python 3, Google Colab, `pandas`, `numpy`, `scikit-learn`, `mlxtend`, `requests`.
* **Frontend web:** HTML5, CSS3 (Grid / Flexbox / `@media print`), JavaScript (ES6+), [Plotly.js](https://plotly.com/javascript/) `v2.35.2` y gráficos SVG nativos.
