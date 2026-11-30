![Tasa conversión a-b](Conversión-ab.png)
# landing_experiment
# 🧪 Experimento A/B en Página de Inicio (Landing Page)

## 📌 Descripción del Proyecto
Este proyecto evalúa los resultados de un **experimento A/B** realizado en una página de inicio (**versión A** vs. **versión B**) para respaldar una **decisión de negocio basada en datos**. A través de un análisis exploratorio, pruebas estadísticas de hipótesis y visualizaciones, se determina qué versión ofrece mejor desempeño en conversión y gasto por usuario, además de analizar el impacto de la fuente de tráfico y el tipo de usuario.

---

## 📂 Conjunto de Datos
El análisis utiliza el archivo `landing_experiment.csv`, compuesto por **40,000 registros** de usuarios únicos expuestos al experimento entre el **2026-01-01** y el **2026-01-28** (28 días), distribuidos de forma equilibrada entre la página **A** (~49.96 %) y la página **B** (~50.05 %).

### Variables incluidas
* `user_id`: Identificador único del usuario.
* `date`: Fecha de exposición a la página de inicio.
* `landing`: Versión de la página mostrada (`A` o `B`).
* `region`: Región geográfica del usuario (`Norte`, `Centro`, `Sur`, `Occidente`, `Oriente`).
* `dispositivo`: Dispositivo utilizado (`Mobile`, `Desktop`).
* `traffic_source`: Canal de adquisición (`Organic`, `Ads`, `Email`, `Referral`).
* `user_type`: Historial previo del usuario (`Nuevo`, `Recurrente`).
* `converted`: Indicador binario de conversión (`1` = convirtió, `0` = no convirtió).
* `gasto`: Monto gastado por el usuario (`0.00` si no convirtió; entre `12.12` y `303.68` entre usuarios convertidos, con media de `65.37` y mediana de `59.86`).

---

## 🔄 Metodología y Flujo del Análisis
El *notebook* sigue una estructura progresiva en 6 pasos:

1. **🔍 Carga y validación de datos:** Inspección de estructura, tipos de datos (identificando `date` para conversión a *datetime*), conteo de usuarios únicos, rango temporal, resúmenes estadísticos y distribución de variables categóricas.
2. **💰 Comparación de gasto promedio (A vs. B):** Evaluación de igualdad de varianzas mediante la **prueba de Levene** y comparación de medias entre usuarios convertidos (`converted == 1`) mediante la **prueba t de Student para muestras independientes** (`equal_var=False`, $\alpha = 0.05$).
3. **🎯 Comparación de tasa de conversión (A vs. B):** Contraste de proporciones entre ambas versiones mediante la **prueba z de proporciones** ($\alpha = 0.05$).
4. **🌐 Fuente de tráfico y conversión:** Análisis de asociación entre `traffic_source` y `converted` mediante **prueba de chi-cuadrado ($\chi^2$)** y tablas de contingencia absolutas y normalizadas.
5. **👤 Tipo de usuario y conversión:** Evaluación de asociación entre `user_type` y `converted` mediante **prueba de chi-cuadrado ($\chi^2$)** y comparación de tasas de conversión por segmento.
6. **📊 Visualización de resultados:** Gráficos de barras y barras apiladas con `matplotlib` y `seaborn` para respaldar los hallazgos estadísticos.

---

## 📈 Resultados Principales
* **Gasto promedio (usuarios convertidos):** La **prueba de Levene** indicó varianzas desiguales ($p < 0.001$) y la **prueba t de Welch** confirmó una diferencia estadísticamente significativa ($t = -9.48$, $p < 0.001$). La **página B** registró un gasto promedio mayor (**68.75**) frente a la **página A** (**61.09**).
* **Tasa de conversión:** La **prueba z** evidenció una diferencia estadísticamente significativa ($z = -9.68$, $p < 0.001$). La **página B** alcanzó una tasa de conversión del **15.96 %** frente al **12.57 %** de la **página A** (+3.38 puntos porcentuales).
* **Fuente de tráfico:** La prueba $\chi^2$ mostró evidencia de asociación entre el canal y la conversión ($\chi^2 = 8.662$, $\text{gl} = 3$, $p = 0.034$). **Email** obtuvo la mayor tasa de conversión (**~14.99 %**), mientras que **Organic** presentó la tasa más baja (**~13.79 %**) a pesar de concentrar el mayor volumen de usuarios (~17,987).
* **Tipo de usuario:** No se encontró evidencia de asociación significativa entre `user_type` y `converted` ($\chi^2 = 0.513$, $\text{gl} = 1$, $p = 0.474$), con tasas muy similares entre usuarios **Nuevos** (**14.36 %**) y **Recurrentes** (**14.09 %**).

---

## 💡 Recomendaciones de Negocio
1. **Adoptar la versión B de la landing page:** Supera a la versión A tanto en tasa de conversión (+3.38 p.p.) como en gasto promedio entre usuarios convertidos (+7.66 unidades monetarias).
2. **Potenciar el canal de Email y auditar el tráfico orgánico:** Priorizar campañas por **Email** por su mayor efectividad relativa y revisar la experiencia o intención del tráfico **Organic** para aprovechar su alto volumen de visitas.
3. **Evitar segmentación exclusiva por tipo de usuario para conversión:** Dado que no hay diferencia significativa entre usuarios nuevos y recurrentes en tasa de conversión, enfocar los esfuerzos de optimización en la variante de la página y en la calidad de las fuentes de tráfico.

---

## 🛠️ Herramientas y Librerías
* **Python** (`pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`)

## ⚙️ Cómo ejecutar este proyecto y acceder a los datos

### 1. Acceso a los datasets
Los conjuntos de datos utilizados en este análisis provienen de un entorno educativo controlado y combinan archivos planos (`.csv`) con consultas extraídas desde una base de datos relacional (**PostgreSQL**).

* **Si el repositorio incluye la carpeta o archivos de datos:** Los archivos `.csv` ya están listos para cargarse de forma local mediante rutas relativas.
* **Si los datos se consultan desde servidor o enlaces externos:** Por políticas de privacidad y peso de archivos, las credenciales de conexión a PostgreSQL no se incluyen en el código público. Para replicar la carga, crea un archivo `.env` en la raíz del proyecto o reemplaza las variables de conexión con tus propias credenciales o archivos locales en la primera celda de configuración del notebook.

### 2. Requisitos previos
Asegúrate de tener instalado **Python 3.9+** y las siguientes librerías principales:
* `pandas` y `numpy` (manipulación y limpieza de datos)
* `scipy` y `statsmodels` (pruebas estadísticas e intervalos de confianza)
* `matplotlib` y `seaborn` (visualización de datos)
* `sqlalchemy` y `psycopg2` *(solo si te conectas directamente a PostgreSQL)*

### 3. Pasos para ejecutar el notebook

#### Opción A: Ejecución local (Jupyter Notebook o VS Code)
1. **Clona este repositorio:**
   ```bash
   git clone [## ⚙️ Cómo ejecutar este proyecto y acceder a los datos

### 1. Acceso a los datasets
Los conjuntos de datos utilizados en este análisis provienen de un entorno educativo controlado y combinan archivos planos (`.csv`) con consultas extraídas desde una base de datos relacional (**PostgreSQL**).

* **Si el repositorio incluye la carpeta o archivos de datos:** Los archivos `.csv` ya están listos para cargarse de forma local mediante rutas relativas.
* **Si los datos se consultan desde servidor o enlaces externos:** Por políticas de privacidad y peso de archivos, las credenciales de conexión a PostgreSQL no se incluyen en el código público. Para replicar la carga, crea un archivo `.env` en la raíz del proyecto o reemplaza las variables de conexión con tus propias credenciales o archivos locales en la primera celda de configuración del notebook.

### 2. Requisitos previos
Asegúrate de tener instalado **Python 3.9+** y las siguientes librerías principales:
* `pandas` y `numpy` (manipulación y limpieza de datos)
* `scipy` y `statsmodels` (pruebas estadísticas e intervalos de confianza)
* `matplotlib` y `seaborn` (visualización de datos)
* `sqlalchemy` y `psycopg2` *(solo si te conectas directamente a PostgreSQL)*

### 3. Pasos para ejecutar el notebook

#### Opción A: Ejecución local (Jupyter Notebook o VS Code)
1. **Clona este repositorio:**
   ```bash
   git clone [https://github.com/sierraandrey715-bot/landing_experiment.git](https://github.com/sierraandrey715-bot/landing_experiment)
      cd landing_experiment

Instala las dependencias necesarias:

```Bash
pip install pandas numpy scipy matplotlib seaborn jupyter```

Abre y ejecuta el análisis:
Inicia Jupyter (jupyter notebook) o abre el archivo .ipynb directamente en Visual Studio Code, selecciona tu kernel de Python y ejecuta las celdas de arriba hacia abajo (Run All).

Opción B: Ejecución en la nube (Google Colab — sin instalación local)
Descarga el archivo .ipynb de este repositorio (o ábrelo directamente desde GitHub en Google Colab).

Sube los archivos .csv correspondientes al panel lateral de archivos de la sesión de Colab y actualiza la ruta de lectura si es necesario.

Ejecuta todas las celdas desde el menú Entorno de ejecución > Ejecutar todas.



