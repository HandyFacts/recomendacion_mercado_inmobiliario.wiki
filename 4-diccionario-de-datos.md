# Tabla de contenidos
- [Tabla de contenidos](#tabla-de-contenidos)
- [Bienvenida](#bienvenida)
- [1. Dataset "demanda\_dataset.csv"](#1-dataset-demanda_datasetcsv)
- [2. Dataset "Houses\_for\_sale"](#2-dataset-houses_for_sale)
- [3. Dataset "Houses\_sold"](#3-dataset-houses_sold)


# Bienvenida

¡Bienvenidos a la Wiki del Diccionario de Datos del Proyecto Inmobiliario de EE. UU.! Esta página es su puerta de entrada a la comprensión completa de los conjuntos de datos que estamos utilizando en nuestro emocionante proyecto de análisis de datos en el sector inmobiliario de Estados Unidos.

Aquí encontrarás descripciones detalladas de cada campo de nuestros datasets, lo que te permitirá navegar por los datos con confianza y aprovechar al máximo su potencial. Desde la ubicación geográfica hasta las características de las propiedades y los detalles de las transacciones, cada campo tiene un significado y un propósito específico.

Nuestro objetivo es brindarte la claridad y la orientación necesarias para que puedas explorar, analizar y extraer conocimientos valiosos de estos datos inmobiliarios. Ya seas un miembro de nuestro equipo de proyecto o un interesado en el análisis de datos inmobiliarios, esta Wiki será tu recurso confiable para comprender en profundidad nuestros conjuntos de datos.

¡Esperamos que encuentres esta información útil y que te sientas inspirado para explorar y descubrir información valiosa en el emocionante mundo del análisis de datos del sector inmobiliario de Estados Unidos!

# 1. Dataset "demanda_dataset.csv"

| Campo | Descripción                                           | Tipo de dato  |
| ----- | ----------------------------------------------------- | ------------- |
| DATE  | Fecha mensual en la que se registran (y se predicen) las ventas.      | date |
| AL    | Alabama: Cantidad de propiedades vendidas.            | int           |
| AR    | Arkansas: Cantidad de propiedades vendidas.           | int           |
| AZ    | Arizona: Cantidad de propiedades vendidas.            | int           |
| CA    | California: Cantidad de propiedades vendidas.         | int           |
| CO    | Colorado: Cantidad de propiedades vendidas.           | int           |
| CT    | Connecticut: Cantidad de propiedades vendidas.        | int           |
| FL    | Florida: Cantidad de propiedades vendidas.            | int           |
| GA    | Georgia: Cantidad de propiedades vendidas.            | int           |
| HI    | Hawái: Cantidad de propiedades vendidas.              | int           |
| IA    | Iowa: Cantidad de propiedades vendidas.               | int           |
| ID    | Idaho: Cantidad de propiedades vendidas.              | int           |
| IL    | Illinois: Cantidad de propiedades vendidas.           | int           |
| IN    | Indiana: Cantidad de propiedades vendidas.            | int           |
| KS    | Kansas: Cantidad de propiedades vendidas.             | int           |
| KY    | Kentucky: Cantidad de propiedades vendidas.           | int           |
| LA    | Luisiana: Cantidad de propiedades vendidas.           | int           |
| MA    | Massachusetts: Cantidad de propiedades vendidas.      | int           |
| MD    | Maryland: Cantidad de propiedades vendidas.           | int           |
| MI    | Míchigan: Cantidad de propiedades vendidas.           | int           |
| MN    | Minnesota: Cantidad de propiedades vendidas.          | int           |
| MO    | Misuri: Cantidad de propiedades vendidas.             | int           |
| NC    | Carolina del Norte: Cantidad de propiedades vendidas. | int           |
| NE    | Nebraska: Cantidad de propiedades vendidas.           | int           |
| NM    | Nuevo México: Cantidad de propiedades vendidas.       | int           |
| NV    | Nevada: Cantidad de propiedades vendidas.             | int           |
| NY    | Nueva York: Cantidad de propiedades vendidas.         | int           |
| OH    | Ohio: Cantidad de propiedades vendidas.               | int           |
| OK    | Oklahoma: Cantidad de propiedades vendidas.           | int           |
| OR    | Oregón: Cantidad de propiedades vendidas.             | int           |
| PA    | Pensilvania: Cantidad de propiedades vendidas.        | int           |
| RI    | Rhode Island: Cantidad de propiedades vendidas.       | int           |
| SC    | Carolina del Sur: Cantidad de propiedades vendidas.   | int           |
| TN    | Tennessee: Cantidad de propiedades vendidas.          | int           |
| TX    | Texas: Cantidad de propiedades vendidas.              | int           |
| UT    | Utah: Cantidad de propiedades vendidas.               | int           |
| VA    | Virginia: Cantidad de propiedades vendidas.           | int           |
| WA    | Washington: Cantidad de propiedades vendidas.         | int           |
| WI    | Wisconsin: Cantidad de propiedades vendidas.          | int           |

<br>

# 2. Dataset "Houses_for_sale"

| Campo               | Descripción                                                                                                    | Tipo de Dato |
| ------------------- | -------------------------------------------------------------------------------------------------------------- | ------------ |
| property_id         | Identificador único de la propiedad.                                                                           | str          |
| lon                 | Longitud geográfica de la ubicación de la propiedad.                                                           | float        |
| lat                 | Latitud geográfica de la ubicación de la propiedad.                                                            | float        |
| postal_code         | Código postal de la ubicación de la propiedad.                                                                 | str          |
| state               | Estado en el que se encuentra la propiedad.                                                                    | str          |
| city                | Ciudad en la que se encuentra la propiedad.                                                                    | str          |
| state_code          | Código abreviado del estado.                                                                                   | str          |
| line                | Dirección de la propiedad.                                                                                     | str          |
| fips_code           | Código FIPS (Sistema de Información de Política Federal) para la ubicación de la propiedad.                    | str          |
| name                | Condado en el que se encuentra la propiedad.                                                                   | str          |
| is_new_construction | Indica si la propiedad es nueva construcción.                                                                  | bool         |
| is_plan             | Indica si la propiedad es un plan de construcción.                                                             | bool         |
| is_price_reduced    | Indica si el precio de la propiedad ha sido reducido.                                                          | bool         |
| is_foreclosure      | Indica si la propiedad está en proceso de ejecución hipotecaria.                                               | bool         |
| is_coming_soon      | Indica si la propiedad estará disponible próximamente.                                                         | bool         |
| is_contingent       | Indica si la venta está sujeta a ciertas condiciones que deben cumplirse antes de que la venta sea definitiva. | bool         |
| street_view_url     | URL para ver la vista de la calle de la propiedad.                                                             | str          |
| sqft                | Dimensión de la propiedad (dado en pies cuadrados).                                                                              | float        |
| baths               | Número de baños en la propiedad.                                                                               | int          |
| lot_sqft            | Dimensión del lote de la propiedad (dado en pies cuadrados).                                                                     | float        |
| year_built          | Año en que se construyó la propiedad.                                                                          | int          |
| garage              | Número de plazas de garaje en la propiedad.                                                                    | int          |
| stories             | Número de pisos o niveles en la propiedad.                                                                     | int          |
| beds                | Número de habitaciones en la propiedad.                                                                        | int          |
| type                | Tipo de propiedad (casa, apartamento, etc.).                                                                   | str          |
| primary_photo       | URL de la foto principal de la propiedad.                                                                      | str          |
| tags                | Etiquetas o características adicionales de la propiedad.                                                       | Lista de str |
| list_date           | Fecha de inclusión en la lista de propiedades.                                                                 | datetime     |
| photos              | URL de otras fotos disponibles de la propiedad.                                                                | str          |
| list_price          | Precio de lista de la propiedad.                                                                               | float        |
| listing_id          | Identificador único de la lista de la propiedad.                                                               | str          |
| primary             | Indica si esta es la lista principal de la propiedad.                                                          | bool         |
| status              | Estado actual de la propiedad (vendida, en venta, pendiente, etc.).                                            | str          |
| prediction          | Precio de venta estimado segun el modelo para una propiedad                                                    | float        |

<br>

# 3. Dataset "Houses_sold"

| Campo               | Descripción                                                                                 | Tipo de dato  |
| ------------------- | ------------------------------------------------------------------------------------------- | ------------- |
| property_id         | Identificador único de la propiedad.                                                        | str           |
| lon                 | Longitud geográfica de la ubicación de la propiedad.                                        | float         |
| lat                 | Latitud geográfica de la ubicación de la propiedad.                                         | float         |
| postal_code         | Código postal de la ubicación de la propiedad.                                              | str           |
| state               | Estado en el que se encuentra la propiedad.                                                 | str           |
| city                | Ciudad en la que se encuentra la propiedad.                                                 | str           |
| state_code          | Código abreviado del estado.                                                                | str           |
| line                | Dirección de la propiedad.                                                                  | str           |
| fips_code           | Código FIPS (Sistema de Información de Política Federal) para la ubicación de la propiedad. | str           |
| name                | Nombre o título de la propiedad.                                                            | str           |
| is_new_construction | Indica si la propiedad es nueva construcción.                                               | bool          |
| is_for_rent         | Indica si la propiedad está disponible para alquiler.                                       | bool          |
| is_contingent       | Indica si la propiedad está en contingencia.                                                | bool          |
| is_price_reduced    | Indica si el precio de la propiedad ha sido reducido.                                       | bool          |
| is_foreclosure      | Indica si la propiedad está en proceso de ejecución hipotecaria.                            | bool          |
| is_plan             | Indica si la propiedad es un plan de construcción.                                          | bool          |
| is_coming_soon      | Indica si la propiedad estará disponible próximamente.                                      | bool          |
| street_view_url     | URL para ver la vista de la calle de la propiedad.                                          | str           |
| year_built          | Año en que se construyó la propiedad.                                                       | int           |
| lot_sqft            | Dimensión del lote de la propiedad (dado en pies cuadrados).                                                  | float         |
| sqft                | Dimensión del área construída de la propiedad (dado en pies cuadrados).                                                           | float         |
| baths               | Número de baños en la propiedad.                                                            | int           |
| garage              | Número de plazas de garaje en la propiedad.                                                 | int           |
| stories             | Número de pisos o niveles en la propiedad.                                                  | int           |
| beds                | Número de habitaciones en la propiedad.                                                     | int           |
| type                | Tipo de propiedad (casa, apartamento, etc.).                                                | str           |
| primary_photo       | URL de la foto principal de la propiedad.                                                   | str           |
| tags                | Etiquetas o características adicionales de la propiedad.                                    | Lista de str     |
| status              | Estado actual de la propiedad (vendida, en venta, pendiente, etc.).                         | str           |
| list_date           | Fecha de inclusión en la lista de propiedades.                                              | datetime.date |
| list_price          | Precio de lista de la propiedad.                                                            | float         |
| photos              | URL de otras fotos disponibles de la propiedad.                                             | str           |
| listing_id          | Identificador único de la lista de la propiedad.                                            | str           |
