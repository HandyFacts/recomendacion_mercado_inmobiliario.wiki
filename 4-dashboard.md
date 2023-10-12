# Tabla de contenidos
- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Dashboard](#1-dashboard)
  - [1.1. Conexión (pipeline)](#11-conexión-pipeline)
  - [1.2. Cloud SQL](#12-cloud-sql)
  - [1.3. BigQuery](#13-bigquery)
  - [1.4. Looker Studio](#14-looker-studio)
- [2. Tablero de control](#2-tablero-de-control)

# 1. Dashboard

## 1.1. Conexión (pipeline)

La conexión entre Cloud SQL y Looker Studio a través de BigQuery es una integración que permite a las organizaciones analizar y visualizar datos almacenados en Cloud SQL utilizando Looker, una plataforma de inteligencia empresarial y análisis de datos.

La conexión entre estos servicios se establece de la siguiente manera:

- Los datos almacenados en Cloud SQL se pueden exportar y replicar en BigQuery para un análisis más avanzado y escalable.

- Looker Studio se conecta a BigQuery para acceder a los datos almacenados en BigQuery. Los usuarios de Looker pueden definir consultas, crear informes y paneles de control personalizados utilizando estos datos.

- Looker proporciona una interfaz de usuario intuitiva para diseñar consultas y visualizaciones, lo que permite a los usuarios no técnicos explorar y comprender los datos de manera efectiva.

- La conexión entre Looker y BigQuery permite la creación de informes en tiempo real y paneles de control interactivos basados en datos de Cloud SQL, lo que facilita la toma de decisiones basada en datos en la organización.

(grafico pipeline)

## 1.2. Cloud SQL

Cloud SQL es un servicio de Google Cloud que proporciona bases de datos relacionales administradas. Las organizaciones pueden almacenar y administrar sus datos en Cloud SQL, lo como MySQL, PostgreSQL o SQL Server.<br>
(grafico config SQL)

## 1.3. BigQuery

BigQuery es un servicio de Google Cloud que proporciona un almacén de datos y capacidades de análisis a gran escala. Puedes utilizar BigQuery para consultar y analizar datos de múltiples fuentes, incluidas las bases de datos de Cloud SQL.<br>
(grafico config bigquery)

## 1.4. Looker Studio

Looker es una plataforma de inteligencia empresarial que permite a los usuarios crear y compartir informes y paneles de control basados en datos. Looker Studio es el entorno de desarrollo de Looker que permite definir y personalizar informes y análisis.<br>
(grafico config looker studio)

# 2. Tablero de control

(Captura pantalla)