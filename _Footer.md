
# Google Cloud Storage - Guía de Uso

## Introducción

> - Google Cloud Storage es un servicio de almacenamiento en la nube que permite almacenar y acceder a datos en la infraestructura de Google. Este README proporciona una guía básica para empezar a trabajar con Google Cloud Storage.

## Configuración inicial

1. **Crear una cuenta de Google Cloud Platform (GCP)**:
   Si no tienes una cuenta, crea una en [Google Cloud Platform](https://cloud.google.com/).

2. **Crear un proyecto en GCP**:
   Accede al [Console de GCP](https://console.cloud.google.com/), crea un proyecto nuevo y selecciona una ubicación para tu proyecto.

3. **Habilitar Google Cloud Storage**:
   En el menú de navegación, ve a "Almacenamiento" > "Cloud Storage" y habilita el servicio.

4. **Configurar autenticación**:
   Configura la autenticación y autorización según tus necesidades. Puedes usar IAM para administrar permisos de acceso.

## Uso básico

### Crear un bucket

Un bucket es un contenedor para almacenar tus datos en Google Cloud Storage.

1. Accede al [Console de GCP](https://console.cloud.google.com/).
2. Ve a "Almacenamiento" > "Cloud Storage".
3. Haz clic en "Crear balde".
4. Sigue las instrucciones para configurar el bucket.

### Subir archivos a un bucket

1. Accede al [Console de GCP](https://console.cloud.google.com/).
2. Ve a "Almacenamiento" > "Cloud Storage" > "Explorador".
3. Haz clic en el bucket al que quieres subir archivos.
4. Haz clic en "Cargar archivos" y selecciona los archivos que desees cargar.

### Acceder a archivos desde un bucket

Puedes acceder a tus archivos usando la [consola de GCP](https://console.cloud.google.com/), la [API de Google Cloud Storage](https://cloud.google.com/storage/docs/json_api) o herramientas de terceros.

### Administrar permisos

Utiliza IAM para gestionar los permisos de acceso a tus buckets y objetos en Google Cloud Storage. Puedes otorgar permisos a usuarios, grupos y servicios.

## Recursos adicionales

- [Documentación oficial de Google Cloud Storage](https://cloud.google.com/storage/docs)
- [Guía de inicio rápido de Google Cloud Storage](https://cloud.google.com/storage/docs/quickstart-console)
