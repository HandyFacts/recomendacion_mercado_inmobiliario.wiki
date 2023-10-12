# Tabla de contenidos
- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Pipeline](#1-pipeline)
  - [1.1. Cloud SQL](#11-cloud-sql)
  - [1.2. BigQuery](#12-bigquery)
  - [1.3. Looker Studio](#13-looker-studio)
- [2. Automatización](#2-automatización)
  - [2.1. Bigquery](#21-bigquery)
  - [2.2. Looker Studio](#22-looker-studio)
- [3. Dashboard](#3-dashboard)



# 1. Pipeline

La conexión entre Cloud SQL y Looker Studio a través de BigQuery es una integración que permite a las organizaciones analizar y visualizar datos almacenados en Cloud SQL utilizando Looker, una plataforma de inteligencia empresarial y análisis de datos.

La conexión entre estos servicios se establece de la siguiente manera:

- Los datos almacenados en Cloud SQL se pueden exportar y replicar en BigQuery para un análisis más avanzado y escalable.

- Looker Studio se conecta a BigQuery para acceder a los datos almacenados en BigQuery. Los usuarios de Looker pueden definir consultas, crear informes y paneles de control personalizados utilizando estos datos.

- Looker proporciona una interfaz de usuario intuitiva para diseñar consultas y visualizaciones, lo que permite a los usuarios no técnicos explorar y comprender los datos de manera efectiva.

- La conexión entre Looker y BigQuery permite la creación de informes en tiempo real y paneles de control interactivos basados en datos de Cloud SQL, lo que facilita la toma de decisiones basada en datos en la organización.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/3ce1f4ff-f6d4-433a-9997-22ea7037c003)

## 1.1. Cloud SQL

Cloud SQL es un servicio de Google Cloud que proporciona bases de datos relacionales administradas. Las organizaciones pueden almacenar y administrar sus datos en Cloud SQL, lo como MySQL, PostgreSQL o SQL Server.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/0fa44448-2271-4418-bccc-6957db02cd5f)

## 1.2. BigQuery

BigQuery es un servicio de Google Cloud que proporciona un almacén de datos y capacidades de análisis a gran escala. Puedes utilizar BigQuery para consultar y analizar datos de múltiples fuentes, incluidas las bases de datos de Cloud SQL.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/72ae224d-90c0-431b-8a24-dc6a2e2dc4b3)

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/a71139e0-aa42-4550-9714-e6a089e39ce7)

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/1eaaf751-6c36-47e1-9d17-cc1f89cf4175)

## 1.3. Looker Studio

Looker es una plataforma de inteligencia empresarial que permite a los usuarios crear y compartir informes y paneles de control basados en datos. Looker Studio es el entorno de desarrollo de Looker que permite definir y personalizar informes y análisis.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/02e233a4-ca0a-4d19-b218-b697a675e07e)

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/70627cd5-7d6f-491b-b77b-110f9fb431cc)

# 2. Automatización

Con el fin de mantener los reportes en el tablero de control (dashboard) actualizado es preciso configurar algunas de las herramientas mencionadas anteriormente para que los datos se carguen de manera periódica y automáticamente.

## 2.1. Bigquery

En esta herramienta es preciso realizar 4 pasos principales si ya se tiene la conexión con la base de datos externa que para nuestro caso es Cloud SQL (data warehouse):

- Crear el conjunto de datos donde se van a guardar las tablas que contendrán los datos de las consultas.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/1d0d666e-c86d-44bb-9da0-629a8458ca55)

- Crear cada tabla en Bigquery que es donde se almacenará el resultado de cada consulta.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/e025352d-56fc-43bb-8945-19267ff5544f)

- Crear y guardar las consultas que se van a realizar a la base de datos externa

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/3ae16aa2-bd9e-455d-8d8e-f151ec07f178)

- Programar cada consulta para que se ejecute de manera automática y periódicamente.

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/289aef0d-795b-48f8-9aa9-9e59361ffb3d)

- Resultado final

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/44f3f4fc-a574-428f-924a-637b431da372)

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/48b3e8d3-1de1-4c5b-9b1c-c8c97d5a1df9)

## 2.2. Looker Studio

Para mantener los datos actualizados es preciso programar las siguientes tareas:

- Agregar cada tabla como fuente de datos aparte

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/0bcbe405-360f-4c0e-996d-cd176ab4c233)

- Configurar periodo de actualización por cada tabla

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/22f01a8a-1c61-4a58-8e98-991cb219ae1e)

- Tablas cargadas

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/cd2382ae-ba13-4376-ae25-2916ef9a068a)

# 3. Dashboard

Se obtiene un codigo para insertar el tablero de control en la página web

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/bf7e5456-3875-40b7-9452-5fe7a2cdc555)

![image](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/assets/128756948/c810f611-831e-47df-a696-bd16b694b54a)
