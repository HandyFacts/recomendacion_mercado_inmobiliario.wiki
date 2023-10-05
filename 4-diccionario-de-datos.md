# Tabla de contenidos
- [Tabla de contenidos](#tabla-de-contenidos)
- [Bienvenida](#bienvenida)
- [1. Dataset "demanda\_dataset.csv"](#1-dataset-demanda_datasetcsv)
- [2. Dataset "Houses\_for\_sale\_processed.csv"](#2-dataset-houses_for_sale_processedcsv)
- [3. Dataset "Houses\_sold\_processed.csv"](#3-dataset-houses_sold_processedcsv)


# Bienvenida

¡Bienvenidos a la Wiki del Diccionario de Datos del Proyecto Inmobiliario de EE. UU.! Esta página es su puerta de entrada a la comprensión completa de los conjuntos de datos que estamos utilizando en nuestro emocionante proyecto de análisis de datos en el sector inmobiliario de Estados Unidos.

Aquí encontrarás descripciones detalladas de cada campo de nuestros datasets, lo que te permitirá navegar por los datos con confianza y aprovechar al máximo su potencial. Desde la ubicación geográfica hasta las características de las propiedades y los detalles de las transacciones, cada campo tiene un significado y un propósito específico.

Nuestro objetivo es brindarte la claridad y la orientación necesarias para que puedas explorar, analizar y extraer conocimientos valiosos de estos datos inmobiliarios. Ya seas un miembro de nuestro equipo de proyecto o un interesado en el análisis de datos inmobiliarios, esta Wiki será tu recurso confiable para comprender en profundidad nuestros conjuntos de datos.

¡Esperamos que encuentres esta información útil y que te sientas inspirado para explorar y descubrir información valiosa en el emocionante mundo del análisis de datos del sector inmobiliario de Estados Unidos!

# 1. Dataset "demanda_dataset.csv"

| Campo | Descripción | Tipo de dato | Clave Primaria (PK) | Clave Foránea (FK) |
|-------|-------------|--------------|---------------------|--------------------|
| DATE  | Fecha mensual en la que se registran las ventas. | datetime.date | PK | - |
| AL    | Alabama: Cantidad de propiedades vendidas. | int | - | FK |
| AR    | Arkansas: Cantidad de propiedades vendidas. | int | - | FK |
| AZ    | Arizona: Cantidad de propiedades vendidas. | int | - | FK |
| CA    | California: Cantidad de propiedades vendidas. | int | - | FK |
| CO    | Colorado: Cantidad de propiedades vendidas. | int | - | FK |
| CT    | Connecticut: Cantidad de propiedades vendidas. | int | - | FK |
| FL    | Florida: Cantidad de propiedades vendidas. | int | - | FK |
| GA    | Georgia: Cantidad de propiedades vendidas. | int | - | FK |
| HI    | Hawái: Cantidad de propiedades vendidas. | int | - | FK |
| IA    | Iowa: Cantidad de propiedades vendidas. | int | - | FK |
| ID    | Idaho: Cantidad de propiedades vendidas. | int | - | FK |
| IL    | Illinois: Cantidad de propiedades vendidas. | int | - | FK |
| IN    | Indiana: Cantidad de propiedades vendidas. | int | - | FK |
| KS    | Kansas: Cantidad de propiedades vendidas. | int | - | FK |
| KY    | Kentucky: Cantidad de propiedades vendidas. | int | - | FK |
| LA    | Luisiana: Cantidad de propiedades vendidas. | int | - | FK |
| MA    | Massachusetts: Cantidad de propiedades vendidas. | int | - | FK |
| MD    | Maryland: Cantidad de propiedades vendidas. | int | - | FK |
| MI    | Míchigan: Cantidad de propiedades vendidas. | int | - | FK |
| MN    | Minnesota: Cantidad de propiedades vendidas. | int | - | FK |
| MO    | Misuri: Cantidad de propiedades vendidas. | int | - | FK |
| NC    | Carolina del Norte: Cantidad de propiedades vendidas. | int | - | FK |
| NE    | Nebraska: Cantidad de propiedades vendidas. | int | - | FK |
| NM    | Nuevo México: Cantidad de propiedades vendidas. | int | - | FK |
| NV    | Nevada: Cantidad de propiedades vendidas. | int | - | FK |
| NY    | Nueva York: Cantidad de propiedades vendidas. | int | - | FK |
| OH    | Ohio: Cantidad de propiedades vendidas. | int | - | FK |
| OK    | Oklahoma: Cantidad de propiedades vendidas. | int | - | FK |
| OR    | Oregón: Cantidad de propiedades vendidas. | int | - | FK |
| PA    | Pensilvania: Cantidad de propiedades vendidas. | int | - | FK |
| RI    | Rhode Island: Cantidad de propiedades vendidas. | int | - | FK |
| SC    | Carolina del Sur: Cantidad de propiedades vendidas. | int | - | FK |
| TN    | Tennessee: Cantidad de propiedades vendidas. | int | - | FK |
| TX    | Texas: Cantidad de propiedades vendidas. | int | - | FK |
| UT    | Utah: Cantidad de propiedades vendidas. | int | - | FK |
| VA    | Virginia: Cantidad de propiedades vendidas. | int | - | FK |
| WA    | Washington: Cantidad de propiedades vendidas. | int | - | FK |
| WI    | Wisconsin: Cantidad de propiedades vendidas. | int | - | FK |

# 2. Dataset "Houses_for_sale_processed.csv"

| Campo               | Descripción                                                      | Tipo de Dato          |
|---------------------|------------------------------------------------------------------|-----------------------|
| property_id         | Identificador único de la propiedad.                             | int                   |
| lon                 | Longitud geográfica de la ubicación de la propiedad.             | float                 |
| lat                 | Latitud geográfica de la ubicación de la propiedad.             | float                 |
| postal_code         | Código postal de la ubicación de la propiedad.                   | str                   |
| state               | Estado en el que se encuentra la propiedad.                      | str                   |
| city                | Ciudad en la que se encuentra la propiedad.                      | str                   |
| state_code          | Código abreviado del estado.                                     | str                   |
| line                | Dirección de la propiedad.                                       | str                   |
| fips_code           | Código FIPS (Sistema de Información de Política Federal) para la ubicación de la propiedad. | int |
| name                | Condado en el que se encuentra la propiedad.                     | str                   |
| is_new_construction | Indica si la propiedad es nueva construcción.                    | bool                  |
| is_plan             | Indica si la propiedad es un plan de construcción.               | bool                  |
| is_price_reduced    | Indica si el precio de la propiedad ha sido reducido.            | bool                  |
| is_foreclosure      | Indica si la propiedad está en proceso de ejecución hipotecaria. | bool                  |
| is_coming_soon      | Indica si la propiedad estará disponible próximamente.           | bool                  |
| is_contingent       | Indica si la venta está sujeta a ciertas condiciones que deben cumplirse antes de que la venta sea definitiva. | bool |
| street_view_url     | URL para ver la vista de la calle de la propiedad.               | str                   |
| sqft                | Metraje cuadrado de la propiedad.                                | float                 |
| baths               | Número de baños en la propiedad.                                 | float                 |
| lot_sqft            | Metraje cuadrado del lote de la propiedad.                       | float                 |
| year_built          | Año en que se construyó la propiedad.                            | int                   |
| garage              | Número de plazas de garaje en la propiedad.                      | int                   |
| stories             | Número de pisos o niveles en la propiedad.                       | int                   |
| beds                | Número de habitaciones en la propiedad.                          | int                   |
| type                | Tipo de propiedad (casa, apartamento, etc.).                     | str                   |
| primary_photo       | URL de la foto principal de la propiedad.                        | str                   |
| tags                | Etiquetas o características adicionales de la propiedad.         | Lista de str          |
| list_date           | Fecha de inclusión en la lista de propiedades.                   | datetime.datetime     |
| photos              | URL de otras fotos disponibles de la propiedad.                  | int                   |
| list_price          | Precio de lista de la propiedad.                                 | float                 |
| listing_id          | Identificador único de la lista de la propiedad.                | int                   |
| primary             | Indica si esta es la lista principal de la propiedad.            | bool                  |
| status              | Estado actual de la propiedad (vendida, en venta, pendiente, etc.). | str                 |

# 3. Dataset "Houses_sold_processed.csv"

| Campo              | Descripción                                                                                   | Tipo de Datos en Python     |
|--------------------|-----------------------------------------------------------------------------------------------|-----------------------------|
| property_id        | Identificador único de la propiedad.                                                          | int                         |
| lon                | Longitud geográfica de la ubicación de la propiedad.                                           | float                       |
| lat                | Latitud geográfica de la ubicación de la propiedad.                                            | float                       |
| postal_code        | Código postal de la ubicación de la propiedad.                                                 | str                         |
| state              | Estado en el que se encuentra la propiedad.                                                    | str                         |
| city               | Ciudad en la que se encuentra la propiedad.                                                    | str                         |
| state_code         | Código abreviado del estado.                                                                   | str                         |
| line               | Dirección de la propiedad.                                                                     | str                         |
| fips_code          | Código FIPS (Sistema de Información de Política Federal) para la ubicación de la propiedad.    | int                         |
| name               | Nombre o título de la propiedad.                                                               | str                         |
| is_new_construction| Indica si la propiedad es nueva construcción.                                                  | bool                        |
| is_for_rent        | Indica si la propiedad está disponible para alquiler.                                          | bool                        |
| is_contingent      | Indica si la propiedad está en contingencia.                                                    | bool                        |
| is_price_reduced   | Indica si el precio de la propiedad ha sido reducido.                                           | bool                        |
| is_foreclosure     | Indica si la propiedad está en proceso de ejecución hipotecaria.                                | bool                        |
| is_plan            | Indica si la propiedad es un plan de construcción.                                              | bool                        |
| is_coming_soon     | Indica si la propiedad estará disponible próximamente.                                          | bool                        |
| street_view_url    | URL para ver la vista de la calle de la propiedad.                                              | str                         |
| year_built         | Año en que se construyó la propiedad.                                                           | int                         |
| lot_sqft           | Metraje cuadrado del lote de la propiedad.                                                      | float                       |
| sqft               | Metraje cuadrado de la propiedad.                                                               | float                       |
| baths              | Número de baños en la propiedad.                                                               | float                       |
| garage             | Número de plazas de garaje en la propiedad.                                                     | int                         |
| stories            | Número de pisos o niveles en la propiedad.                                                      | int                         |
| beds               | Número de habitaciones en la propiedad.                                                         | int                         |
| type               | Tipo de propiedad (casa, apartamento, etc.).                                                    | str                         |
| primary_photo      | URL de la foto principal de la propiedad.                                                       | str                         |
| tags               | Etiquetas o características adicionales de la propiedad.                                        | List[str]                   |
| status             | Estado actual de la propiedad (vendida, en venta, pendiente, etc.).                              | str                         |
| list_date          | Fecha de inclusión en la lista de propiedades.                                                  | datetime.date               |
| list_price         | Precio de lista de la propiedad.                                                               | float                       |
| photos             | URL de otras fotos disponibles de la propiedad.                                                  | int                         |
| listing_id         | Identificador único de la lista de la propiedad.                                                | int                         |
