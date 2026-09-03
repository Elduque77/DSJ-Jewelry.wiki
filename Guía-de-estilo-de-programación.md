# Guía de estilo de programación

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clase, interfaz, trait, enum | `PascalCase`, **singular** | `Product`, `ProductController` |
| Método y función | `camelCase`, verbo | `getPrice()`, `calcularSubtotal()` |
| Variable y propiedad | `camelCase` | `$viewData`, `$precioUnitario` |
| Constante | `MAYUSCULAS_CON_GUION_BAJO` | `ESTADO_PENDIENTE` |
| Tabla | `snake_case`, **plural** | `products`, `detalle_compras` |
| Columna | `snake_case` | `product_id`, `created_at` |
| Clave foránea | `<tabla_singular>_id` | `product_id` |
| Ruta con nombre | `recurso.accion` | `product.index`, `product.show` |
| Vista Blade | `recurso/accion.blade.php` | `product/show.blade.php` |
| Migración | la que genera `artisan` | `2026_08_19_133515_create_products_table.php` |

## Cadenas de texto

- **Comillas simples por defecto**: `'Products - Online Store'`.
- Comillas dobles solo cuando hay interpolación de variables o secuencias de escape:
  `"Hola {$user->name}"`.

## Controladores

Los controladores son **delgados**: reciben la petición, delegan en modelos o servicios, y
devuelven una respuesta. No calculan reglas de negocio ni arman consultas complejas.

## Rutas

- Las rutas se declaran con **sintaxis de arreglo**, no con cadena. La cadena
  `'App\Http\Controllers\HomeController@index'` está obsoleta desde Laravel 8, no la
  reconoce el IDE, y no se detecta si renombras la clase:

```php
// Esto si
Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');
```

- **Toda ruta lleva `->name()`**, con el formato `recurso.accion`. En las vistas se enlaza con
  `route('product.show', $id)` y nunca con la URL escrita a mano.
- **Ninguna closure con lógica dentro de `routes/web.php`.** Este bloque pertenece a un
  controlador:

```php
// Esto no
Route::get('/about', function () {
    $data1 = 'About us - Online Store';
    $data2 = 'About us';
    $description = 'This is an about page ...';
    $author = 'Developed by: Your Name';

    return view('home.about')->with('title', $data1)->with('subtitle', $data2)
        ->with('description', $description)->with('author', $author);
})->name('home.about');
```
## Vistas Blade

- Una carpeta por recurso: `resources/views/product/index.blade.php`.
- Toda vista extiende un layout: `@extends('layouts.app')`.
- Se imprime siempre con `{{ }}`, que escapa el HTML. `{!! !!}` solo con contenido de
  confianza y con un comentario que justifique por qué.
- **Cero lógica de negocio en la vista.** Como mucho un `@if` o un `@foreach` de presentación;
  los cálculos llegan resueltos desde el controlador o el modelo.
- Los enlaces se generan con `route('product.show', $product->getId())`, y los recursos
  estáticos con `asset('css/app.css')`.
- Indentación de 4 espacioa también en Blade.

## Comentarios

- El código explica **qué** hace; el comentario explica **por qué**. Un comentario que
  repite la línea siguiente sobra.
- Comentarios en el idioma del proyecto, y consistentes: no la mitad en inglés y la mitad
  en español.
- Docblock en todo método cuya intención no sea obvia por la firma, y en todo modelo.

## Migraciones y base de datos

- Una migración por tabla, con el nombre que genera `php artisan make:migration`.
- **Nunca se edita una migración que ya está en `main`.** Si el esquema cambia, se crea una
  migración nueva. Editar una ya aplicada rompe la base de datos de todos los demás.
- Toda migración implementa `down()` de forma que revierta realmente `up()`.
- Las claves foráneas se declaran explícitas, con su comportamiento en borrado:

```php
$table->foreign('idProducto')
    ->references('idProducto')->on('productos')
    ->onDelete('cascade')

