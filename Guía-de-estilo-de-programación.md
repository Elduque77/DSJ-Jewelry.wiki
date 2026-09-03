# Guía de estilo de programación

<!--
Elegir UNA de las dos opciones que pide el entregable:
(i) Definir una guía de estilo manual inventada por el equipo, o
(ii) Explicar cómo se debe usar Laravel Pint en el proyecto.
Borrar la opción que no se use.
-->

## Opción elegida
<!-- TODO: indicar aquí cuál de las dos opciones se usó -->

<html>
<body>
<!--StartFragment--><h2 data-line="71" class="code-line" dir="auto" id="2-nomenclatura" style="margin-top: 24px; font-weight: 600; margin-bottom: 16px; line-height: 1.25; font-size: 1.5em; padding-bottom: 0.3em; border-bottom: 1px solid rgba(255, 255, 255, 0.18); border-top-color: rgba(255, 255, 255, 0.18); border-right-color: rgba(255, 255, 255, 0.18); border-left-color: rgba(255, 255, 255, 0.18); color: rgb(198, 208, 245); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe WPC&quot;, &quot;Segoe UI&quot;, system-ui, Ubuntu, &quot;Droid Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Nomenclatura</h2>
Elemento | Convención | Ejemplo
-- | -- | --
Clase, interfaz, trait, enum | PascalCase, singular | Product, ProductController
Método y función | camelCase, verbo | getPrice(), calcularSubtotal()
Variable y propiedad | camelCase | $viewData, $precioUnitario
Constante | MAYUSCULAS_CON_GUION_BAJO | ESTADO_PENDIENTE
Tabla | snake_case, plural | products, detalle_compras
Columna | snake_case | product_id, created_at
Clave foránea | <tabla_singular>_id | product_id
Ruta con nombre | recurso.accion | product.index, product.show
Vista Blade | recurso/accion.blade.php | product/show.blade.php
Migración | la que genera artisan | 2026_08_19_133515_create_products_table.php

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

## Formato del código

- **Indentación**: <!-- TODO: ej. 4 espacios, sin tabs -->
- **Longitud máxima de línea**: <!-- TODO -->
- **Uso de llaves y espacios**: <!-- TODO -->

## Comentarios y documentación

- <!-- TODO: cuándo comentar, formato de PHPDoc, etc. -->