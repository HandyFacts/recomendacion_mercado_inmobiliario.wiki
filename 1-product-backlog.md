# Tabla de contenidos

- [Tabla de contenidos](#tabla-de-contenidos)
- [1. Contexto](#1-contexto)
- [2. Propuesta](#2-propuesta)
- [3. Objetivos](#3-objetivos)
  - [3.1. Objetivo General](#31-objetivo-general)
  - [3.2. Objetivos específicos](#32-objetivos-específicos)
- [4. Alcance](#4-alcance)
  - [4.1. Entregables](#41-entregables)
  - [4.2. Características de los entregables](#42-características-de-los-entregables)
  - [4.3. Criterios de aceptación](#43-criterios-de-aceptación)
  - [4.4. Restricciones](#44-restricciones)
  - [4.5. Supuestos](#45-supuestos)
- [5. Indicadores de rendimiento (KPI's)](#5-indicadores-de-rendimiento-kpis)
  - [5.1. Incremento del Rendimiento de Inversiones](#51-incremento-del-rendimiento-de-inversiones)
  - [5.2. Índice de Concentración de Cartera](#52-índice-de-concentración-de-cartera)
  - [5.3. Eficacia Media en Predicciones](#53-eficacia-media-en-predicciones)
  - [5.4. Índice de Retorno de Inversión (ROI) en Predicciones](#54-índice-de-retorno-de-inversión-roi-en-predicciones)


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

- Sprint #1: Incluye los objetivos del proyecto, KPIs, repositorio y documentación.
- Sprint #2: Definición del stack tecnológico y configuración inicial.
- Sprint #3: Desarrollo del modelo de Machine Learning, implementación de dashboards y visualización de datos.

## 4.2. Características de los entregables

- Página web funcional y amigable para el usuario.
- Sistema de recomendación preciso y confiable.
- Dashboards interactivos para visualizar los datos relevantes.
- Documentación completa y detallada del proyecto.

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

# 5. Indicadores de rendimiento (KPI's)

## 5.1. Incremento del Rendimiento de Inversiones

   - **Objetivo**:
   Lograr un incremento del 10% en el rendimiento de las inversiones en comparación con el período de los 5 años anteriores a la contratación de los servicios de Handy Facts, considerando que el rendimiento previo no excedía el 5% de la inversión. El objetivo es superar significativamente el rendimiento histórico y generar un crecimiento sostenible en las inversiones.
  <br>

   - **Fórmula de aumento porcentual**:
   Aumento Porcentual = (Rendimiento Actual - Rendimiento Anterior) / Rendimiento Anterior * 100%
   <br>

## 5.2. Índice de Concentración de Cartera

   - **Objetivo**:
   Garantizar que el índice de concentración de la cartera se mantenga por debajo de 0.5 durante el período de contratación.
   <br>

   - **Fórmula para Índice de Concentración Cartera**:
   Índice de Concentración Cartera = Sumatoria de los Índices de Concentración por Estado / Número de Estados
   <br>

   - **Fórmula para Índice de Concentración por Estado**:
  Índice de Concentración por Estado = Valor de los Inmuebles en el Estado / Valor Total de la Cartera
  <br>

## 5.3. Eficacia Media en Predicciones

   - **Objetivo**:
   Garantizar una eficacia media en torno a 0.8. Este KPI evalúa la precisión del modelo al predecir el valor de venta de un inmueble en comparación con el valor real al que finalmente se vendió el inmueble.
   <br>

   - **Fórmula para Eficacia por Transacción**:
   Eficacia por Transacción = (Valor Real de Venta - Valor Predicho por el Modelo) / Valor Real de Venta
   <br>

   - **Fórmula para Eficacia Media**:
   Eficacia Media = Sumatoria de Eficacia / Número de Observaciones
   <br>

## 5.4. Índice de Retorno de Inversión (ROI) en Predicciones

   - **Objetivo**:
   Evaluar el valor generado por el modelo de predicción en comparación con los recursos invertidos en su desarrollo y mantenimiento.
   <br>

   - **Fórmula ROI**:
   ROI = (Beneficios Netos - Costos Totales) / Costos Totales * 100%
   <br>
   
   - Mantener un ROI positivo indica rentabilidad.