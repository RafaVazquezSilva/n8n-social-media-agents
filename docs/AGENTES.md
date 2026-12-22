# Los agentes

Todos los agentes de texto usan el mismo modelo económico de OpenAI (`gpt-6-luna`). Sus respuestas pasan por un nodo de código antes de guardarse o enviarse.

## Investigador

- **Recibe:** el nicho y sus reglas de búsqueda.
- **Hace:** una búsqueda web semanal sobre los últimos 30 días.
- **Entrega:** hallazgos con resumen, idea de contenido y fuentes.
- **Control:** se descarta todo hallazgo sin fuentes de al menos dos webs distintas.

Se ejecuta una vez por semana porque el contenido también se planifica por semanas. Buscar a diario costaba más y no aportaba nada.

## Agente de contenido

- **Recibe:** hallazgos nuevos, aprendizajes activos, temas ya publicados y el catálogo de estilos.
- **Hace:** una sola llamada para toda la semana. Así puede evitar que se repitan temas, escenarios o vestuario entre piezas.
- **Entrega:** 4 carruseles, uno por subnicho, y un vídeo derivado de cada uno. Cada ficha lleva guion, prompt de producción y texto de publicación con hashtags.
- **Variedad:** rota 5 estilos visuales por semana y 4 tipos de contenido: errores, paso a paso, mito o verdad, y antes y después.
- **Aviso:** los prompts llegan por Telegram en un archivo de texto, listos para copiar.

**Por qué el vídeo sale del carrusel:** ambos comparten textos y escena, de modo que refuerzan el mismo mensaje.

### Guionista y SEO

La primera versión tenía un **agente guionista** independiente. Escribía guiones de vídeo con textos por red, título para YouTube y palabras clave de búsqueda. Se pausó al decidir que los vídeos saldrían de los carruseles. Desde entonces, los textos y hashtags los escribe el agente de contenido. El SEO fue, por tanto, **una función dentro de los agentes de redacción**, no un agente separado.

## Cerebro

- **Recibe:** las piezas publicadas y sus métricas.
- **Hace:** compara resultados y busca patrones.
- **Entrega:** hasta 5 aprendizajes con área, evidencia y confianza.
- **Control:** no analiza con menos de 6 piezas medidas, y la confianza «Alta» exige al menos 10 comparables.
- **Aprobación:** solo los aprendizajes que la persona pasa a «Activo» llegan al agente de contenido.

La aprobación existe porque, con pocos datos, un buen resultado puede ser casualidad.

## Atención al cliente

- **Recibe:** los mensajes privados de Telegram y los últimos 8 de esa conversación.
- **Hace:** responde a partir de una base de 50 preguntas aprobada.
- **Entrega:** una respuesta y una señal que indica si la sabía.
- **Si no la sabe:** lo dice, guarda la pregunta en Notion y avisa a la persona, que contesta desde el propio bot.
- **Origen:** un enlace distinto por red permite saber de dónde llega cada conversación.

## Lo que no es un agente

Publicación, cierre y métricas funcionan con reglas fijas. Una hora, un límite o un estado tienen una única respuesta correcta, y un modelo solo añadiría coste e incertidumbre.
