# Reglas de programación

Reglas obligatorias para escribir código en DSJ Jewelry. Aquí está **qué se puede y qué no se
puede hacer**; el formato y los nombres están en
[Guía de estilo de programación](Guía-de-estilo-de-programación).

> **Cumplimiento:** si un push no respeta alguna de estas reglas, se rechaza el cambio y se
> remite al compañero a esta página indicando la regla incumplida (por ejemplo, «regla C-3»).
> No se discute el criterio en el pull request: se corrige y se vuelve a subir.

---

## 1. Reglas generales (G)

| # | Regla |
|---|---|
| G-1 | El proyecto sigue **MVC**: la vista muestra, el controlador coordina, el modelo sabe del negocio y de los datos. Nada de mezclar responsabilidades. |
| G-2 | **Nunca se commitea a `main` directamente.** Se trabaja en rama y se integra por pull request. |
| G-3 | Antes de cada push se ejecuta `./vendor/bin/pint --test` y debe salir limpio. |
| G-4 | **El archivo `.env` nunca se sube.** Toda variable nueva se documenta en `.env.example` con un valor de ejemplo. |
| G-5 | Ninguna credencial, clave de API ni contraseña va escrita en el código. Se leen con `config('servicio.clave')`, nunca con `env()` fuera de `config/`. |
| G-6 | No se sube código comentado, ni `dd()`, `dump()`, `var_dump()` o `console.log()` de depuración. |
| G-7 | No se instala una dependencia de Composer o npm sin acordarlo con el equipo. |
| G-8 | Los archivos generados (`vendor/`, `node_modules/`, `storage/`, `public/build`) no se versionan. |

---

## 2. Reglas para rutas (R)

Archivo: `routes/web.php`.

| # | Regla |
|---|---|
| R-1 | **Toda ruta debe estar asociada a un método de un controlador.** Ninguna ruta devuelve una vista ni contiene lógica directamente. |
| R-2 | La ruta se declara con **sintaxis de arreglo**, nunca con cadena `'Controlador@metodo'` (obsoleta desde Laravel 8: el IDE no la reconoce y no se detecta si se renombra la clase). |
| R-3 | **Toda ruta lleva `->name()`** con el formato `recurso.accion`. |
| R-4 | **Ninguna closure con lógica** dentro de `routes/web.php`. Si hay más de una línea, es un controlador. |
| R-5 | Se usa el verbo HTTP correcto: `GET` para consultar, `POST` para crear, `PUT`/`PATCH` para actualizar, `DELETE` para borrar. Nunca se borra ni se crea con un `GET`. |
| R-6 | Los nombres de las acciones siguen el estándar de Laravel: `index`, `show`, `create`, `store`, `edit`, `update`, `destroy`. |
| R-7 | Las rutas se agrupan por recurso y se mantienen ordenadas; nada de rutas sueltas al final del archivo. |

```php
// Esto sí
Route::get('/productos', [ProductoController::class, 'index'])->name('producto.index');
Route::get('/productos/{id}', [ProductoController::class, 'show'])->name('producto.show');
```

```php
// Esto no: sintaxis de cadena, sin nombre y con lógica dentro de la closure
Route::get('/about', function () {
    $titulo = 'About us - DSJ Jewelry';
    $descripcion = 'This is an about page ...';

    return view('home.about')->with('title', $titulo)->with('description', $descripcion);
});
```

---

## 3. Reglas para controladores (C)

Carpeta: `app/Http/Controllers`.

| # | Regla |
|---|---|
| C-1 | **Nunca se hace `echo`, `print`, `var_dump` ni `dd()` en un controlador.** Un controlador siempre devuelve `view()`, `redirect()` o `response()`. |
| C-2 | El controlador es **delgado**: recibe la petición, delega en el modelo y devuelve una respuesta. Las reglas de negocio viven en el modelo. |
| C-3 | **Nada de SQL crudo ni `DB::table()` en un controlador.** Se accede a los datos por Eloquent, a través del modelo. |
| C-4 | Un controlador por recurso, en singular y terminado en `Controller`: `ProductoController`. |
| C-5 | Cada método público corresponde a una acción del CRUD (`index`, `show`, `store`…). No se inventan nombres nuevos si uno del estándar aplica. |
| C-6 | Los datos se envían a la vista en **un solo arreglo** llamado `$viewData`, nunca encadenando `->with()` cinco veces. |
| C-7 | **Toda entrada del usuario se valida** con `$request->validate([...])` antes de tocar la base de datos. Nunca se confía en el formulario. |
| C-8 | Nunca se pasa `$request->all()` directo a `create()` o `update()`: se pasan solo los campos validados. |
| C-9 | Después de un `POST`, `PUT` o `DELETE` exitoso siempre se hace `redirect()`, nunca se devuelve una vista (evita el reenvío del formulario al recargar). |
| C-10 | Un método de controlador no debería superar las ~20 líneas. Si crece, hay lógica que pertenece al modelo. |

```php
// Esto sí
public function show(string $id): View
{
    $viewData = [
        'title' => 'Producto - DSJ Jewelry',
        'producto' => Producto::findOrFail($id),
    ];

    return view('producto.show')->with('viewData', $viewData);
}
```

---

## 4. Reglas para modelos (M)

Carpeta: `app/Models`.

| # | Regla |
|---|---|
| M-1 | Un modelo por tabla, en **singular** y en `PascalCase`: `Producto` para la tabla `productos`. |
| M-2 | Si el nombre de la tabla o la clave primaria no siguen la convención de Laravel, se declaran explícitamente (`$table`, `$primaryKey`). |
| M-3 | **Todo modelo declara `$fillable`.** Nunca se usa `$guarded = []`, porque abre la puerta a asignación masiva. |
| M-4 | El acceso a los atributos se hace por **getters y setters tipados** (`getPrecio(): float`, `setPrecio(float $precio): void`), coherentes con el diagrama de clases. |
| M-5 | Las relaciones del diagrama de clases se implementan como relaciones Eloquent tipadas (`belongsTo`, `hasMany`) y se nombran en plural o singular según su cardinalidad. |
| M-6 | **La lógica de negocio vive aquí**, no en el controlador: `consultarDisponibilidad()`, `actualizarStock()`, `calcularSubtotal()`. |
| M-7 | Un modelo **nunca** recibe el `Request` ni conoce nada de HTTP, sesiones o vistas. |
| M-8 | Las consultas que se repiten se encapsulan en el modelo (scopes o métodos estáticos), no se copian en cada controlador. |
| M-9 | Los campos monetarios y de fecha se declaran en `casts()` para que lleguen con el tipo correcto. |

---

## 5. Reglas para vistas (V)

Carpeta: `resources/views`.

| # | Regla |
|---|---|
| V-1 | **Todas las vistas deben ser Blade** (`.blade.php`). No existen archivos `.php` en `resources/views`. |
| V-2 | **Nunca se abre ni se cierra PHP dentro de una vista.** Nada de `<?php ... ?>`; se usan las directivas Blade (`@if`, `@foreach`, `@php` solo en casos excepcionales y justificados). |
| V-3 | **Toda vista extiende el layout de la aplicación**: `@extends('layouts.app')`, y su contenido va dentro de `@section('content')`. |
| V-4 | Una carpeta por recurso: `resources/views/producto/index.blade.php`. |
| V-5 | Se imprime siempre con `{{ }}`, que escapa el HTML. `{!! !!}` solo con contenido de confianza y con un comentario que explique por qué. |
| V-6 | **Cero lógica de negocio en la vista.** Como mucho un `@if` o un `@foreach` de presentación; los cálculos llegan resueltos desde el controlador o el modelo. |
| V-7 | **Ninguna consulta a la base de datos desde la vista.** Nada de `Producto::all()` dentro de un Blade. |
| V-8 | Los enlaces se generan con `route('producto.show', $producto->getIdProducto())`, **nunca** con la URL escrita a mano. |
| V-9 | Los recursos estáticos se referencian con `asset('css/app.css')`, nunca con rutas relativas. |
| V-10 | Todo formulario que no sea `GET` incluye `@csrf`, y `@method('PUT')` o `@method('DELETE')` cuando corresponda. |
| V-11 | Los textos y los errores de validación se muestran desde la vista (`@error`), no se arman como HTML en el controlador. |
| V-12 | Lo que se repite en varias vistas se extrae a un componente o a un `@include`; no se copia y pega. |

```blade
{{-- Esto no --}}
<?php foreach ($productos as $producto) { ?>
    <p><?= $producto->nombre ?></p>
<?php } ?>
```

```blade
{{-- Esto sí --}}
@foreach ($viewData['productos'] as $producto)
    <a href="{{ route('producto.show', $producto->getIdProducto()) }}">
        {{ $producto->getNombre() }}
    </a>
@endforeach
```

---

## 6. Reglas para migraciones y base de datos (BD)

Carpeta: `database/migrations`.

| # | Regla |
|---|---|
| BD-1 | Toda la estructura de la base de datos se crea **por migraciones**. Nunca se modifica la base a mano ni desde phpMyAdmin. |
| BD-2 | Una migración por tabla, con el nombre que genera `php artisan make:migration`. |
| BD-3 | **Nunca se edita una migración que ya está en `main`.** Si el esquema cambia, se crea una migración nueva; editar una ya aplicada rompe la base de datos de todos los demás. |
| BD-4 | Toda migración implementa `down()` de forma que revierta realmente lo que hace `up()`. |
| BD-5 | Las claves foráneas se declaran explícitas, con su comportamiento en borrado. |
| BD-6 | Toda tabla lleva `timestamps()` salvo justificación expresa. |
| BD-7 | Los datos de prueba van en **seeders y factories**, nunca insertados a mano en una migración. |
| BD-8 | La estructura de tablas y columnas debe corresponder con el diagrama de clases aprobado. Si cambia el diagrama, se actualiza la wiki en el mismo pull request. |

```php
$table->foreign('idCategoria')
    ->references('idCategoria')->on('categorias')
    ->onDelete('cascade');
```

---

## 7. Reglas de Git y pull requests (GIT)

| # | Regla |
|---|---|
| GIT-1 | Una rama por funcionalidad: `feature/catalogo-productos`, `fix/stock-negativo`. |
| GIT-2 | Mensajes de commit en imperativo y en español, explicando el qué: `Agrega validación de stock en ProductoController`. |
| GIT-3 | Un commit hace una sola cosa. No se mezcla una funcionalidad nueva con un reformateo masivo. |
| GIT-4 | Antes del pull request se actualiza la rama con `main` y se resuelven los conflictos localmente. |
| GIT-5 | Todo pull request necesita la aprobación de **al menos un compañero** antes de integrarse. |
| GIT-6 | Quien revisa verifica esta página y la [Guía de estilo de programación](Guía-de-estilo-de-programación). Si algo no cumple, se comenta citando el número de la regla. |
