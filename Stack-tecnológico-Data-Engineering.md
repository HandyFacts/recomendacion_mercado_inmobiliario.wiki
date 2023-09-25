# Definición del stack tecnológico a usar y justificación
En primera instancia, la tecnología predominante será **Django**, un framework open source escrito en **Python** basado en el Modelo-Vista-Controlador (MVC). Hemos elegido Django como el corazón de nuestro stack tecnológico por varias razones:
### <u>Back-end<u/>
![Django](https://img.shields.io/badge/Django-4.2.5-green)
![Python](https://img.shields.io/badge/Python-3.11.5-blue)
![DjangoRestFramework](https://img.shields.io/badge/DjangoRestFramework-3.14-red)

1. **Productividad y facilidad de desarrollo**: Django es conocido por su enfoque en la productividad y su capacidad para acelerar el proceso de desarrollo. Su sistema de administración de bases de datos, su enrutamiento de URL y su motor de plantillas integrado simplifican muchas tareas comunes de desarrollo web.
2. **Robustez y seguridad**: Django ofrece una amplia gama de características de seguridad incorporadas, lo que lo convierte en una elección sólida para aplicaciones que manejan datos sensibles. La comunidad de Django también está comprometida con la identificación y corrección de vulnerabilidades de seguridad.
3. **Escalabilidad**: Django es escalable y se ha utilizado en una variedad de proyectos, desde pequeñas aplicaciones hasta grandes sitios web de alto tráfico. Esto nos brinda la flexibilidad para adaptarnos a las necesidades cambiantes del proyecto a medida que crece.
4. **Gran comunidad y documentación**: La comunidad de Django es activa y apasionada, lo que significa que podemos encontrar una gran cantidad de recursos, bibliotecas y soluciones disponibles. Además, la documentación oficial es extensa y de alta calidad.
5. **API robusta y flexible**: DjangoRestFramework nos permite diseñar APIs RESTful de manera sencilla y eficiente. Esto es esencial para nuestra aplicación, ya que queremos ofrecer un servicio web que sea altamente consumible y pueda interactuar con diversas plataformas y clientes.
6. **Serialización y validación de datos**: DjangoRestFramework incluye potentes herramientas para la serialización y validación de datos, lo que facilita la gestión de datos entrantes y salientes en nuestra aplicación.
7. **Autenticación y autorización**: DjangoRestFramework proporciona sólido soporte para autenticación y autorización, lo que nos permite implementar una capa de seguridad sólida en nuestra API.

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

### <u>Front-end<u/>

Para definir las tecnologías que utilizaremos en el front-end de nuestro proyecto, hemos considerado varios factores clave, incluyendo velocidad, modularidad y compatibilidad. Después de una cuidadosa evaluación, hemos decidido utilizar React como nuestra biblioteca de desarrollo front-end.

![React](https://img.shields.io/badge/React-18.2-blue)

**React** se ha convertido en una elección muy popular en la comunidad de desarrollo web por varias razones:

1. **Rendimiento**: React utiliza un sistema de virtual DOM que permite actualizaciones eficientes y rápidas de la interfaz de usuario, minimizando el tiempo de carga y mejorando la velocidad de respuesta.

2. **Modularidad**: React se basa en componentes, lo que facilita la creación y el mantenimiento de interfaces de usuario complejas. Los componentes son unidades independientes que pueden reutilizarse en todo el proyecto.

3. **Gran comunidad y ecosistema**: React tiene una comunidad activa y un ecosistema de bibliotecas y herramientas que lo respaldan. Esto significa que podemos acceder a una amplia variedad de recursos y soluciones para acelerar nuestro desarrollo.

4. **Compatibilidad**: React es compatible con una variedad de bibliotecas y herramientas, lo que nos brinda flexibilidad para integrar otras tecnologías que puedan ser necesarias en el proyecto.

Es importante mencionar que ante la necesidad de la creación de graficos e informacion matemática entonces es posible que se agregen tecnologías como **Plotly o Streamlit** 

![Streamlit](https://img.shields.io/badge/Streamlit-1.27.0-orange)
![Plotly](https://img.shields.io/badge/Plotly-5.17.0-lightblue)