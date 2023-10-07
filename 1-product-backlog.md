 # Tabla de contenidos

- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Contexto](#1-contexto)
- [2. Propuesta](#2-propuesta)
- [3. Objetivos](#3-objetivos)
  - [3.1. Objetivo General](#31-objetivo-general)
  - [3.2. Objetivos específicos](#32-objetivos-específicos)
- [4. Alcance](#4-alcance)
  - [4.1. Entregables](#41-entregables)
  - [4.2. Funcionalidades de los entregables](#42-funcionalidades-de-los-entregables)
  - [4.3. Criterios de aceptación](#43-criterios-de-aceptación)
  - [4.4. Restricciones](#44-restricciones)
  - [4.5. Supuestos](#45-supuestos)
- [5. Modelos propuestos de ML](#5-modelos-propuestos-de-ml)
  - [5.1. Modelo 1: Modelo de proyección de tendencia](#51-modelo-1-modelo-de-proyección-de-tendencia)
  - [5.2. Modelo 2: Sistema de recomendación de propiedades](#52-modelo-2-sistema-de-recomendación-de-propiedades)
- [6. Indicadores de rendimiento (KPI's)](#6-indicadores-de-rendimiento-kpis)
  - [6.1. KPI 1: Incremento del Rendimiento de Inversiones](#61-kpi-1-incremento-del-rendimiento-de-inversiones)
  - [6.2. KPI 2: Índice de Concentración de Cartera](#62-kpi-2-índice-de-concentración-de-cartera)
  - [6.3. KPI 3: Eficacia Media en Predicciones](#63-kpi-3-eficacia-media-en-predicciones)
  - [6.4. KPI 4: Índice de Retorno de Inversión (ROI) en Predicciones](#64-kpi-4-índice-de-retorno-de-inversión-roi-en-predicciones)


# 1. Contexto

El mercado inmobiliario residencial en los Estados Unidos tiene un valor estimado de USD 2.53 mil millones en 2023, y se espera que alcance los USD 2.80 mil millones para 2028, con un crecimiento anual del 2.04% del 2023-2028. Esta cifra resalta la dinámica y la importancia económica del sector en el país. 


# 2. Propuesta

Nuestro trabajo es dar un servicio integral de asesoría inmobiliaria para ayudar a los clientes a tomar decisiones de inversión adecuadas y rentables, identificando características deseadas, evaluando el mercado y seleccionando inmuebles con potencial de revalorización. Se utilizará una metodología eficiente y se contarán con los recursos necesarios.


# 3. Objetivos

## 3.1. Objetivo General

Brindar un servicio de asesoría inmobiliaria integral para ayudar al cliente a realizar inversiones adecuadas y rentables, basadas en la identificación de las características deseadas por el cliente, la evaluación del mercado inmobiliario en Estados Unidos y la selección de inmuebles con potencial de revalorización.

## 3.2. Objetivos específicos

- Identificar las características más relevantes deseadas por el cliente para un inmueble, como tamaño, ubicación, número de habitaciones, etc.
- Evaluar el mercado inmobiliario en Estados Unidos: estudiar las tendencias, la oferta y la demanda, los precios, los tipos de propiedades disponibles, las ubicaciones.
- Identificar y seleccionar inmuebles que tengan un alto potencial de revalorización
- Presentar al cliente el listado de recomendados, resaltando tanto sus características relevantes como su valor real de mercado.
- Desarrollar una metodología de trabajo eficiente con cronograma, distribución de tareas y responsabilidades claras para asegurar la ejecución efectiva del proyecto de asesoría inmobiliaria.
- Obtener los recursos necesarios para llevar a cabo la asesoría inmobiliaria, garantizando que se cuente con los medios y herramientas adecuados.


# 4. Alcance

## 4.1. Entregables

1. Página web amigable que muestra un sistema de funcional de recomendación preciso y confiable.
2. Dashboards interactivos que evidencian los indicadores de rendimiento (KPIs) planteatos acompañados de algunos insigths relevantes en el contexto.
3. Documentación completa y detallada del proyecto.

## 4.2. Funcionalidades de los entregables

1. Mostrar en la web las 3 propiedades destacadas de la semana segun el mayor retorno calculado actual sin tener en cuenta el precio.  
    - NOTA: retorno = resta entre el valor estimado por el modelo y el valor real de la propiedad.
    <br>

2. Mostrar en la web el porcentaje calculado de retorno en 5 años basados en la proyeccion de incremento de la demanda.
   - NOTA 1: input pagina = caracteristicas casa
    - NOTA 2: output pagina = precio estimado actual + precio estimado actual * factor incremento debido a la demanda
    - NOTA 3: precio estimado = precio calculado por el modelo segun las caracteristicas de la propiedad y la tendencia actual del mercado.
    - NOTA 4: tendencia del mercado = tendencia de demanda del mercado en cuanto a la compra de propiedades
    <br>

3. Mostrar en la web las 3 propiedades destacadas disponibles de acuerdo a los criterios de busqueda.

## 4.3. Criterios de aceptación

- El proyecto se considerará finalizado cuando se cumplan los siguientes criterios:
- El producto final esté completamente funcional y se hayan superado exitosamente los tres sprints.
- La página web permita visualizar las recomendaciones de inversión de manera eficiente y precisa.
- Los dashboards muestren los datos relevantes de manera clara y comprensible.
- La documentación esté completa y sea fácil de entender.

## 4.4. Restricciones

- Los periodos de tiempo considerados en el análisis estarán sujetos a la disponibilidad de los datos recopilados.
- Las propiedades que se evalúan se encuentran dentro de USA.
- Los lugares evaluados se limitarán a nivel estatal, sin considerar ciudades o regiones específicas.
- No se tendrán en cuenta eventos que puedan tener un impacto drástico en los datos, como recesiones económicas o eventos anormales.

## 4.5. Supuestos

- El perfil del comprador al que se dirigirá el producto final es una persona dedicada a la compra para reventa, con experiencia en el sector inmobiliario.
- El contrato que se tenga con esa persona tendrá las siguientes características: el contrato es por tiempo de servicio y no será por consulta ni por número de propiedades sugeridas.

# 5. Modelos propuestos de ML
## 5.1. Modelo 1: Modelo de proyección de tendencia

Analiza el historial de demanda, que se refiere a la cantidad de ventas en el pasado, y utiliza esta información para proyectar la tendencia de demanda futura a lo largo de los próximos 5 años.

## 5.2. Modelo 2: Sistema de recomendación de propiedades

Analiza la correlación entre las características de una propiedad y su precio con el objetivo de identificar las características más influyentes en el valor de la propiedad. Esto permite comparar propiedades que comparten características similares y, a partir de esta información, proporcionar una recomendación del precio promedio para ese segmento específico de propiedades.

# 6. Indicadores de rendimiento (KPI's)

## 6.1. KPI 1: Incremento del Rendimiento de Inversiones

   - **Objetivo**:
   Lograr un incremento del 10% en el rendimiento de las inversiones en comparación con el período de los 5 años anteriores a la contratación de los servicios de Handy Facts, considerando que el rendimiento previo no excedía el 5% de la inversión. El objetivo es superar significativamente el rendimiento histórico y generar un crecimiento sostenible en las inversiones.

   - **Fórmula de aumento porcentual**:
   Aumento Porcentual = (Rendimiento Actual - Rendimiento Anterior) / Rendimiento Anterior * 100%

## 6.2. KPI 2: Índice de Concentración de Cartera

   - **Objetivo**:
   Garantizar que el índice de concentración de la cartera se mantenga por debajo de 0.5 durante el período de contratación.

   - **Fórmula para Índice de Concentración Cartera**:
   Índice de Concentración Cartera = Sumatoria de los Índices de Concentración por Estado / Número de Estados

   - **Fórmula para Índice de Concentración por Estado**:
  Índice de Concentración por Estado = Valor de los Inmuebles en el Estado / Valor Total de la Cartera

## 6.3. KPI 3: Eficacia Media en Predicciones

   - **Objetivo**:
   Garantizar una eficacia media en torno a 0.8. Este KPI evalúa la precisión del modelo al predecir el valor de venta de un inmueble en comparación con el valor real al que finalmente se vendió el inmueble.

   - **Fórmula para Eficacia por Transacción**:
   Eficacia por Transacción = (Valor Real de Venta - Valor Predicho por el Modelo) / Valor Real de Venta

   - **Fórmula para Eficacia Media**:
   Eficacia Media = Sumatoria de Eficacia / Número de Observaciones


## 6.4. KPI 4: Índice de Retorno de Inversión (ROI) en Predicciones

   - **Objetivo**:
   Evaluar el valor generado por el modelo de predicción en comparación con los recursos invertidos en su desarrollo y mantenimiento.

   - **Fórmula ROI**:
   ROI = (Beneficios Netos - Costos Totales) / Costos Totales * 100%
   
   - Mantener un ROI positivo indica rentabilidad.