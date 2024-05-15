# Guía de Estilo de Programación
Esta guía de estilo de programación establece las normas y prácticas para el correcto desarrollo de nuestro proyecto usando Laravel 10.x y GitHub. Su objetivo es mantener un código limpio, legible y coherente en todo el proyecto.

### Control de Calidad del Código:

* Después de haber realizado cambios en el código y antes de hacer un commit al repositorio de github, se debe ejecutar Laravel Pint para asegurar que el código cumpla con las reglas de estilo.

* Para esto debe ir a la terminal, navegar hasta el directorio raíz del proyecto y ejecutar el siguiente comando: ./vendor/bin/pint

* Con esto Laravel Pint analizará automáticamente los archivos del proyecto en busca de posibles violaciones de las reglas de estilo y en caso tal de encontar alguna realizará el cambio correspondiente.