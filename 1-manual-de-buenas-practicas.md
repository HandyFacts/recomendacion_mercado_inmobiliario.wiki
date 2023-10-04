# Tabla de contenido

- [Tabla de contenido](#tabla-de-contenido)
- [1. Creación de Wikis](#1-creación-de-wikis)
- [2. Nomenclatura para nombres](#2-nomenclatura-para-nombres)
- [3. Creación y asignación de ramas](#3-creación-y-asignación-de-ramas)
- [4. Creación de commits](#4-creación-de-commits)
- [5. Creación de pull request](#5-creación-de-pull-request)

---

# 1. Creación de Wikis

El nombre de cada página en las wikis:
  - Debe tener como prefijo el número de la categoría a la que corresponda de la siguiente manera.
  Ej:
    - **1** = Marco Inicial
    - **2** = Data Engineering
    - **3** = Data Science
    - **4** = Data Analysis
    - **5** = Conceptos Generales
  
  - Se debe escribir todo en minúscula
  - No debe terminar en punto o puntos supensivos
  - No deberá tener tíldes

---

# 2. Nomenclatura para nombres

- Nombres de archivo: snake case
- Nomenclatura de variables: snake case
- Nombre de carpetas o directorios: snake case
- Nombre de ramas del proyecto: snake case

**NOTA**: Snake Case: nombres descriptivos en minúscula separando las palabras con guion bajo "_".

---

# 3. Creación y asignación de ramas

Clasificación por ramas principales:
  - **main**: principal del proyecto
  - **bugfix**: correccion de errores
  - **dev**: rama de desarrollo por cada area (develop)
  <br>

Clasificación por áreas:
  - **eng**: rama de desarrollo para el equipo de data engineering
  - **sci**: rama de desarrollo para el equipo de data science
  - **ana**: rama de desarrollo para el equipo de data analysis
  <br>

Clasificación por integrantes:
  - **yuli**: rama dentro del equipo de data engineering
  - **bere**: rama dentro del equipo de data science
  - **adrian**: rama dentro del equipo de data science
  - **lucas**: rama dentro del equipo de data engineering
  - **ivan**: rama dentro del equipo de data analysis
  <br>

Ramas permanentes del proyecto:
  - **main**: rama protegida de eliminación y de cambios
  - **bugfix**: rama protegida de eliminación y de cambios
  - **dev_eng**: rama protegida de eliminación y de cambios
  - **dev_eng_yuli**: rama protegida de eliminación
  - **dev_eng_lucas**: rama protegida de eliminación
  - **dev_sci**: rama protegida de eliminación y de cambios
  - **dev_sci_bere**: rama protegida de eliminación
  - **dev_sci_adrian**: rama protegida de eliminación
  - **dev_ana**: rama protegida de eliminación y de cambios
  - **dev_ana_ivan**: rama protegida de eliminación
<br>

*El objetivo de la creación de ramas es que cada integrante pueda modificar libremente sus archivos sin afectar todo el código. De esta manera se podrán ejecutar organizadamente y de manera sgura los **pull request** como solicitud de actualización de código. (ver sección de "pull request")*

---

# 4. Creación de commits

- Cada cambio debe ser independiente y debe estar asociado a un commit único.
- No separar un mismo cambio en varios commits.
- Cada commit debe hacer referencia a un issue previamente creado y discutido.
<br>

**Titulo**:
- Indica la acción del commit (máximo 50 caracteres)
- Inicia con un verbo en tiempo presente y la primera letra en minúscula
- No finalizar el título con punto final ni puntos suspensivos
- TIP: el titulo del commit debe completar la frase "si aplico este commit entonces este commit..."
- Lleva un prefijo que describe el tipo de commit.
<br>

**Prefijos del título**:
Define los tipos de commit
- **feat**: agrega nuevas caracteristicas 
- **release**: elimina características
- **fix**: corrige errores 
- **docs**: ajusta la documentación
- **perf**: mejora el rendimiento
- **refactor**: modifica el codigo. ej: cambio de nombre de variables o funciones
- **style**: cambia el formato del código (tabulaciones, espacions, etc; no afecta significado del codigo)
- **test**: agrega pruebas adicionales o corrige pruebas existentes> 
<br>

**Cuerpo**:
- El mensaje debe llevar todo el contexto y la descripción necesaria (máximo 150 caracteres)
- El footer: debe incluir el issue al que hace referencia. Ejemplo: Issue #1
<br>

**Ejemplo de estructura**:
> `<tipo>: <titulo descriptivo del commit>`
> 
> `[cuerpo del mensaje]`
>
> `[footer(s)]`

---

# 5. Creación de pull request

- Cada PR debe resolver una única cosa y estar asociado a un único commit realizado en la rama.

- **Titulo del PR**: 50 caracteres. Relacionado con el titulo del commit asociado (accion que realiza el commit).

- **Cuerpo del PR**: 150 caracteres. Relacionado a la descripcion del commit asociado (descripcion de la accion que realiza el commit).
<br>

- **Ejemplo de uso:**
  <br>

  - En la mañana descargo actualizaciones:
    1. **PR** *dev_ana* **from** *main*
    2. **PR** *dev_ana_ivan* **from** *dev_ana*
   <br>

  - En la noche subo actualizaciones:
    1. **PR** *dev_ana* **from** *dev_ana_ivan*
    2. **PR** *main* **from** *dev_ana*
   <br>

**NOTA IMPORTANTE**:

  1. No se deben hacer cambios directamente en las ramas main, dev_eng, dev_sci, dev_ana. 
   <br>

  2. Al final del día los cambios y actualizaciones personales deben quedar cargados a la rama main
<br>

  3. Antes  de cargar los cambios a la rama main primero deben ser cargados a la rama de equipo
<br>

  4.  Los cambios que realicen a las ramas de equipo deben ser consensuados con los compañeros de equipo
<br>

  5. Los cambios en estas ramas de equipo deberan ser cargados desde las ramas personales
<br>

  6. Para evitar conflictos en las ramas ninguno deberá trabajar desde la rama personal de otra persona ni alterar los archivos sin su consentimiento
<br>

  7. Dos personas no deberan modificar los mismos archivos simultaneamente. En caso de ser necesario primero debe modificarlos una persona y subir los cambios para que después la otra persona descargue esos cambios y realice las modificaciones que necesita.