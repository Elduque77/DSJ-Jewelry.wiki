# Guía de estilo de programación — DSJ Jewelry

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

## Formato del archivo

La base es [PSR-12](https://www.php-fig.org/psr/psr-12/). Casi todo lo de esta sección lo
aplica **Laravel Pint**, que ya está instalado en el proyecto:

```bash
./vendor/bin/sail pint          # formatea todo el codigo PHP
./vendor/bin/sail pint --test   # solo verifica; usalo antes de abrir un PR
```

Ningún commit con código PHP se sube sin haber corrido Pint antes. Si Pint y esta guía se
contradicen en algo de formato, gana Pint.

- Codificación **UTF-8 sin BOM**, saltos de línea **LF**, y un salto de línea al final del
  archivo.
- Indentación de **4 espacios**. Nunca tabuladores.
- Sin espacios en blanco al final de la línea.
- **Una sola línea en blanco** para separar bloques, nunca dos o más. Es el defecto más
  común cuando se copia código desde un PDF.
- Longitud de línea objetivo: 120 caracteres.
- La llave de apertura de una clase o un método va **en su propia línea**; la de una
  estructura de control (`if`, `foreach`) va **en la misma línea**.
- Orden del archivo: `<?php`, línea en blanco, `namespace`, línea en blanco, bloque `use`,
  línea en blanco, la clase.
- Los `use` van ordenados alfabéticamente, con la capitalización exacta del namespace
  (`App\Models`, no `app\models`) y sin importar clases del propio namespace. Un `use` de
  una clase que ya está en el mismo namespace sobra, y escrito en minúscula rompe el
  autoload de Composer en Linux.

## Cadenas de texto

- **Comillas simples por defecto**: `'Products - Online Store'`.
- Comillas dobles solo cuando hay interpolación de variables o secuencias de escape:
  `"Hola {$user->name}"`.

## Tipado

Todo parámetro y todo retorno lleva su tipo declarado. No es opcional.

```php
// Esto si
public function show(string $id): View
public function setPrecio(float $precio): void
public function personalizaciones(): HasMany
```

```php
// Esto no
public function show(string $id) : View   // espacio de mas antes de los dos puntos
public function setPrecio($precio)        // parametro sin tipo y retorno sin declarar
public function save(Request $request)    // sin tipo de retorno
```

- Sin espacio antes de los dos puntos del tipo de retorno: `index(): View`, no `index() : View`.
- Usa el tipo más específico que exista: `View`, `RedirectResponse`, `Collection`, `HasMany`.
  Evita `mixed` y evita omitir el tipo.
- `void` cuando el método no devuelve nada. Es un tipo, hay que escribirlo.

## Principios de diseño

Antes que cualquier regla de formato, el código de DSJ Jewelry se escribe siguiendo los
principios **SOLID** y **KISS**. Una clase que los incumple no pasa revisión aunque esté
perfectamente formateada e indentada.

### SOLID

**S — Responsabilidad única.** Cada clase tiene una sola razón para cambiar. Un modelo
representa una entidad del dominio y su comportamiento; un controlador traduce peticiones
HTTP en respuestas; una migración define un esquema. Si un controlador además calcula
precios y arma consultas, tiene tres razones para cambiar y hay que repartirlo.

**O — Abierto/cerrado.** Las clases se extienden sin modificarlas. Antes de agregar un `if`
más a un método que ya funciona, evalúa si esa variación pertenece a una clase aparte. Si
mañana aparecen más tipos de personalización de joyas, se modelan como entidades o
estrategias nuevas, no como una cadena de `if` dentro del método de cálculo de precio.

**L — Sustitución de Liskov.** Toda subclase debe poder usarse donde se espera su clase
padre sin romper nada. Si una subclase tiene que lanzar una excepción en un método heredado
porque "ese caso no aplica", la jerarquía está mal planteada y hay que rehacerla.

**I — Segregación de interfaces.** Es mejor tener varias interfaces pequeñas que una grande
que obligue a implementar métodos vacíos. En Laravel esto aplica sobre todo a los traits:
un trait que obliga a la clase que lo usa a definir métodos que no necesita está mal cortado.

**D — Inversión de dependencias.** Se depende de abstracciones, no de implementaciones
concretas. Las dependencias se declaran en la firma del constructor o del método y las
inyecta el contenedor de Laravel; no se instancian con `new` dentro del método, porque eso
amarra la clase a una implementación y la vuelve imposible de probar.

### KISS: los getters y los setters se mantienen simples

*Keep It Simple, Stupid*: entre dos soluciones que funcionan, la correcta es la más simple.
Se prefiere siempre el código legible al código ingenioso.

Donde este principio se aplica de forma más estricta es en los getters y los setters:

> **Un getter devuelve un atributo. Un setter le asigna un valor. Nada más.**

- Un getter **no** consulta la base de datos, **no** recorre colecciones, **no** formatea
  texto para mostrarlo y **no** lanza excepciones.
- Un setter **no** guarda con `save()`, **no** dispara eventos y **no** consulta otras
  entidades.
- Ninguno de los dos recibe parámetros adicionales ni banderas booleanas que cambien su
  comportamiento.
- Si un getter o un setter necesita más de tres líneas, deja de ser un getter o un setter.
- Un getter o un setter no lleva comentarios explicativos: si hace falta explicarlo, es que
  ya no es simple.

```php
// Esto si
public function getPrecio(): float
{
    return $this->attributes['precio'];
}
```

```php
// Esto no
public function getPrecio(bool $conImpuesto = false): float
{
    $precio = $this->attributes['precio'];

    if ($conImpuesto) {
        $precio = $precio * 1.19;
    }

    return round($precio, 2);
}
```

El segundo método no es un getter: es un cálculo de negocio disfrazado con nombre de getter.
Va en un método aparte, con un nombre que diga lo que realmente hace, y el getter se queda
como estaba:

```php
// Esto si
public function calcularPrecioConImpuesto(): float
```

La única excepción admitida en un setter es una comprobación directa del valor que recibe,
cuando replica una restricción de la propia columna: por ejemplo, verificar que la
calificación de una reseña esté entre 1 y 5. Cualquier validación que necesite consultar
otra entidad o la base de datos no va en el setter.

## Modelos: un modelo por archivo

Cada clase de modelo vive en su propio archivo, con el mismo nombre que la clase:
`app/Models/Producto.php` contiene únicamente la clase `Producto`. Nunca se declaran dos o
más modelos en el mismo archivo, ni siquiera modelos pequeños o auxiliares.

## Modelos: atributos públicos

Las propiedades de configuración del modelo (`$primaryKey`, `$table`, `$fillable`,
`$hidden`, etc.) se declaran **`public`**, nunca `protected`:

```php
// Esto si
public $primaryKey = 'idProducto';

public $fillable = [
    'nombre',
    'descripcion',
];
```

```php
// Esto no
protected $primaryKey = 'idProducto';

protected $fillable = [
    'nombre',
    'descripcion',
];
```

## Modelos: getters y setters

A pesar de que las propiedades de configuración son públicas, **el dato del modelo nunca se
lee ni se escribe accediendo directo a la propiedad mágica de Eloquent**. Todo atributo de
negocio se expone con su par de getter y setter, y ambos acceden siempre al arreglo de
atributos (`$this->attributes[...]`), nunca a `$this->nombre` directamente:

```php
// Esto si
public function getPrecio(): float
{
    return $this->attributes['precio'];
}

public function setPrecio(float $precio): void
{
    $this->attributes['precio'] = $precio;
}

$precio = $producto->getPrecio();
$producto->setPrecio(120000.0);
```

```php
// Esto no
$precio = $producto->precio;          // propiedad magica, se salta el getter
$producto->precio = 120000.0;         // propiedad magica, se salta el setter
```

### Reglas del par getter/setter

- El nombre es `get` o `set` seguido del atributo en `PascalCase`: el atributo
  `precioAdicional` se expone con `getPrecioAdicional()` y `setPrecioAdicional()`.
- El getter **no recibe parámetros** y declara siempre su tipo de retorno.
- El setter recibe **un solo parámetro tipado** y devuelve `void`.
- Ambos acceden al arreglo de atributos, nunca a la propiedad mágica.
- Los atributos que administra la base de datos **no llevan setter**: `id`, `created_at` y
  `updated_at` tienen getter, nunca setter.
- Un método que empieza por `get` no modifica el objeto, y uno que empieza por `set` no
  devuelve datos. Si un método necesita hacer las dos cosas no es un getter ni un setter:
  dale un nombre de negocio, como `actualizarStock()` o `consultarDisponibilidad()`.
- El nombre debe decir la verdad sobre lo que devuelve. Si `calcularPrecioAdicional()`
  devuelve el precio del producto más el adicional, entonces se llama `calcularPrecioTotal()`.

### Getters de relaciones

El método de la relación devuelve el tipo de Eloquent; el getter devuelve el resultado.

```php
// Esto si
public function personalizaciones(): HasMany
{
    return $this->hasMany(Personalizacion::class, 'idProducto', 'idProducto');
}

public function getPersonalizaciones(): Collection
{
    return $this->personalizaciones;
}
```

**Una relación no lleva setter.** Asignar sobre el nombre de una relación solo pisa la
colección que ya está cargada en memoria: no guarda nada en la base de datos y deja al
objeto mintiendo sobre su propio estado.

```php
// Esto no
public function setPersonalizaciones(Collection $personalizaciones): void
{
    $this->personalizaciones = $personalizaciones;
}
```

Para asociar registros se usan los métodos de la relación (`save()`, `saveMany()`,
`create()`) o se asigna la clave foránea en el modelo hijo.

### Documentación

El docblock del modelo enumera los atributos que tienen getter y setter, con su tipo, y
lleva el nombre correcto de la entidad:

```php
/**
 * ATRIBUTOS DE PRODUCTO
 * $this->attributes['idProducto'] - int - clave primaria del producto
 * $this->attributes['nombre'] - string - nombre del producto
 * $this->attributes['precio'] - decimal - precio unitario sin personalizaciones
 * $this->attributes['stock'] - int - unidades disponibles
 * $this->personalizaciones - Collection - opciones de personalizacion asociadas
 */
```

## Controladores

Los controladores son **delgados**: reciben la petición, delegan en modelos o servicios, y
devuelven una respuesta. No calculan reglas de negocio ni arman consultas complejas.

**Toda ruta ejecuta un controlador.** Ninguna ruta resuelve lógica por su cuenta: ni una
consulta, ni un cálculo, ni una condición. Si algo necesita lógica, se mueve al controlador
correspondiente (ver la sección Rutas).

### Datos hacia la vista: siempre en un arreglo

Los datos que un controlador envía a una vista se agrupan en **un solo arreglo asociativo**,
nunca se encadenan sueltos con `->with()` ni se pasan como argumentos independientes:

```php
// Esto si
public function show(string $id): View
{
    $producto = Producto::findOrFail($id);

    return view('producto.show', [
        'producto' => $producto,
        'personalizaciones' => $producto->getPersonalizaciones(),
    ]);
}
```

```php
// Esto no
public function show(string $id): View
{
    $producto = Producto::findOrFail($id);

    return view('producto.show')
        ->with('producto', $producto)
        ->with('personalizaciones', $producto->getPersonalizaciones());
}
```

## Rutas

- Las rutas se declaran con **sintaxis de arreglo**, no con cadena. La cadena
  `'App\Http\Controllers\HomeController@index'` está obsoleta desde Laravel 8, no la
  reconoce el IDE, y no se detecta si renombras la clase:

```php
// Esto no
Route::get('/', 'App\Http\Controllers\HomeController@index')->name('home.index');
```

```php
// Esto si
Route::get('/', [HomeController::class, 'index'])->name('home.index');
```

- **Toda ruta lleva `->name()`**, con el formato `recurso.accion`. En las vistas se enlaza con
  `route('product.show', $id)` y nunca con la URL escrita a mano.
- **Ninguna closure con lógica dentro de `routes/web.php`.** Toda ruta apunta a un método de
  controlador; si hoy la ruta parece simple, mañana deja de serlo, y una closure con lógica
  de negocio no se puede probar ni reutilizar:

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

```php
// Esto si
Route::get('/about', [HomeController::class, 'about'])->name('home.about');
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
- Indentación de 4 espacios en Blade.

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
    ->onDelete('cascade');
```

## Git

- La rama `main` está siempre desplegable. No se trabaja directamente sobre ella.
- Ramas de trabajo: `una por cada integrante`
- El asunto del commit va en imperativo, en una sola línea de máximo 72 caracteres, con
  prefijo de tipo.
- Un commit hace **una** cosa. Formatear todo el proyecto y agregar una funcionalidad son
  dos commits distintos, o la revisión se vuelve imposible.
- Nunca se commitea `.env`, `/vendor`, `/node_modules` ni `storage/logs`.

## Lista de verificación antes de un Pull Request

- [ ] `./vendor/bin/sail pint --test` pasa sin cambios pendientes
- [ ] `./vendor/bin/sail artisan test` pasa
- [ ] Sin líneas en blanco dobles ni espacios al final de línea
- [ ] Todo método tiene tipados sus parámetros y su retorno
- [ ] Sin `use` sobrantes y con la capitalización correcta del namespace
- [ ] Cada modelo está en su propio archivo
- [ ] Las propiedades de configuración del modelo (`$fillable`, `$primaryKey`, etc.) son `public`
- [ ] Los atributos de negocio se leen y se escriben solo por getters y setters, nunca por
      la propiedad mágica
- [ ] Las relaciones no tienen setter
- [ ] Ninguna ruta ejecuta lógica directamente: toda ruta apunta a un controlador
- [ ] Los datos hacia la vista van agrupados en un solo arreglo, no con `->with()` encadenado
- [ ] Toda ruta nueva lleva `->name()` con el formato `recurso.accion`
- [ ] Sin código comentado ni `dd()`, `dump()` o `var_dump()` olvidados
- [ ] Las migraciones nuevas tienen `down()` funcional
- [ ] El mensaje del commit sigue el formato de la sección Git
