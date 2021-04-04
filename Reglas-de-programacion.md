## Reglas de controladores
* En los controladores solo se deben crear variables para el envío de información.
* Cuando se desee guardar algo en la base de datos se debe llamar el método `validate()` del objeto que le corresponde.
* Todo controlador le debe corresponder una ruta.
* Al principio de todo archivo de controlador debe estar la etiqueta `<?php` y esta no se debe cerrar al final del archivo.
* Siempre que se deba enviar información a la vista se debe enviar en una variable llamada `$data`.