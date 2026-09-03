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

## Formato del código

- **Indentación**: 1 tab
- **Longitud máxima de línea**: <!-- TODO -->
- **Uso de llaves y espacios**: <!-- TODO -->

## Comentarios y documentación

- <!-- TODO: cuándo comentar, formato de PHPDoc, etc. -->