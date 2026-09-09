# Guía de estilo de programación

Esta página define **cómo se escribe** el código de DSJ Jewelry: formato, nombres y
comentarios. Las **reglas de arquitectura y de uso de Laravel** (qué está permitido y qué no
en controladores, rutas, vistas, modelos…) están en
[Reglas de programación](Reglas-de-programación).

El formato lo aplica una herramienta, no las personas: usamos **Laravel Pint**. Lo que Pint
no puede decidir (nombres, idioma, comentarios) está definido más abajo y es responsabilidad
de quien escribe el código.

---

## 1. Formato automático con Laravel Pint

Pint es el formateador oficial de Laravel (un envoltorio sobre PHP-CS-Fixer). Ya viene
instalado en el proyecto como dependencia de desarrollo (`laravel/pint` en la sección
`require-dev` de `composer.json`), así que **no hay que instalar nada**: basta con haber
ejecutado `composer install`.

### 1.1 Comandos

| Comando | Qué hace | Cuándo se usa |
|---|---|---|
| `./vendor/bin/pint` | Formatea todo el proyecto y **modifica** los archivos | Antes de cada commit |
| `./vendor/bin/pint --test` | Solo revisa; no modifica nada. Sale con error si algo está mal formateado | Antes del push y en revisión de código |
| `./vendor/bin/pint --dirty` | Formatea solo los archivos modificados según Git | Uso diario, es el más rápido |
| `./vendor/bin/pint -v` | Muestra qué regla corrigió en cada archivo | Para entender por qué cambió algo |
| `./vendor/bin/pint app/Models/Producto.php` | Formatea un archivo o carpeta puntual | Cambios pequeños |

En Windows sin WSL el ejecutable es `vendor\bin\pint`.

### 1.2 Flujo de trabajo obligatorio

1. Se programa la funcionalidad.
2. Antes de hacer commit se ejecuta:

```bash
./vendor/bin/pint --dirty
```

3. Se revisa con `git diff` que Pint solo cambió formato y nada más.
4. Se hace commit **con los cambios de Pint incluidos**.
5. Antes del push se verifica que el proyecto está limpio:

```bash
./vendor/bin/pint --test
```

Si `--test` falla, no se hace push: se corre `./vendor/bin/pint` y se corrige.

### 1.3 Reglas que impone Pint

Usamos el preset **`laravel`**, que es el que trae Pint por defecto. Con él no hay que
discutir en las revisiones de código sobre:

- Indentación de **4 espacios**, nunca tabulaciones.
- Llave de apertura de clase en línea nueva; la de métodos y funciones también.
- Un espacio alrededor de operadores (`$total = $precio * $cantidad;`).
- Sin espacios en blanco al final de línea y con salto de línea final en el archivo.
- Imports (`use`) ordenados alfabéticamente y sin imports sin usar.
- `<?php` de apertura siempre presente y **sin `?>` de cierre** en archivos PHP.
- Comas finales en arreglos multilínea.

Estas mismas reglas de espacios y fin de archivo están replicadas en `.editorconfig`, para
que el editor ya escriba bien mientras se programa.

### 1.4 Configuración compartida

Si el equipo decide cambiar alguna regla, **no se cambia en el editor de cada quien**: se
crea o edita el archivo `pint.json` en la raíz del proyecto y se versiona en Git, de modo que
todos formateen igual.

```json
{
    "preset": "laravel"
}
```

Cualquier cambio a `pint.json` se acuerda en equipo antes de subirse, porque reformatea el
proyecto completo y ensucia los diffs de los demás.

### 1.5 Lo que Pint NO hace

Pint arregla el formato; no arregla el diseño. **No** renombra variables, **no** parte
métodos largos, **no** saca lógica de un controlador y **no** valida las reglas de la página
[Reglas de programación](Reglas-de-programación). Que Pint pase no significa que el código
esté bien: significa que está bien formateado.

---

## 2. Convenciones de nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Clase, interfaz, trait, enum | `PascalCase`, **singular** | `Producto`, `ProductoController` |
| Método y función | `camelCase`, empieza por verbo | `getPrecio()`, `calcularSubtotal()` |
| Variable y propiedad | `camelCase` | `$viewData`, `$precioUnitario` |
| Constante | `MAYUSCULAS_CON_GUION_BAJO` | `ESTADO_PENDIENTE` |
| Tabla | `snake_case`, **plural** | `productos`, `detalle_compras` |
| Columna | minúsculas, una sola palabra cuando se pueda | `nombre`, `precio`, `stock` |
| Clave primaria y foránea | `id<Entidad>` en `PascalCase` tras el `id` | `idProducto`, `idCategoria` |
| Ruta con nombre | `recurso.accion` | `producto.index`, `producto.show` |
| Vista Blade | `recurso/accion.blade.php` | `producto/show.blade.php` |
| Migración | la que genera `artisan` | `2026_09_02_194156_create_productos_table.php` |
| Controlador | `<Entidad>Controller`, singular | `ProductoController` |
| Archivo de clase | igual al nombre de la clase (PSR-4) | `app/Models/Producto.php` |

**Idioma:** el dominio del negocio se nombra en **español** (`Producto`, `precio`,
`consultarDisponibilidad()`), porque así están el diagrama de clases y la base de datos. Lo
que es propio del framework se deja como Laravel lo genera (`index`, `store`, `created_at`).
Lo que no se acepta es mezclar los dos idiomas dentro de la misma clase.

---

## 3. Cadenas de texto

- **Comillas simples por defecto**: `'Productos - DSJ Jewelry'`.
- Comillas dobles solo cuando hay interpolación de variables o secuencias de escape:
  `"Hola {$cliente->getNombre()}"`.
- Nada de concatenar con `.` cuando la interpolación se lee mejor.

---

## 4. Comentarios y documentación

- El código explica **qué** hace; el comentario explica **por qué**. Un comentario que
  repite la línea siguiente sobra.
- Comentarios en el idioma del proyecto y consistentes: no la mitad en inglés y la mitad
  en español.
- Docblock en todo método cuya intención no sea obvia por su firma, y en todo modelo:

```php
/**
 * Descuenta del stock la cantidad comprada y persiste el cambio.
 * Se llama al confirmar la compra, nunca al agregar al carrito.
 */
public function actualizarStock(int $cantidad): void
```

- **No se sube código comentado.** Para eso está el historial de Git.
- Nada de `dd()`, `dump()`, `var_dump()` ni `console.log()` olvidados en un commit.

---

## 5. Tipado

- Todo método declara **tipo de parámetros y tipo de retorno**:
  `public function getPrecio(): float`.
- Los métodos que no devuelven nada se declaran `: void`.
- Las relaciones Eloquent se tipan con su clase: `: BelongsTo`, `: HasMany`.

---

## 6. Antes de cada push

```bash
./vendor/bin/pint --test
```

Si sale limpio, el formato está bien. Si además el cambio respeta
[Reglas de programación](Reglas-de-programación), se puede hacer push.
