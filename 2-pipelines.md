## Tabla de contenidos

- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Pipeline](#1-pipeline)
- [2. Tecnologías](#2-tecnologías)
- [3. Data Lake](#3-data-lake)
- [4. Apache Airflow dentro de Cloud Composer](#4-apache-airflow-dentro-de-cloud-composer)
- [5. Data Warehouse](#5-data-warehouse)
- [6. Carga incremental](#6-carga-incremental)


## 1. Pipeline

![Pipeline](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/blob/main/src/logos/recorrido_datos.png)

![Pipeline alimentación DW](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/blob/main/src/logos/preparacion_data_warehouse.png)

## 2. Tecnologías
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Visual Studio Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
- Cloud Storage
- Cloud Composer Airflow
- Cloud Sql postgresql

## 3. Data Lake

El primer componente de nuestra estructura fue la creación de un Data Lake utilizando Cloud Storage de GCP. En esta etapa, realizamos la carga manual e incremetal desde airflow de los datos crudos en el Data Lake. Esto nos permitió almacenar grandes volúmenes de datos de manera segura y asequible, manteniendo su integridad y disponibilidad para futuros análisis.

![datalakepng](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/blob/main/src/logos/datalake.png)

## 4. Apache Airflow dentro de Cloud Composer 

Para realizar un proceso de automatización en Google Cloud Composer utilizando Apache Airflow, sigue estos pasos. Primero, asegúrate de tener una instancia de Google Cloud Composer configurada y lista para usar en tu proyecto de Google Cloud. Luego, crea un nuevo flujo de trabajo de Airflow utilizando la interfaz de usuario de Composer o definiendo un archivo DAG (Direct Acyclic Graph) en Python que describa las tareas y su secuencia.

Configuración de entorno y conexiones: Comienza estableciendo las configuraciones del entorno, como las conexiones a bases de datos, servicios y APIs que necesitarás para tu proceso de automatización. Define estas conexiones en la interfaz de usuario de Composer o a través del código Python del DAG.

Definición del DAG: Crea un archivo Python que contenga la definición de tu DAG. En este archivo, importa las bibliotecas necesarias y define las tareas que compondrán tu flujo de trabajo. Especifica las dependencias entre tareas para asegurar el orden adecuado de ejecución.

![cfuncpng](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/blob/main/src/logos/dag.png)

Definición de tareas: Define las tareas individuales que componen tu proceso de automatización. Pueden incluir extracción de datos, transformaciones, carga en bases de datos, notificaciones por correo electrónico, entre otros. Utiliza operadores de Airflow que se ajusten a cada tarea, como PythonOperator, BashOperator, BigQueryOperator, etc.

Configuración de dependencias: Establece las dependencias entre las tareas utilizando los operadores. Asegúrate de que las tareas se ejecuten en el orden adecuado y que se cumplan las dependencias lógicas para el correcto flujo del proceso.

Programación y ejecución: Programa la ejecución del DAG según tus requisitos, ya sea ejecutándolo en un horario específico, en respuesta a algún evento o de forma manual.

Monitoreo y gestión: Utiliza la interfaz de usuario de Composer o herramientas de monitoreo de Airflow para verificar el progreso del DAG, analizar los registros y solucionar problemas si es necesario. Ajusta y mejora tu DAG según la retroalimentación y los resultados obtenidos.

Escalabilidad y optimización: A medida que tu proceso de automatización crece, considera la optimización y escalabilidad del sistema. Puedes distribuir tareas en distintos nodos, implementar paralelización y ajustar la configuración según las necesidades de tu aplicación.

![cfuncpng](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/blob/main/src/logos/dag_etl.png)

## 5. Data Warehouse

El componente central de nuestra estructura de datos es Cloud sql Posgres. Utilizamos Posgres como nuestro Data Warehouse, donde se almacenan y gestionan todos los datos procesados después del ETL. Esta plataforma escalable y de alto rendimiento nos permite ejecutar consultas complejas y obtener resultados rápidos, lo que facilita la extracción de información valiosa.

![Datawerhouse](https://github.com/HandyFacts/recomendacion_mercado_inmobiliario/blob/main/src/logos/datawerhouse.png)

## 6. Carga incremental 

En el video a continuación, podrás observar cómo se activa la  al cargar incremental en nuestro airflow. Como resultado de este proceso, los datos procesados se almacenan en nuestro Data Warehouse. Te invitamos a hacer clic en el logotipo de YouTube a continuación para visualizar la demostración.

<div align="center">
  
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtu.be/h3lyDb4eENY)
  
</div>