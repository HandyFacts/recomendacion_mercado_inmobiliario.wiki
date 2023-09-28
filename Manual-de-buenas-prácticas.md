# Nomenclatura
<br>

- Nombres de archivo: snake case
- Nomenclatura de variables: snake case
- Nombre de carpetas o directorios: snake case
- Nombre de ramas del proyecto: snake case

**NOTA:**<br>
Snake Case: nombres descriptivos en minúscula separando las palabras con guion bajo "_".
<br>

# Convenciones

## Para creación asignación de ramas permanentes


principales:	main: principal del proyecto
		bugfix: correccion de errores
		dev: rama de desarrollo por cada area (develop)

por areas:	eng: rama de desarrollo para el equipo de data engineering
		sci: rama de desarrollo para el equipo de data science
		ana: rama de desarrollo para el equipo de data analysis

personales:	yuli: rama dentro del equipo de data engineering
		bere: rama dentro del equipo de data science
		adrian: rama dentro del equipo de data science
		lucas: rama dentro del equipo de data engineering
		ivan: rama dentro del equipo de data analysis


ramas del proyecto:	main		(rama protegida de eliminacion y de cambios)
			bugfix		(rama protegida de eliminacion y de cambios)

			dev_eng 	(rama protegida de eliminacion y de cambios)
			dev_eng_yuli	(rama protegida de eliminacion)
			dev_eng_lucas	(rama protegida de eliminacion)

			dev_sci 	(rama protegida de eliminacion y de cambios)
			dev_sci_bere	(rama protegida de eliminacion)
			dev_sci_adrian	(rama protegida de eliminacion)

			dev_ana 	(rama protegida de eliminacion y de cambios)
			dev_ana_ivan	(rama protegida de eliminacion)



REGLAS PARA ASIGNAR COMMITS

- Cada cambio debe ser independiente y debe estar asociado a un commit único
- No separar un mismo cambio en varios commits
- Cada commit debe hacer referencia a un issue previamente creado y discutido

- Titulo:
	- Indica la accion del commit (maximo 50 caracteres)
	- Inicia con un verbo en tiempo presente y la primera letra en minúsucla
	- No finalizar el título con punto final ni puntos suspensivos
	- TIP: el titulo del commit debe completar la frase "si aplico este commit entonces este commit..."
	- Lleva un prefijo que describe el tipo de commit

Prefijos del título (tipos de commit)
	- feat: agrega nuevas caracteristicas 
	- release: elimina características
	- fix: corrige errores 
	- docs: ajusta la documentación
	- perf: mejora el rendimiento
	- refactor: modifica el codigo. ej: cambio de nombre de variables o funciones)
	- style: cambia el formato del código (tabulaciones, espacions, etc; no afecta significado del codigo)
	- test: agrega pruebas adicionales o corrige pruebas existentes

- Cuerpo:
	- El mensaje debe llevar todo el contexto y la descripción necesaria (maximo 150 caracteres)
	- el footer: debe incluir el issue al que hace referencia. Ejemplo: Issue #1
	
- Ejemplo de estructura:

	<tipo>: <descripción del commit>		"titulo"
	
	[cuerpo del mensaje]				"Cuerpo del mensaje"
	
	[footer(s)]					"Cuerpo del mensaje"



REGLAS PARA LOS PULL REQUEST

- De la rama personal a la rama del equipo:
	- Cada PR debe resolver una única cosa y estar asociado a un único commit realizado en la rama
	- titulo del PR: el título del commit asociado
	- cuerpo del PR: el cuerpo del commit asociado
	- Después de crearlo completar los campos:
		- Reviewers: debe ser otro compañero de área
		- Assignees: asignarse uno mismo

- De la rama del equipo a la rama principal:
	- titulo del PR: <rama_principal> from <rama_equipo>
	- Cuerpo del PR: Resumen del desarrollo implementado desde el PR anterior
	- Después de crearlo completar los campos:
		- Reviewers: debe ser un compañero de otra área
		- Assignees: debe ser los miembros del mismo equipo