## Reglas de controladores
* En los controladores solo se deben crear variables para el envío de información.
* Cuando se desee guardar algo en la base de datos se debe llamar el método `validate()` del objeto que le corresponde.
* Todo controlador le debe corresponder una ruta.
* Al principio de todo archivo de controlador debe estar la etiqueta `<?php` y esta no se debe cerrar al final del archivo.
* Siempre que se deba enviar información a la vista se debe enviar en una variable llamada `$data`.

## Reglas de rutas
* Todos los modelos deben tener `getter()` y `setter()` para todos sus atributos.
* Todos los modelos deben tener el metodo `validate()`.
* Solo el método `validate()` puede guardar en la base de datos.
* Todas las tablas de base de datos deben ser iniciadas de manera automática con `Migrations/`.
* Al principio de todo archivo de controlador debe estar la etiqueta `<?php` y esta no se debe cerrar al final del archivo.