Guía de Estilo de Programación

Esta guía de estilo de programación está diseñada para establecer normas y prácticas para el desarrollo de proyectos utilizando Laravel 10.x y GitHub, con el objetivo de mantener un código limpio, legible y coherente en todo el proyecto. Se divide en dos secciones: las responsabilidades del arquitecto y las del desarrollador.

Para el arquitecto las responsabilidades son: Crear un repositorio público en GitHub, el arquitecto es responsable de iniciar un repositorio público en GitHub para el proyecto, Clonar el repositorio localmente y crear el proyecto Laravel 10, debe clonar el repositorio recién creado en su máquina local, crear un nuevo proyecto en Laravel 10 en la carpeta clonada y cmpartir el repositorio con los compañeros. El arquitecto asigna las tareas a los desarrolladores mediante la distribución de las clases.
Luego este debe analizar commits y pushes en el proyecto: el quitecto supervisará cada commit y push realizado en el proyecto.Se asegurará de que se sigan las reglas definidas por el equipo y podrá revertir a versiones anteriores si es necesario.

Para los desarroladores, estos deben realizar las tareas asignadas por el arquitecto.
Al desarrollar una nueva tarea, se debe crear una rama con la estructura "Feature/(número de tarea)/(nombre clave) donde se realiza la tarea.
Al terminar la tarea y antes de hacer el push, los desarrolladores deben ejecutar "/vendor/bin/pint/" para garantizar la calidad del código y su compatibilidad con Laravel. Luego de esto, los desarrolladores deben crear un draft pull request con el formato "[número de tarea] Feature/(nombre clave)". Este pull request será revisado por el arquitecto antes de su aprobación final.
