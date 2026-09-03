# 💎 DSJ JEWEL

---

# 1. Logo Equipo

<div align="center">

<img width="596" height="596" alt="image" src="https://github.com/user-attachments/assets/7e034797-92a1-48f9-b05a-c12ed09cdffe" />

</div>

---

# 2. Modelo verbal definitivo

## 2.1 Descripción del Proyecto

El proyecto DSJ JEWEL consiste en diseñar y desarrollar una tienda virtual de joyería en formato de aplicación web. La solución está enfocada en brindar una plataforma accesible para personas interesadas en explorar y adquirir accesorios de alta calidad.

A través de la aplicación web, los usuarios podrán registrarse, explorar un catálogo de productos estructurado por categorías, consultar el stock disponible, seleccionar opciones de personalización para las joyas, dejar reseñas y valoraciones de los productos, y realizar la simulación del proceso de compra de manera fluida y centralizada. El desarrollo técnico de la solución se llevará a cabo utilizando el lenguaje PHP mediante el framework Laravel.

---

## 2.2 Alcance del Proyecto

### Lo que SÍ contempla el proyecto

* **Gestión y Registro de Clientes:** Creación de cuenta, inicio de sesión, actualización de perfil personal y consulta de historial de compras realizadas.
* **Catálogo y Productos:** Visualización de joyas categorizadas, detalles del producto (material, descripción, precio y stock disponible) y listado interactivo por categorías.
* **Personalización de Productos:** Posibilidad de que el usuario aplique y elija opciones de personalización sobre las joyas antes o durante la compra, especificando detalles y valores que afecten el cálculo del precio final.
* **Sistema de Reseñas:** Capacidad para que el cliente redacte, edite o elimine comentarios y calificaciones (reseñas) asociadas a los productos del catálogo.
* **Simulación de Compra:** Generación de órdenes de compra simuladas con sus detalles (cantidad, precios unitarios, subtotales, personalizaciones aplicadas y estado de la orden).

### Lo que NO contempla el proyecto (Fuera de Alcance)

* **Pasarelas de Pago Reales:** No se integrarán APIs bancarias o de procesamiento monetario real (Stripe, PayPal, PayU). El proceso finalizará en una simulación de estado de transacción.
* **Logística y Envíos:** No existirá envíos de las joyas compradas ni guía de rastreo interactiva con empresas de mensajería.
* **Aplicación Móvil Nativa:** El desarrollo será exclusivamente en un entorno web accesible desde navegadores.
* **Notificaciones por SMS o Correo Electrónico:** No se automatizará el envío externo de confirmaciones o alertas de compra.

---

## 2.3 Actores Involucrados

### Cliente / Usuario Final

Es el actor principal de la plataforma. Corresponde a la persona que navega por la tienda virtual, gestiona su cuenta, examina las categorías y productos, define las personalizaciones deseadas, crea reseñas y ejecuta el flujo de simulación de compra.

### Administrador de la Tienda

Encargado de mantener actualizada la disponibilidad del catálogo (actualización de stock y precios) y gestionar los estados de las compras dentro de la plataforma (ej. "En proceso", "Completada", "Cancelada").

---

## 2.4 Beneficios de la Propuesta

### Beneficios para el Usuario

Acceso a un catálogo interactivo que permite no solo consultar prendas de joyería, sino adaptar los productos según preferencias personales, guiarse mediante reseñas de las personas que ya hayan adquirido una joya previamente y vivenciar el flujo completo de adquisición de forma clara y segura mediante la simulación de compra.

### Beneficios de la Solución Web

Proporciona un entorno web centralizado estructurado sobre el framework Laravel, demostrando la viabilidad de integrar catálogo, módulos de personalización, retroalimentación de clientes y flujo de ventas simulado en una arquitectura modular y eficiente.

---

# 3. Diagrama de clases

<div align="center">

<img width="650" height="650" alt="image" src="https://github.com/user-attachments/assets/7252e312-eea3-4f4b-ab22-e6b58cd20545" />

</div>

[Enlace Diagrama de Clases JDS Jewelry](https://drive.google.com/file/d/105172YR-dPIZ7uHbl-md8RQx2Br-oBWh/view?usp=sharing)

El diagrama de clases representa el modelo de dominio del negocio para DSJ JEWEL, enfocándose en las entidades clave del e-commerce, sus atributos, reglas de negocio y relaciones principales:

* **CLIENTE y COMPRA:** La entidad CLIENTE maneja la autenticación y los datos del usuario registrado. Se relaciona con COMPRA (1 a 0..*), permitiendo que un usuario realice múltiples pedidos y consulte su historial.

* **COMPRA y DETALLE_COMPRA:** Cada orden en COMPRA se compone de uno o varios ítems descritos en DETALLE_COMPRA (1 a 1..*), donde se dan los precios unitarios, cantidades y subtotales.

* **Producto y Categoría:** La entidad Producto gestiona la información de las joyas (precio, material y stock) e incluido en el detalle de compra (1 a 0..*). Estos se clasifican en el sistema mediante la entidad Categoría (1 a 0..*) para organizar el catálogo.

* **Personalización:** Un Producto puede ofrecer opciones en PERSONALIZACION (1 a 0..*). Cuando el usuario aplica una modificación a su joya, la elección se registra en DETALLE_PERSONALIZACION, activando la regla de negocio explícita en DETALLE_COMPRA que fija la cantidad en 1 por cada pieza personalizada.

* **Reseña:** Permite la retroalimentación de la comunidad mediante comentarios y calificaciones para cada Producto (1 a 0..*), verificando además si el comentario proviene de un CLIENTE con una compra validada.

---

# 4. Diagrama de arquitectura
<img width="825" height="1138" alt="image" src="https://github.com/user-attachments/assets/141c92cd-a64f-439e-b420-b147dcd66bba" />

---

# Arquitectura del sistema

La arquitectura de **DSJ Jewelry** está basada en el patrón **MVC (Model-View-Controller)** y se encuentra implementada utilizando **Laravel 13**. El diseño organiza la aplicación en diferentes capas, separando las responsabilidades de presentación, procesamiento de solicitudes, lógica del dominio, persistencia de datos e infraestructura.

El objetivo de esta arquitectura es mantener el sistema **modular, organizado y fácil de mantener**, permitiendo que cada componente tenga una responsabilidad específica y reduciendo el acoplamiento entre las diferentes partes de la aplicación.

## Capas de la arquitectura

### 1. Cliente

Representa a los usuarios que interactúan con la aplicación. Se contemplan dos tipos principales de usuarios:

- **Usuario / Cliente:** puede navegar por el catálogo, consultar productos, personalizar joyas, escribir reseñas y simular el proceso de compra.
- **Administrador de la tienda:** se encarga de gestionar elementos como el catálogo, el stock, los precios y el estado de los pedidos.

La comunicación entre el cliente y la aplicación se realiza mediante solicitudes y respuestas **HTTP**.

### 2. Presentación — `resources/` y `public/`

Esta capa contiene los elementos encargados de presentar la información al usuario. Se utilizan las vistas **Blade** de Laravel para representar páginas como el catálogo, detalle de productos, reseñas y carrito de compras.

También incluye los **layouts y componentes reutilizables** ubicados en `resources/views/components`, así como los recursos de frontend administrados mediante **Vite**, como `app.css` y `app.js`.

### 3. Capa HTTP — `routes/` y `app/Http/`

Es la capa encargada de recibir y procesar las solicitudes HTTP. Las rutas principales se definen en `routes/web.php`, donde se establece qué controlador debe atender cada solicitud.

Esta capa también incorpora:

- **Middleware:** utilizado para aplicar controles como autenticación, protección CSRF y limitación de solicitudes.
- **Form Requests:** encargados de validar y controlar los datos recibidos desde los formularios.
- **Controllers:** ubicados en `app/Http/Controllers`, que coordinan las operaciones relacionadas con categorías, productos, personalizaciones, reseñas y compras.

Los controladores actúan como intermediarios entre las solicitudes del usuario y los modelos del dominio.

### 4. Dominio — `app/Models/`

Esta capa representa las principales entidades y reglas relacionadas con el negocio. Se implementa mediante los modelos **Eloquent** de Laravel.

Entre las entidades principales se encuentran:

- `Categoria`
- `Producto`
- `Personalizacion`
- `Cliente`
- `Resena`
- `Compra`
- `DetalleCompra`

Los modelos contienen operaciones relacionadas con el dominio, como consultar productos, verificar disponibilidad, actualizar stock, calcular precios, gestionar reseñas y determinar el estado de los pedidos.

Además, las relaciones entre las entidades se representan mediante las relaciones de Eloquent, como `hasMany` y `belongsTo`.

### 5. Persistencia — `database/`

Esta capa se encarga del almacenamiento y recuperación de la información. Laravel utiliza **Eloquent ORM** y **Query Builder** para traducir las operaciones realizadas sobre los modelos a consultas **SQL**.

Dentro de esta capa se encuentran:

- **Migrations:** permiten definir y versionar el esquema de la base de datos.
- **Seeders y Factories:** permiten generar datos iniciales y datos de prueba.
- **Eloquent ORM / Query Builder:** proporcionan el acceso a la información almacenada en la base de datos.

### 6. Infraestructura — Docker

Finalmente, la aplicación se ejecuta sobre una infraestructura basada en **Docker**, utilizando **Laravel Sail** para facilitar la configuración y ejecución de los diferentes servicios.

La infraestructura contempla:

- **`laravel.test`:** ejecuta la aplicación utilizando PHP 8.5 y Laravel 13.
- **MySQL 8.4:** encargado de almacenar los datos de la aplicación.
- **phpMyAdmin:** utilizado como herramienta para administrar y consultar la base de datos.

## Flujo general

El funcionamiento de la arquitectura sigue un flujo descendente:

**Cliente → Presentación → Capa HTTP → Dominio → Persistencia → Base de datos**

Cuando un usuario realiza una acción, la solicitud HTTP llega a las rutas de Laravel. Posteriormente, los middleware y las validaciones correspondientes procesan la solicitud antes de que esta llegue al controlador. El controlador utiliza los modelos del dominio para ejecutar la operación requerida y, cuando es necesario, acceder o modificar información mediante Eloquent.

Una vez procesada la operación, el resultado retorna hacia la capa de presentación, donde las vistas Blade generan la respuesta que finalmente recibe el cliente.

## Estado de implementación

El diagrama también diferencia entre componentes **ya implementados** y componentes **contemplados por la arquitectura pero pendientes de implementación**:

- **Línea continua:** componente actualmente implementado en el repositorio.
- **Línea punteada:** componente definido dentro de la arquitectura, pero que aún se encuentra pendiente de implementación.
