# Chatbot de InnovVentas (prototipo)

Prototipo del chatbot propuesto en el trabajo final del curso **AI-900T00 Conceptos Básicos de IA en Microsoft Azure** (PIAD-627), SENATI – Tecnologías de la Información.

**Autor:** Cristian Jhonatan Mejia Huaman

## Qué es

InnovVentas vende productos tecnológicos y pierde ventas porque los usuarios abandonan el carrito cuando no reciben respuestas rápidas. Este prototipo muestra cómo funcionaría el asistente virtual propuesto en el sitio web.

## Qué hace

- Saluda e indica que es un asistente automático.
- Responde consultas sobre **especificaciones técnicas**, **métodos de pago**, **disponibilidad y entrega**, **soporte técnico básico**, garantía y devoluciones.
- Si no entiende, pide reformular y, a la segunda vez, deriva a un agente humano.
- Al final pregunta si se resolvió la consulta y pide calificar la atención de 1 a 5.
- Muestra métricas de la sesión: conversaciones, resueltas sin agente, derivaciones, preguntas sin respuesta y satisfacción.
- Nunca pide datos de tarjeta.

## Cómo probarlo

Abre `index.html` en el navegador. No necesita instalación ni servidor.

## Diseño

| Diagrama | Archivo |
|---|---|
| Arquitectura de la solución | `docs/arquitectura.png` |
| Mapa conversacional | `docs/mapa_conversacional.png` |

## Solución propuesta frente al prototipo

| | Solución propuesta | Este prototipo |
|---|---|---|
| Intenciones | Azure AI Language (CLU) | Reglas con palabras clave |
| Preguntas frecuentes | Azure AI Language (custom question answering) | Respuestas escritas en el código |
| Conexión con el sitio web | Azure AI Bot Service (canal Web Chat) | Página HTML |
| Código del bot | Microsoft 365 Agents SDK | JavaScript |
| Catálogo y stock | API del sitio web | Datos de ejemplo |

## Limitaciones

- Es un prototipo para demostrar el diseño. No está conectado a Azure.
- Los productos, el stock y las políticas son datos de ejemplo.
- Las métricas se reinician al recargar la página.
