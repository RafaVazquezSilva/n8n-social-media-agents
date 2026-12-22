# Decisiones, descartes e incidencias

## Decisiones técnicas

| Decisión | Motivo |
|---|---|
| **n8n autoalojado** | Hacía falta un servidor para los vídeos, así que alojar ahí n8n evitaba pagar dos servicios |
| **Buffer en lugar de la API de Meta** | La verificación de desarrollador de Meta no llegó a completarse; Buffer cubre las 3 redes con una sola API |
| **Notion como memoria** | La persona ve y corrige los datos en el mismo sitio donde trabajan los agentes |
| **Subir equivale a aprobar** | Quien crea y sube la pieza ya la ha revisado; una segunda aprobación era un paso repetido |
| **Vídeos derivados de los carruseles** | Mismo mensaje y más coherencia con menos trabajo |
| **Llamadas HTTP directas** en Notion, Buffer y OpenAI | Dan control sobre cada petición y sobre la versión de la API |
| **Solo está activo lo que se usa** | Los bloques en pausa no consumen ejecuciones ni créditos |

## Lo que se probó y se retiró

| Elemento | Qué pasó |
|---|---|
| Generación de imágenes por API | Se sustituyó por creación manual en ChatGPT, sin coste adicional |
| Agente guionista independiente | En pausa: el agente de contenido asumió su trabajo |
| Aprobación por Telegram | En pausa: se sustituyó por el formulario |
| Publicación directa en Meta | Archivada: se sustituyó por Buffer |

## Incidencias y qué enseñaron

| Incidencia | Solución | Aprendizaje |
|---|---|---|
| La misma aprobación se enviaba cada 30 minutos | Cambiar el estado antes de enviar el aviso | Marcar el trabajo como cogido antes de hacerlo |
| El bot respondió dos veces en pruebas | Filtrar por el identificador del mensaje | Un webhook puede llegar repetido |
| El modelo nuevo no admitía el parámetro `temperature` | Eliminarlo tras detectarlo en una prueba | Probar cada cambio de modelo antes de activarlo |
| n8n no podía guardar archivos | Autorizar solo la carpeta necesaria | Dar el permiso mínimo, no acceso general |
| Los vídeos con voz en off quedaban poco naturales | Un prompt por escena de 15 s, con la modelo hablando a cámara | Adaptar el prompt a los límites de la herramienta |
| Las piezas salían en el primer hueco libre | Respetar la fecha fijada en la ficha | La automatización debe dejar decidir a la persona |

## Cronología

| Fecha (2026) | Hito |
|---|---|
| 1 dic | Servidor con n8n, bot de avisos y primera versión del flujo |
| 2 dic | Buffer conectado, límites de uso, alertas y simulacro de errores |
| 3 dic | Primera publicación; programación y cierre automáticos en producción |
| 4 dic | Bot de atención, métricas, Cerebro, investigación y contenido semanal |
| 8 dic | Primera pieza publicada por el sistema; nuevo formato de prompts de vídeo |
| 9 dic | La programación respeta la fecha elegida |
| 14 dic | Primer análisis del Cerebro |
| 17 dic | Análisis de resultados y diseño de mejoras |
| 22 dic | Proyecto en pausa |
