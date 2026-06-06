# Actividad 2 - Procesamiento de datos en infraestructura cloud con Databricks

## Integrantes

Trabajo realizado por:

- Jorge Andrés Echavarría Pardo
- Edwin Alberto Ruiz Guzmán
- Juan Carlos Ardila Gómez

## Descripción general

Este repositorio contiene el desarrollo de la actividad **Unidad 3. Evidencia de aprendizaje EA3 - Taller: procesamiento de datos en una infraestructura cloud**.

El objetivo principal del trabajo fue recolectar un conjunto de datos desde Kaggle, cargarlo en una infraestructura cloud usando **Databricks**, diseñar un esquema de almacenamiento, crear tablas para procesamiento de datos y validar la información mediante **Spark / PySpark** y **SQL**.

El desarrollo fue realizado completamente en un notebook de Databricks, posteriormente exportado en formato `.ipynb` para ser entregado en GitHub.

---

## Dataset utilizado

El dataset utilizado fue:

**future_jobs_dataset.csv**

Este archivo contiene información relacionada con publicaciones de empleos futuros en industrias tecnológicas. Cada registro representa una oferta laboral e incluye datos como cargo, industria, ubicación, salario, habilidades requeridas, modalidad remota, tamaño de empresa y fecha de publicación.

### Campos principales del dataset

| Campo | Descripción |
|---|---|
| `job_id` | Identificador único de la publicación laboral. |
| `job_title` | Nombre del cargo ofertado. |
| `industry` | Industria o sector tecnológico asociado al empleo. |
| `location` | Ubicación de la oferta laboral. |
| `salary_usd` | Salario anual estimado en dólares. |
| `skills_required` | Habilidades técnicas requeridas para el cargo. |
| `remote_option` | Indica si la oferta permite trabajo remoto. |
| `company_size` | Tamaño de la empresa que publica la oferta. |
| `posting_date` | Fecha de publicación de la oferta laboral. |

---

## Tecnologías utilizadas

Para el desarrollo de la actividad se utilizaron las siguientes tecnologías:

- Databricks
- Databricks Serverless Compute
- Apache Spark 4.1.0
- PySpark
- Spark SQL
- Databricks Volumes
- Kaggle
- GitHub
- Jupyter Notebook

---

## Estructura del proyecto

El repositorio contiene el siguiente archivo principal:

```text
Actividad_2/
│
├── apellido_nombre_Actividad_2.ipynb
└── README.md
```

> Nota: el nombre del notebook puede variar según la nomenclatura final definida para la entrega.

---

## Arquitectura de procesamiento

Para organizar el procesamiento del dataset se utilizó una arquitectura básica por capas:

| Capa | Tabla | Propósito |
|---|---|---|
| Bronze | `future_jobs_bronze` | Almacena los datos originales cargados desde el archivo CSV. |
| Silver | `future_jobs_silver` | Contiene los datos limpios, tipados y preparados para análisis. |
| Gold | `future_jobs_gold_*` | Contiene datos agregados para análisis por industria, cargo, ubicación y modalidad remota. |

---

## Capa Bronze

La capa Bronze corresponde a la primera etapa de ingesta. En esta capa se cargó el archivo `future_jobs_dataset.csv` desde Databricks Volumes usando Spark.

Ruta utilizada en Databricks:

```text
/Volumes/workspace/default/evidenciadatasets/future_jobs_dataset.csv
```

En esta etapa se aplicó un esquema explícito mediante `StructType` para controlar los tipos de datos desde la lectura inicial del archivo.

---

## Capa Silver

La capa Silver corresponde a la etapa de limpieza y preparación de datos.

En esta fase se realizaron las siguientes acciones:

- Conversión de tipos de datos.
- Normalización de campos de texto.
- Validación de valores nulos.
- Validación de registros duplicados.
- Creación de una tabla persistente llamada `future_jobs_silver`.

Esta tabla fue utilizada como base para las validaciones con Spark y SQL.

---

## Capa Gold

La capa Gold corresponde a la etapa analítica. A partir de la tabla `future_jobs_silver` se construyeron tablas agregadas para facilitar el análisis de la información.

Tablas Gold generadas:

| Tabla | Descripción |
|---|---|
| `future_jobs_gold_industry` | Resume ofertas y salarios por industria. |
| `future_jobs_gold_job_title` | Resume ofertas y salarios por cargo. |
| `future_jobs_gold_location` | Resume ofertas y salarios por ubicación. |
| `future_jobs_gold_remote` | Resume ofertas y salarios por modalidad remota. |

Estas tablas permiten responder preguntas como:

- ¿Qué industrias tienen más ofertas laborales?
- ¿Qué cargos tienen mayor demanda?
- ¿Qué industrias presentan mejores salarios promedio?
- ¿Qué ubicaciones concentran más publicaciones?
- ¿Qué modalidad de trabajo es más frecuente?

---

## Validaciones realizadas

Durante el desarrollo del notebook se realizaron validaciones tanto con PySpark como con SQL.

### Validaciones con Spark / PySpark

Se ejecutaron validaciones como:

- Lectura del archivo CSV con `spark.read`.
- Aplicación de esquema con `StructType`.
- Visualización del DataFrame.
- Revisión del esquema con `printSchema()`.
- Conteo de registros.
- Validación de columnas.
- Validación de nulos.
- Validación de duplicados.
- Agrupaciones con `groupBy()`.
- Cálculo de salarios promedio con `avg()`.
- Creación de tablas con `saveAsTable()`.

### Validaciones con SQL

Se ejecutaron consultas como:

- `DESCRIBE TABLE`
- `SHOW CREATE TABLE`
- `SELECT`
- `COUNT(*)`
- `GROUP BY`
- `WHERE`
- `AVG`
- `MIN`
- `MAX`
- `LIMIT`

Estas consultas permitieron validar la estructura de las tablas, la cantidad de registros, los metadatos y los resultados analíticos obtenidos.

---

## Evidencia del entorno Databricks

El notebook fue ejecutado en Databricks usando **Serverless Compute**.

Elementos evidenciados:

| Elemento | Descripción |
|---|---|
| Motor de procesamiento | Apache Spark |
| Versión de Spark | 4.1.0 |
| Tipo de cómputo | Databricks Serverless Compute |
| Almacenamiento | Databricks Volumes |
| Ruta del dataset | `/Volumes/workspace/default/evidenciadatasets/future_jobs_dataset.csv` |

Durante la actividad se identificó que, en Serverless Compute, Databricks restringe el acceso directo a `spark.sparkContext.getConf().getAll()`. Por esta razón, la configuración del entorno fue documentada usando `spark.version`, consultas SQL con `SET`, la ruta de almacenamiento y la evidencia del tipo de cómputo utilizado.

---

## Comparación entre SQL y Spark

Durante el desarrollo se utilizaron SQL y Spark/PySpark de forma complementaria.

| Aspecto | SQL | Spark / PySpark |
|---|---|---|
| Facilidad de uso | Es más sencillo para consultas directas sobre tablas. | Requiere mayor conocimiento técnico de DataFrames y funciones. |
| Limpieza de datos | Puede realizar transformaciones simples. | Es más adecuado para procesos de limpieza y transformación. |
| Procesamiento de archivos | Permite consultar archivos directamente desde rutas. | Permite leer archivos, aplicar esquemas y crear DataFrames reutilizables. |
| Análisis | Es práctico para filtros, agrupaciones y agregaciones. | Es útil para pipelines, procesamiento distribuido y transformaciones complejas. |
| Uso en la actividad | Se usó para validar tablas y realizar consultas analíticas. | Se usó para cargar, limpiar, transformar y persistir los datos. |

En conclusión, Spark/PySpark fue más útil durante la etapa de ingesta, limpieza y transformación de datos, mientras que SQL fue más práctico para consultar, resumir y validar la información almacenada en tablas.

---

## Conclusiones

El desarrollo de la actividad permitió aplicar conceptos fundamentales de procesamiento de datos en una infraestructura cloud usando Databricks.

Se logró cargar un dataset desde Kaggle, almacenarlo en Databricks Volumes, diseñar un esquema de datos, crear tablas Bronze, Silver y Gold, y validar los resultados mediante Spark y SQL.

El uso de Spark permitió controlar el proceso de lectura, transformación y persistencia de los datos. Por su parte, SQL facilitó la consulta y validación de la información de forma clara y declarativa.

La actividad demuestra cómo Databricks puede utilizarse como una plataforma integral para procesamiento, almacenamiento, transformación y análisis de datos en la nube.

---

## Entrega

El archivo principal entregado es el notebook exportado desde Databricks:

```text
Ardila_Gomez_Juan_Carlos_Ruiz_Guzman_Edwin_Alberto_Echavarria_Pardo_Jorge_Andres_Actividad_3.ipynb
```

Este archivo contiene:

- Diseño del esquema de datos.
- Evidencia de configuración del entorno.
- Ingesta del dataset desde Kaggle.
- Creación de tablas en Databricks.
- Validaciones con Spark.
- Validaciones con SQL.
- Comparación entre SQL y Spark.
- Conclusiones del trabajo.

---

## Repositorio

Nombre del repositorio:

```text
Bigdata_evidencia_3
```

El repositorio contiene el notebook exportado y este archivo `README.md` como documentación general del trabajo.