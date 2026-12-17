# Análisis de Riesgo Crediticio y Morosidad de Cartera

Este proyecto realiza una **auditoría de calidad de datos, análisis exploratorio y construcción de un dashboard ejecutivo** en Excel sobre una cartera de préstamos personales, con el objetivo de identificar los principales factores de incumplimiento (*default*).

## Estructura del Libro de Excel
El archivo está organizado en 5 hojas conectadas de forma dinámica para garantizar trazabilidad de punta a punta:
* **`0_Portada_y_Notas`:** Diccionario de variables, criterios de limpieza y pregunta de negocio.
* **`1_Dataset`:** Dataset con los datos crudos.
* **`2_Limpieza`:** Base de datos estructurada (tabla de Excel) con las variables derivadas.
* **`3_Metricas`:** Catálogo de KPIs, fórmulas lógicas y mapeo directo hacia las 4 preguntas de negocio.
* **`4_Tablas_Dinamicas`:** Cálculos agregados y matrices cruzadas que alimentan las visualizaciones.
* **`5_Dashboard`:** Tarjetas KPI vinculadas, gráficos dinámicos y recomendaciones de negocio.

## Estructura del Dataset
* **Volumen analizado:** 32,576 solicitudes válidas.
* **Variables principales:** Monto del préstamo (`loan_amnt`), intención del crédito (`loan_intent`), categoría de riesgo (`loan_grade`), tasa de interés (`loan_int_rate`), relación deuda-ingreso (`loan_percent_income`), historial de default previo (`cb_person_default_on_file`) y estado del préstamo (`loan_status`, donde `1 = Default` y `0 = Vigente/Pagado`).

## Limpieza, Preparación e Ingeniería de Variables
1. **Depuración base:** Se revisaron duplicados e inconsistencias, conservando **32,576 solicitudes válidas** para evitar distorsiones en montos y tasas de morosidad.
2. **Valores faltantes en `loan_int_rate`:** Se mantuvieron como `"NA"` (sin imputar con `0` ni con la media) aprovechando que las tablas dinámicas excluyen automáticamente los valores no numéricos del cálculo del promedio.
3. **Ingeniería de variables (`Rango_Deuda_Ingreso`):** Se separó `loan_percent_income` en 4 tramos ejecutivos:
   * `1. Bajo (<=15%)`
   * `2. Moderado (16%-30%)`
   * `3. Alto (31%-45%)`
   * `4. Crítico (>45%)`

## Preguntas de Negocio y Hallazgos Clave

![Dashboard Ejecutivo de Riesgo Crediticio](dashboard_riesgo_crediticio.png)

### 1. ¿Cuál es la tasa de default y cuánto dinero representa?
* **Cartera total prestada:** `$312.375.100` en `32.576` solicitudes.
* **Tasa de default:** **`21,82%`**
* **Capital en riesgo:** **`$77.125.375`** (equivalente al **`24,7%`** del capital total prestado).
* **Lectura:** La morosidad golpea proporcionalmente más a los créditos de mayor monto (el % de capital en riesgo supera en casi 3 puntos porcentuales a la tasa de default en volumen).

### 2. ¿Con qué intención sacan préstamos las personas que caen en default?
* **Mayor riesgo:** *Consolidación de deudas* (`DEBTCONSOLIDATION`) lidera con **`28,59%`**, seguida de *Gastos médicos* (`MEDICAL`, **`26,70%`**) y *Mejoras del hogar* (`HOMEIMPROVEMENT`, **`26,10%`**).
* **Menor riesgo:** *Emprendimiento* (`VENTURE`, **`14,82%`**) y *Educación* (`EDUCATION`, **`17,22%`**).

### 3. ¿Qué tan acertado es el `loan_grade` del negocio?
* El *default* crece de forma escalonada entre las categorías A y C, pero **casi se triplica al pasar de Categoría C a Categoría D**, llegando a rozar el **100% en Categoría G**.
* Aunque la tasa de interés promedio sube progresivamente de A a G, el salto abrupto de riesgo entre C y D exige recalibrar los cortes del *scoring* y el precio cobrado por riesgo.

### 4. ¿Cómo se comporta el default en relación al historial crediticio y la relación deuda-ingreso?
* Superar el **30% de endeudamiento** (`3. Alto: 31%-45%`) actúa como un punto de quiebre crítico:
  * **Sin historial previo (`N`):** el default salta del **`15,63%`** (Moderado) al **`68,07%`** (Alto) y **`73,14%`** (Crítico).
  * **Con historial previo (`Y`):** el default escala del **`39,06%`** (Moderado) al **`75,32%`** (Alto) y **`83,48%`** (Crítico).
  * 
## Recomendaciones de Negocio
* **Límite de endeudamiento:** Establecer un tope máximo de relación deuda-ingreso del **30%** para aprobaciones estándar.
* **Filtros por historial y destino:** Exigir garantías adicionales o restringir la aprobación para solicitantes con antecedentes de mora (`Y`) que superen el umbral del 30% o que soliciten créditos para consolidación de deudas.
* **Recalibración de `loan_grade`:** Revisar el modelo de clasificación entre los grados **C y D** y reforzar la verificación de ingresos en préstamos de monto superior al promedio.

## Herramientas Utilizadas
* **Microsoft Excel:** Tablas estructuradas, tablas dinámicas, gráficos combinados con eje secundario y diseño de dashboard ejecutivo.
