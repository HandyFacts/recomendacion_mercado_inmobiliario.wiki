# Tabla de contenidos
- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Back-end y Front-end](#1-back-end-y-front-end)
  - [1.1. Back-end](#11-back-end)
  - [1.2. Front-end](#12-front-end)
- [2. Google Cloud](#2-google-cloud)
  - [2.1. Google Cloud Storage](#21-google-cloud-storage)
    - [2.1.1. Introducción](#211-introducción)
    - [2.1.2. Configuración inicial](#212-configuración-inicial)
    - [2.1.3. Uso básico](#213-uso-básico)
  - [2.2. Google Cloud Functions](#22-google-cloud-functions)
    - [2.2.1. Introducción](#221-introducción)
    - [2.2.2. Configuración inicial](#222-configuración-inicial)
    - [2.2.3. Uso básico](#223-uso-básico)
  - [2.3. Google Cloud Scheduler](#23-google-cloud-scheduler)


# 1. Back-end y Front-end

En primera instancia, la tecnología predominante será **Django**, un framework open source escrito en **Python** basado en el Modelo-Vista-Controlador (MVC). Hemos elegido Django como el corazón de nuestro stack tecnológico por varias razones:

## 1.1. Back-end

![Django](https://img.shields.io/badge/Django-4.2.5-green)
![Python](https://img.shields.io/badge/Python-3.11.5-blue)
![DjangoRestFramework](https://img.shields.io/badge/DjangoRestFramework-3.14-red)

1. **Productividad y facilidad de desarrollo**: Django es conocido por su enfoque en la productividad y su capacidad para acelerar el proceso de desarrollo. Su sistema de administración de bases de datos, su enrutamiento de URL y su motor de plantillas integrado simplifican muchas tareas comunes de desarrollo web.
   <br>

2. **Robustez y seguridad**: Django ofrece una amplia gama de características de seguridad incorporadas, lo que lo convierte en una elección sólida para aplicaciones que manejan datos sensibles. La comunidad de Django también está comprometida con la identificación y corrección de vulnerabilidades de seguridad.
<br>

3. **Escalabilidad**: Django es escalable y se ha utilizado en una variedad de proyectos, desde pequeñas aplicaciones hasta grandes sitios web de alto tráfico. Esto nos brinda la flexibilidad para adaptarnos a las necesidades cambiantes del proyecto a medida que crece.
<br>

4. **Gran comunidad y documentación**: La comunidad de Django es activa y apasionada, lo que significa que podemos encontrar una gran cantidad de recursos, bibliotecas y soluciones disponibles. Además, la documentación oficial es extensa y de alta calidad.
<br>

5. **API robusta y flexible**: DjangoRestFramework nos permite diseñar APIs RESTful de manera sencilla y eficiente. Esto es esencial para nuestra aplicación, ya que queremos ofrecer un servicio web que sea altamente consumible y pueda interactuar con diversas plataformas y clientes.
<br>

6. **Serialización y validación de datos**: DjangoRestFramework incluye potentes herramientas para la serialización y validación de datos, lo que facilita la gestión de datos entrantes y salientes en nuestra aplicación.
<br>

7. **Autenticación y autorización**: DjangoRestFramework proporciona sólido soporte para autenticación y autorización, lo que nos permite implementar una capa de seguridad sólida en nuestra API.
<br>

El **Back-end** se encontrará en la carpeta ./Backend
```bash
cd .\Backend
```
+ Se recomienda crear un entorno virtual con python
```bash
py -m venv .venv
```
(.venv se puede remplazar por el nombre que tú quieras)
+ Para activar el entorno virtual en windows:
```bash
.\.venv\Scripts\activate
```
+ Una vez dentro del entorno virtual, es necesario instalar todas las dependencias que estan dentro de requierements.txt
```bash
pip install -r requirements.txt
```
+ Y por último inicializar el servidor django
```
py manage.py runserver
```

## 1.2. Front-end

Para definir las tecnologías que utilizaremos en el front-end de nuestro proyecto, hemos considerado varios factores clave, incluyendo velocidad, modularidad y compatibilidad. Después de una cuidadosa evaluación, hemos decidido utilizar React como nuestra biblioteca de desarrollo front-end.

![React](https://img.shields.io/badge/React-18.2-blue)

**React** se ha convertido en una elección muy popular en la comunidad de desarrollo web por varias razones:

1. **Rendimiento**: React utiliza un sistema de virtual DOM que permite actualizaciones eficientes y rápidas de la interfaz de usuario, minimizando el tiempo de carga y mejorando la velocidad de respuesta.
<br>

2. **Modularidad**: React se basa en componentes, lo que facilita la creación y el mantenimiento de interfaces de usuario complejas. Los componentes son unidades independientes que pueden reutilizarse en todo el proyecto.
<br>

3. **Gran comunidad y ecosistema**: React tiene una comunidad activa y un ecosistema de bibliotecas y herramientas que lo respaldan. Esto significa que podemos acceder a una amplia variedad de recursos y soluciones para acelerar nuestro desarrollo.
<br>

4. **Compatibilidad**: React es compatible con una variedad de bibliotecas y herramientas, lo que nos brinda flexibilidad para integrar otras tecnologías que puedan ser necesarias en el proyecto.

Es importante mencionar que ante la necesidad de la creación de graficos e informacion matemática entonces es posible que se agregen tecnologías como **Plotly o Streamlit** 

![Streamlit](https://img.shields.io/badge/Streamlit-1.27.0-orange)
![Plotly](https://img.shields.io/badge/Plotly-5.17.0-lightblue)

---

# 2. Google Cloud

## 2.1. Google Cloud Storage

### 2.1.1. Introducción

Google Cloud Storage es un servicio de almacenamiento en la nube que permite almacenar y acceder a datos en la infraestructura de Google. Este README proporciona una guía básica para empezar a trabajar con Google Cloud Storage.

### 2.1.2. Configuración inicial

1. **Crear una cuenta de Google Cloud Platform (GCP)**:
   Si no tienes una cuenta, crea una en [Google Cloud Platform](https://cloud.google.com/).
   <br>

2. **Crear un proyecto en GCP**:
   Accede al [Console de GCP](https://console.cloud.google.com/), crea un proyecto nuevo y selecciona una ubicación para tu proyecto.
   <br>

3. **Habilitar Google Cloud Storage**:
   En el menú de navegación, ve a "Almacenamiento" > "Cloud Storage" y habilita el servicio.
   <br>

4. **Configurar autenticación**:
   Configura la autenticación y autorización según tus necesidades. Puedes usar IAM para administrar permisos de acceso.

### 2.1.3. Uso básico

- **Crear un bucket**:
    Un bucket es un contenedor para almacenar tus datos en Google Cloud Storage.
    1. Accede al [Console de GCP](https://console.cloud.google.com/).
    2. Ve a "Almacenamiento" > "Cloud Storage".
    3. Haz clic en "Crear balde".
    4. Sigue las instrucciones para configurar el bucket.
    <br>

- **Subir archivos a un bucket**:
    1. Accede al [Console de GCP](https://console.cloud.google.com/).
    2. Ve a "Almacenamiento" > "Cloud Storage" > "Explorador".
    3. Haz clic en el bucket al que quieres subir archivos.
    4. Haz clic en "Cargar archivos" y selecciona los archivos que desees cargar.
    <br>

- **Acceder a archivos desde un bucket**:
    Puedes acceder a tus archivos usando la [consola de GCP](https://console.cloud.google.com/), la [API de Google Cloud Storage](https://cloud.google.com/storage/docs/json_api) o herramientas de terceros.
    <br>

- **Administrar permisos**:
    Utiliza IAM para gestionar los permisos de acceso a tus buckets y objetos en Google Cloud Storage. Puedes otorgar permisos a usuarios, grupos y servicios.
    <br>

- **Recursos adicionales**:
  - [Documentación oficial de Google Cloud Storage](https://cloud.google.com/storage/docs)
  - [Guía de inicio rápido de Google Cloud Storage](https://cloud.google.com/storage/docs/quickstart-console)
  <br>


## 2.2. Google Cloud Functions

### 2.2.1. Introducción

Google Cloud Functions es un servicio sin servidor que permite ejecutar código en respuesta a eventos en la infraestructura de Google Cloud. Esta guía te ayudará a comenzar a trabajar con Google Cloud Functions utilizando Python y cómo escribir y desplegar código desde tu entorno local.

### 2.2.2. Configuración inicial

1. **Crear una cuenta de Google Cloud Platform (GCP)**:
   Si no tienes una cuenta, crea una en [Google Cloud Platform](https://cloud.google.com/).

2. **Crear un proyecto en GCP**:
   Accede al [Console de GCP](https://console.cloud.google.com/), crea un proyecto nuevo y selecciona una ubicación para tu proyecto.

3. **Habilitar Google Cloud Functions**:
   En el menú de navegación, ve a "Computación" > "Cloud Functions" y habilita el servicio.

4. **Configurar la CLI de Google Cloud**:
   Instala la [Google Cloud SDK](https://cloud.google.com/sdk) en tu entorno local y autentica tu cuenta con `gcloud auth login`.

5. **Instalar las herramientas necesarias para Python**:
   Asegúrate de tener Python instalado en tu sistema. Luego, instala las herramientas necesarias con pip:
   ```bash
   pip install functions-framework
   ```

### 2.2.3. Uso básico

- **Escribir una función de Python**
  <br>

  1. **Crear un directorio para tu proyecto**:
     Crea un directorio para tu proyecto y colócate en él:
     ```bash
     mkdir mi_proyecto
     cd mi_proyecto
     ```

  2. **Crear un archivo Python para tu función**:
     Crea un archivo llamado `main.py` y escribe tu función en él. Por ejemplo:
     ```python
     def hello_world(request):
         return '¡Hola, mundo!'
     ```

  3. **Ejecutar la función localmente**:
     Utiliza `functions-framework` para ejecutar la función en tu entorno local:
     ```bash
     functions-framework --target=hello_world
     ```

- **Desplegar la función a Google Cloud Functions**
  <br>

  1. **Desplegar la función**:
     Utiliza `gcloud` para desplegar tu función a Google Cloud Functions:
     ```bash
     gcloud functions deploy hello_world \
       --runtime python310 \
       --trigger-http \
       --allow-unauthenticated
     ```

  2. **Acceder a la función desplegada**:
     Una vez desplegada, podrás acceder a tu función a través de la URL proporcionada por Google Cloud Functions.
     <br>

- **Administración y monitoreo**:
  Utiliza la [Consola de Google Cloud](https://console.cloud.google.com/functions) para administrar y monitorear tus funciones. Puedes ver registros, establecer disparadores, configurar permisos, etc.
  <br>

- **Recursos adicionales**
  - [Documentación oficial de Google Cloud Functions con Python](https://cloud.google.com/functions/docs/quickstart-python)
  - [Referencia de la CLI de Google Cloud Functions](https://cloud.google.com/sdk/gcloud/reference/functions)


## 2.3. Google Cloud Scheduler

- **Paso 1: Acceder a Google Cloud Scheduler**:
  1. Accede a [Google Cloud Console](https://console.cloud.google.com/).
  2. Selecciona tu proyecto.
<br>

- **Paso 2: Crear un trabajo programado**:
  1. En la barra lateral, selecciona "Scheduler" (Programador).
  2. Haz clic en "Crear Trabajo Programado".
     1. **Nombre del trabajo programado**: Asigna un nombre descriptivo para el trabajo programado.
     2. **Frecuencia**: Configura la frecuencia y el horario en el que deseas que se ejecute el trabajo programado. Utiliza la notación cron para definir el horario.
     3. **Zona horaria**: Selecciona la zona horaria en la que se ejecutará el trabajo programado.
     4. **Descripción**: Opcionalmente, proporciona una descripción del trabajo programado.
<br>

- **Paso 3: Configurar la acción**:
  1. En la sección "Objetivo", selecciona "Pub/Sub".
  2. **Tema**: Selecciona un tema de Pub/Sub existente o crea uno nuevo. Este tema será el mecanismo a través del cual se invocará tu función.
  3. **Cuerpo del mensaje**: Puedes especificar un cuerpo del mensaje si es necesario para tu función. Por defecto, es posible que no necesites cambiar esto.
<br>

- **Paso 4: Crear el trabajo programado**:
  Haz clic en "Crear" para crear el trabajo programado con la configuración especificada.
<br>

- **Paso 5: Configurar la función para ser invocada**:
    1. Accede a la página de [Google Cloud Functions](https://console.cloud.google.com/functions).
    2. Selecciona la función que deseas que se ejecute cuando se dispare el trabajo programado.
    3. Haz clic en "Editar" para modificar la función.
    4. En la sección "Desencadenadores", haz clic en "Agregar desencadenador".
    5. Selecciona "Pub/Sub" como el tipo de desencadenador.
    6. **Tema**: Ingresa el nombre del tema de Pub/Sub que especificaste en la configuración del trabajo programado.
<br>

- **Paso 6: Probar y verificar**:
  1. Espera a que el trabajo programado se active de acuerdo con la frecuencia que especificaste.
  2. Verifica que la función se esté ejecutando correctamente a través del registro de funciones o cualquier otro mecanismo que hayas implementado para la función.

