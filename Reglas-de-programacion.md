## Reglas de programacion controladores
* En los controladores solo se deben crear variables para el envío de información.
* Cuando se desee guardar algo en la base de datos se debe llamar el método `validate()` del objeto que le corresponde.
* Todo controlador le debe corresponder una ruta.
* Al principio de todo archivo de controlador debe estar la etiqueta `<?php` y esta no se debe cerrar al final del archivo.
* Siempre que se deba enviar información a la vista se debe enviar en una variable llamada `$data`.

## Reglas de programacion rutas
* Todas las rutas deben ser definidas en el siguiente formato
`Route::type('ruta/deseada', "App\Http\Controllers\NombreArchivo@metodo")->name('Nombre.Metodo');`

 Donde `type `puede ser cualquier request tipo http(`GET`, `POST`, `PUT`, etc...).
* Todas las rutas deben estar vinculadas a un controlador.
* Un controlador no puede estar vinculado a dos rutas diferentes.
## Reglas de programacion modelos
* Todos los modelos deben tener `getter()` y `setter()` para todos sus atributos.
* Todos los modelos deben tener el metodo `validate()`.
* Solo el método `validate()` puede guardar en la base de datos.
* Todas las tablas de base de datos deben ser iniciadas de manera automática con `Migrations/`.
* Al principio de todo archivo de controlador debe estar la etiqueta `<?php` y esta no se debe cerrar al final del archivo.

## Reglas de programacion vistas
* Toda vista debe extener `layouts.app`.
* Toda la lógica del archivo debe estar dentro de `@section`.
* Si el archivo usa `@section` su última línea del archivo debe ser `@endsection`.
* Solo debe tener lógica de `Blade`, `html` y `css`.
* Todas las vistas deben ser `Blade`.
* Nunca debe hacer texto quemado en el archivo, siempre debe ser con uso de lang.