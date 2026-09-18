## 🔍 Implementación de recomendaciones con Gemini

<img width="1695" height="811" alt="image" src="https://github.com/user-attachments/assets/68b6b3c2-6ab6-4522-a1da-5e5406da1c62" />

La funcionalidad de **recomendación de productos mediante la API de Gemini** se encuentra implementada en el siguiente archivo:

`app/Services/RecomendacionProductoService.php`

Dentro de este servicio se encuentran los principales componentes de la funcionalidad:

* **Línea 21 – Método `recomendar()`:**
  Es el punto de entrada de la funcionalidad. Se encarga de preparar la información del catálogo de productos y posteriormente realizar la consulta a Gemini.

* **Línea 50 – Método `consultarGemini()`:**
  Este método se encarga de construir el *prompt* que se envía a Gemini y establecer la comunicación con la API.

* **Línea 68 – Petición HTTP:**
  En esta línea comienza la solicitud HTTP hacia la API de Gemini, enviando la información necesaria para obtener las recomendaciones.

## Configuración de Gemini

La configuración relacionada con Gemini, incluyendo la **clave de acceso a la API** y el **modelo utilizado**, se encuentra definida en:

`config/services.php`

La configuración comienza aproximadamente en la **línea 38**.

Esta separación permite mantener la lógica de las recomendaciones dentro del servicio y la configuración de la API en un archivo independiente, facilitando el mantenimiento y organización del proyecto.
