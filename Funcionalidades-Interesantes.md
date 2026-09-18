## 🔍 Implementación de recomendaciones con Gemini

![Recomendaciones Inteligentes](https://github.com/user-attachments/assets/20a4a973-0ae0-49f0-8f5a-26e65c73101b
)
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
