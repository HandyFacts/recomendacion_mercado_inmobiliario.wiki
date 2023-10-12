# Modelos

## Modelo 1: Predicción de Precios de Inmuebles

Este proyecto se enfoca en desarrollar un modelo de predicción de precios de inmuebles utilizando algoritmos de regresión basados en árboles de decisión, específicamente XGBoost. El objetivo es analizar las características más influyentes a la hora de determinar el precio de un inmueble con un alto nivel de precisión.

## Metodología

### Origen de los Datos
Los datos utilizados en este proyecto se obtienen de la API [Real Estate](https://rapidapi.com/datascraper/api/us-real-estate/). Para obtener información sobre propiedades en venta y vendidas en los Estados Unidos, se utilizan dos endpoints principales:

1. /v3/for-sale: Este endpoint proporciona información sobre las 42 propiedades más recientemente publicadas en las 282 ciudades de los Estados Unidos.

2. /sold-homes: Este endpoint ofrece datos sobre las 42 propiedades más recientemente vendidas en cada estado de los Estados Unidos.

### Construcción del Conjunto de Datos

Para construir un conjunto de datos adecuado para el entrenamiento del modelo, se siguen los siguientes pasos:

1. Del conjunto de datos obtenido a través del endpoint /v3/for-sale, se filtran las propiedades que ya han sido vendidas.

2. De las propiedades previamente vendidas, se excluyen aquellas que ya están presentes en el conjunto de datos obtenido a través del endpoint /sold-homes. Esto se hace para evitar duplicación de datos y garantizar que el conjunto de datos de entrenamiento sea lo más completo posible.

3. El conjunto de datos resultante se somete a un proceso de transformación que incluye la codificación de características relevantes, de modo que sea compatible con el modelo.

### Entrenamiento del Modelo

Una vez que se ha preparado el conjunto de datos, se procede al entrenamiento del modelo. Esto incluye los siguientes pasos:

1. Realización de validación cruzada para determinar los hiperparámetros óptimos del modelo XGBoost.

2. Entrenamiento del modelo con el conjunto de datos preparado.

3. Guardado del modelo entrenado en un archivo .joblib para su posterior uso.

## Uso del Modelo

Una vez que el modelo ha sido entrenado y guardado, puede ser utilizado para predecir los precios de inmuebles basándose en las características proporcionadas como entrada. Esto puede ser útil en aplicaciones de tasación, análisis de mercado inmobiliario y toma de decisiones relacionadas con bienes raíces.

## Requisitos

Asegúrese de tener instaladas las siguientes bibliotecas y dependencias en su entorno de desarrollo:

- Python 3.x
- Bibliotecas de ciencia de datos como pandas, numpy y scikit-learn.
- XGBoost
- La API de [Real Estate](https://rapidapi.com/datascraper/api/us-real-estate/).

## Ejemplo de Uso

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
## Contribuciones

Si desea contribuir a este proyecto, le animamos a realizar cambios y mejoras. Puede crear solicitudes de extracción y proponer nuevas características o correcciones de errores.





