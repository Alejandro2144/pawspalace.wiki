# Reglas para el repositorio de GitHub

- No modifique directamente la rama principal.
- Recuerde siempre ejecutar `git pull` antes de comenzar a trabajar.
- Las ramas deben nombrarse siguiendo estas pautas:
  - `feature/{feature-name}`
- La descripción debe estar en formato kebab, por ejemplo: `feature/create-appointment`
- Los commits deben seguir estas pautas:
  - Todo debe estar en minúscula.
  - No debe tener una descripción muy larga.
- Los Pull Requests (PRs) deben tener una descripción clara de lo que se hizo en la rama.
- Todo pull request debe tener como revisor al arquitecto.
- Todas las tareas se asignarán en el proyecto vinculado a este repositorio como issues.

# Reglas para los controladores

* Evite utilizar directamente funciones de salida como `echo` o `print`.
* Separe las operaciones CRUD en métodos individuales dentro del controlador (por ejemplo, `save`, `update`, `delete`, etc.).
* Evite la generación de vistas directamente en los métodos del controlador. En su lugar, devuelve datos y deja que las vistas se encarguen de la presentación.

# Reglas para los modelos

* Agregue comentarios descriptivos sobre los atributos en la definición de tu modelo para proporcionar una guía clara sobre su propósito y significado. Por ejemplo:

```php
     /**
     * ORDER ATTRIBUTES
     * $this->attributes['id'] - int - contains the order primary key (id)
     * $this->attributes['date'] - date - contains the order date
     * $this->attributes['total'] - int - contains the order total price
     * $this->attributes['created_at'] - string - contains the date of order creation
     * $this->attributes['updated_at'] - string - contains when the order was updated
     */
```
* Los nombres de los modelos deben seguir el estándar de nomenclatura de Laravel, utilizando CamelCase y singular para el nombre del modelo (ejemplo: `User`, `Post`, `Product`).
* Define explícitamente las propiedades `$fillable` o `$guarded` en tus modelos, esto para controlar qué campos se pueden asignar en masa o proteger contra la asignación en masa, respectivamente.
* Define claramente las relaciones con otros modelos utilizando los métodos proporcionados por Eloquent, como `belongsTo()`, `hasMany()`, `belongsToMany()`, etc.
* En lugar de acceder directamente a los atributos del modelo, define métodos de acceso y establecimiento (getters y setters) para interactuar con ellos.

## Reglas para las vistas

* Todas las vistas deben extender el layout principal de la aplicación (`app.blade.php`).
* Todas las vistas deben ser Blade.
* En lugar de abrir y cerrar bloques PHP (`<?php ... ?>`), utiliza directivas Blade (`@if`, `@foreach`, `@switch`, etc.) para estructurar la lógica en las vistas.
* Las vistas deben ser responsables únicamente de la presentación de datos, no de la lógica de negocio. Traslade la lógica compleja a los controladores.
* Todo el texto debe estar en varios idiomas. Habrá 5 idiomas disponibles: en (inglés), es (español), fr (francés), ja (japonés), pt (portugués).

## Reglas para las rutas

* Todas las rutas deben estar definidas dentro del archivo de rutas (`web.php`, `api.php`).
* Cada ruta debe estar asociada a un controlador o una acción de cierre (Closure).
* Mantén las rutas organizadas y utiliza grupos de rutas cuando sea apropiado para aplicar middleware o prefijos de URI.
* Nombre todas las rutas de manera significativa y coherente con su funcionalidad.
* Evitar rutas de acción única: evita definir rutas para acciones únicas; en su lugar, utiliza controladores y métodos explícitos.
