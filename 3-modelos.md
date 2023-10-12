# Tabla de contenidos

- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Modelo 1: Predicción de la demanda](#1-modelo-1-predicción-de-la-demanda)
  - [1.1. Metodología](#11-metodología)
    - [1.1.1. Origen de los Datos](#111-origen-de-los-datos)
    - [1.1.2. Construcción del Conjunto de Datos](#112-construcción-del-conjunto-de-datos)
    - [1.1.3. Entrenamiento del Modelo](#113-entrenamiento-del-modelo)
  - [1.2. Uso del Modelo](#12-uso-del-modelo)
  - [1.3. Requisitos](#13-requisitos)
- [2. Modelo 2: Predicción de Precios de Inmuebles](#2-modelo-2-predicción-de-precios-de-inmuebles)
  - [2.1. Metodología](#21-metodología)
    - [2.1.1. Origen de los Datos](#211-origen-de-los-datos)
    - [2.1.2. Construcción del Conjunto de Datos](#212-construcción-del-conjunto-de-datos)
    - [2.1.3. Entrenamiento del Modelo](#213-entrenamiento-del-modelo)
  - [2.2. Uso del Modelo](#22-uso-del-modelo)
  - [2.3. Requisitos](#23-requisitos)
  - [2.4. Ejemplo de Uso](#24-ejemplo-de-uso)
  - [2.5. Contribuciones](#25-contribuciones)



# 1. Modelo 1: Predicción de la demanda

El modelo de predicción de la demanda tiene como objetivo estimar la cantidad de inmuebles que se comprarán en un período de 5 años. Para lograr esto, se utilizó el método autoarima para darle estacionalidad a los datos, ya que se encontró que no eran estacionales. Esta técnica nos ayudó a encontrar el modelo que mejor se ajusta a los datos del conjunto de datos.

## 1.1. Metodología

### 1.1.1. Origen de los Datos

Los datos utilizados fueron extraídos de la página web Zillow (https://www.zillow.com/research/data/). Estos datos están disponibles para estudiantes e investigadores, y el conjunto de datos utilizado proporciona una estimación del número de propiedades únicas vendidas durante el mes, teniendo en cuenta la latencia entre el momento en que se realizan las ventas y el momento en que se informan. Esto representa una aproximación de la demanda real o las ventas reales aproximadas de casas por estado en EEUU.

### 1.1.2. Construcción del Conjunto de Datos

Se realizaron algunos cambios mínimos en los datos encontrados, como la eliminación de columnas que no se utilizarían y la transformación de la forma en que se presentan las fechas, convirtiéndolas en filas para facilitar el uso del modelo de predicción. Además, se ajustó el formato de la columna de fechas para facilitar su procesamiento.

### 1.1.3. Entrenamiento del Modelo

Una vez que los datos estuvieron limpios, se procedió a:

- Escalar los datos.
- Dividir los datos en conjuntos de entrenamiento y prueba.
- Evaluar la estacionalidad de los datos.
- Buscar el modelo más adecuado utilizando métricas de rendimiento.
- Utilizar el modelo SARIMAX para entrenar los datos de entrenamiento.
- Evaluar el modelo utilizando los datos de prueba.

## 1.2. Uso del Modelo

Después de evaluar los datos, el modelo se puede utilizar para realizar predicciones de la demanda futura en un período de 5 años. Estas predicciones se guardarán en un archivo CSV para su posterior análisis de datos.

## 1.3. Requisitos

Asegúrese de tener instaladas las siguientes bibliotecas y dependencias en su entorno de desarrollo:

- Python 3.x
- Bibliotecas de ciencia de datos como pandas, numpy, statsmodels, matplotlib
- pmdarima


# 2. Modelo 2: Predicción de Precios de Inmuebles

Este proyecto se enfoca en desarrollar un modelo de predicción de precios de inmuebles utilizando algoritmos de regresión basados en árboles de decisión, específicamente XGBoost. El objetivo es analizar las características más influyentes a la hora de determinar el precio de un inmueble con un alto nivel de precisión.

## 2.1. Metodología

### 2.1.1. Origen de los Datos
Los datos utilizados en este proyecto se obtienen de la API [Real Estate](https://rapidapi.com/datascraper/api/us-real-estate/). Para obtener información sobre propiedades en venta y vendidas en los Estados Unidos, se utilizan dos endpoints principales:

1. /v3/for-sale: Este endpoint proporciona información sobre las 42 propiedades más recientemente publicadas en las 282 ciudades de los Estados Unidos.

2. /sold-homes: Este endpoint ofrece datos sobre las 42 propiedades más recientemente vendidas en cada estado de los Estados Unidos.

### 2.1.2. Construcción del Conjunto de Datos

Para construir un conjunto de datos adecuado para el entrenamiento del modelo, se siguen los siguientes pasos:

1. Del conjunto de datos obtenido a través del endpoint /v3/for-sale, se filtran las propiedades que ya han sido vendidas.

2. De las propiedades previamente vendidas, se excluyen aquellas que ya están presentes en el conjunto de datos obtenido a través del endpoint /sold-homes. Esto se hace para evitar duplicación de datos y garantizar que el conjunto de datos de entrenamiento sea lo más completo posible.

3. El conjunto de datos resultante se somete a un proceso de transformación que incluye la codificación de características relevantes, de modo que sea compatible con el modelo.

### 2.1.3. Entrenamiento del Modelo

Una vez que se ha preparado el conjunto de datos, se procede al entrenamiento del modelo. Esto incluye los siguientes pasos:

1. Realización de validación cruzada para determinar los hiperparámetros óptimos del modelo XGBoost.

2. Entrenamiento del modelo con el conjunto de datos preparado.

3. Guardado del modelo entrenado en un archivo .joblib para su posterior uso.

## 2.2. Uso del Modelo

Una vez que el modelo ha sido entrenado y guardado, puede ser utilizado para predecir los precios de inmuebles basándose en las características proporcionadas como entrada. Esto puede ser útil en aplicaciones de tasación, análisis de mercado inmobiliario y toma de decisiones relacionadas con bienes raíces.

## 2.3. Requisitos

Asegúrese de tener instaladas las siguientes bibliotecas y dependencias en su entorno de desarrollo:

- Python 3.x
- Bibliotecas de ciencia de datos como pandas, numpy y scikit-learn.
- XGBoost
- La API de [Real Estate](https://rapidapi.com/datascraper/api/us-real-estate/).

## 2.4. Ejemplo de Uso

```python
Importar las bibliotecas necesarias y el modelo entrenado
import joblib
import pandas as pd

Cargar el modelo desde el archivo .joblib
model = joblib.load('modelo_inmuebles.joblib')

Crear un DataFrame con las características del inmueble a predecir
data = pd.DataFrame({
    'caracteristica_1': [valor_1],
    'caracteristica_2': [valor_2],
    # Agregar más características según sea necesario
})

Realizar la predicción del precio
precio_predicho = model.predict(data)

print(f'Precio predicho del inmueble: ${precio_predicho[0]:.2f}')

```
## 2.5. Contribuciones

Si desea contribuir a este proyecto, le animamos a realizar cambios y mejoras. Puede crear solicitudes de extracción y proponer nuevas características o correcciones de errores.

