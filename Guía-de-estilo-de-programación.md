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

Cadenas de texto

- **Comillas simples por defecto**: `'Products - Online Store'`.
- Comillas dobles solo cuando hay interpolación de variables o secuencias de escape:
  `"Hola {$user->name}"`.

Controladores

Los controladores son **delgados**: reciben la petición, delegan en modelos o servicios, y
devuelven una respuesta. No calculan reglas de negocio ni arman consultas complejas.

## Formato del código

- **Indentación**: 1 tab
- **Longitud máxima de línea**: <!-- TODO -->
- **Uso de llaves y espacios**: <!-- TODO -->

## Comentarios y documentación

- <!-- TODO: cuándo comentar, formato de PHPDoc, etc. -->