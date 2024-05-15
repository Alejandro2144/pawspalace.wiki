### Controladores
* Evite utilizar directamente funciones de salida como echo o print.
* Separe las operaciones CRUD en métodos individuales dentro del controlador (por ejemplo, save, update, delete, etc.).
* Evite la generación de vistas directamente en los métodos del controlador. En su lugar, devuelve datos y deja que las vistas se encarguen de la presentación

### Modelos
* Agregue comentarios descriptivos sobre los atributos en la definición de tu modelo para proporcionar una guía clara sobre su propósito y significado
* Los nombres de los modelos deben seguir el estándar de nomenclatura de Laravel, utilizando CamelCase y singular para el nombre del modelo (ejemplo: User, Post, Product).
* Define explícitamente las propiedades $fillable o $guarded en tus modelos, esto para controlar qué campos se pueden asignar en masa o proteger contra la asignación en masa, respectivamente.
* Define claramente las relaciones con otros modelos utilizando los métodos proporcionados por Eloquent, como belongsTo(), hasMany(), belongsToMany(), etc.
* En lugar de acceder directamente a los atributos del modelo, define métodos de acceso y establecimiento (getters y setters) para interactuar con ellos.

### Vistas
* Todas las vistas deben extender el layout principal de la aplicación (app.blade.php)
* Todas las vistas deben ser Blade.
* En lugar de abrir y cerrar bloques PHP (<?php ... ?>), utiliza directivas Blade (@if, @foreach, @switch, etc.) para estructurar la lógica en las vistas.
* Las vistas deben ser responsables unicamente de la presentación de datos, no de la lógica de negocio. En su lugar, Traslade la lógica compleja a los controladores.

### Rutas
* Todas las rutas deben estar definidas dentro del archivo de rutas (web.php, api.php)
* Cada ruta debe estar asociada a un controlador o una acción de cierre (Closure).
* Mantén las rutas organizadas y utiliza grupos de rutas cuando sea apropiado para aplicar middleware o prefijos de URI.
* Nombre todas las rutas de manera significativa y coherente con su funcionalidad.
* Evitar rutas de acción única: Evita definir rutas para acciones únicas; en su lugar, utiliza controladores y métodos explícitos.
  ** Incorrecto: Route::get('/contacto', function () { return view('contacto'); });
  ** Correcto: Route::get('/contacto', 'ContactoController@index');


