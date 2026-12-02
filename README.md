# Owlotech AI — prototipo web instalable (PWA)

## Qué incluye
- Gemini como asistente predeterminado y ChatGPT como alternativa.
- Conversación por texto y dictado por voz cuando el navegador lo admite.
- Lectura de respuestas mediante voz del sistema.
- Adjuntar fotos desde cámara/fototeca y analizarlas con Gemini o ChatGPT.
- Diseño adaptable a iPhone y iPad.

## Limitaciones importantes
- No controla todavía cámara, botones, batería, Wi-Fi ni archivos de las Owlotech Lens AI.
- iOS Safari no implementa Web Bluetooth; no es posible hacer el emparejamiento BLE directamente desde esta PWA.
- La voz web depende de las capacidades de Safari/iOS y de la ruta de audio Bluetooth disponible.
- La clave API se mantiene únicamente en memoria mientras la pestaña esté abierta. Las peticiones se envían directamente al proveedor de IA.
- Las API keys tienen coste separado de las suscripciones ChatGPT/Gemini.

## Publicación e instalación
Para instalar como app web, estos archivos deben estar alojados en un sitio HTTPS. Después:
1. Abre la dirección en Safari del iPhone/iPad.
2. Pulsa Compartir > Añadir a pantalla de inicio.
3. Abre Owlotech AI desde el icono.

Puedes alojarla en un proveedor estático HTTPS (por ejemplo, GitHub Pages). No compartas públicamente una versión con tu clave API.

## Siguiente fase
Con las gafas a mano, identificar el firmware y validar un SDK/protocolo autorizado para cámara, transferencia de archivos, batería y controles. La sustitución completa de HeyCyan no está demostrada aún.
