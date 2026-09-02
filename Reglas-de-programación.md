# Reglas de programación

> Estas son las reglas esenciales del proyecto. Si un compañero envía un
> push que no las siga, se le remite a esta página antes de aprobar el PR.

## Reglas para Controladores

- <!-- TODO: ej. nunca hacer "echo" en un controlador -->
- <!-- TODO -->
- <!-- TODO -->

## Reglas para Modelos

- No usar atributos `protected`; usar siempre getters y setters explícitos.
- Un modelo por archivo.
- <!-- TODO -->

## Reglas para Vistas

- Todas las vistas deben ser Blade.
- Toda vista debe extender del layout `app`.
- Nunca abrir y cerrar PHP dentro de las vistas.
- <!-- TODO -->

## Reglas para Rutas

- Toda ruta debe estar asociada a un controlador.
- <!-- TODO -->

## Reglas generales de arquitectura

- Empaquetar las variables que se envían a las vistas en un arreglo.
- Evitar complejidad innecesaria; priorizar código simple y legible (KISS).
- <!-- TODO: agregar reglas adicionales que surjan durante el desarrollo -->