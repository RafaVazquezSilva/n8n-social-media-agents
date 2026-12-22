# Arquitectura

## Vista general

```mermaid
flowchart TB
    subgraph VPS["VPS en Hostinger"]
        N8N["n8n<br/>orquestación"]
        FILES["Servidor de archivos<br/>vídeos e imágenes"]
    end
    N8N <--> OPENAI["OpenAI<br/>agentes"]
    N8N <--> NOTION["Notion<br/>memoria compartida"]
    N8N <--> BUFFER["Buffer<br/>programación y métricas"]
    N8N <--> TG["Telegram<br/>avisos y atención"]
    N8N --> FILES
    FILES -->|URL pública| BUFFER
    BUFFER --> IG["Instagram"]
    BUFFER --> TT["TikTok"]
    BUFFER --> FB["Facebook"]
```

n8n y los archivos comparten servidor porque Buffer no admite subir ficheros: necesita una URL pública por cada vídeo o imagen. Un contenedor nginx sirve la carpeta en modo de solo lectura, detrás del mismo proxy y certificado que n8n.

## Los flujos

| Flujo | Función | Estado durante la operación |
|---|---|---|
| Sistema completo | Investigación, contenido, publicación, cierre, métricas y Cerebro | Publicado |
| Subida de contenido | Formulario protegido para subir las piezas | Publicado |
| Atención al cliente | Bot de Telegram | Publicado |
| Alertas de errores | Avisa de cualquier fallo del flujo principal | Publicado |
| Simulacro de errores | Provoca fallos para probar las protecciones | Solo manual |

La atención al cliente va aparte porque escucha las 24 horas y tiene límites propios. Así, un fallo en el contenido no deja el bot sin servicio, ni al revés.

## Calendario del flujo principal

| Bloque | Disparador | Lee | Escribe |
|---|---|---|---|
| Investigación | Jueves 9:00 | Web | Hallazgos |
| Contenido | Viernes 9:30 | Hallazgos nuevos, aprendizajes activos y piezas ya hechas | 8 fichas y sus prompts |
| Publicación | Cada 15 min | Piezas aprobadas y agenda | Buffer y estado de la pieza |
| Cierre | Cada hora | Piezas programadas cuya hora ya pasó | Estado final y aviso |
| Métricas | Cada día 8:00 | Buffer, últimos 30 días | Métricas de cada pieza |
| Cerebro | Lunes 9:30 | Piezas con métricas | Aprendizajes propuestos |

Cada bloque tiene también un botón de prueba para ejecutarlo a mano.

## Ciclo de vida de una pieza

```mermaid
stateDiagram-v2
    state "Guion listo" as G
    state "Aprobado" as A
    state "Programado" as P
    state "Publicado" as U
    state "Error" as E
    [*] --> G: el agente escribe la ficha
    G --> A: la persona sube los archivos
    A --> P: se programa en las 3 redes
    A --> E: falta un dato o falla Buffer
    P --> U: Buffer confirma los envíos
    P --> E: fallo o sin confirmar en 6 h
    E --> A: se corrige y se vuelve a subir
    U --> [*]
```

El estado vive en Notion. Los bloques no se llaman entre sí: cada uno busca las piezas que están en el estado que le toca. Si uno se para, el trabajo pendiente queda visible y se retoma después.

## Cómo se publica una pieza

1. **Elegir una sola pieza** aprobada, para no saturar Buffer ni duplicar.
2. **Comprobar el cupo.** Si ya hay 10 publicaciones programadas, espera sin dar error.
3. **Reunir los archivos** del servidor: un vídeo, o entre 2 y 10 imágenes.
4. **Adaptar el texto a cada red** y limitarlo a 5 hashtags.
5. **Buscar la hora.** Usa la fecha fijada en la ficha o, si no hay, el siguiente hueco libre: a las 20:00, o a las 13:00 para un carrusel si las 20:00 están ocupadas.
6. **Crear una publicación por red** y revisar cada respuesta.
7. **Actualizar la ficha** y avisar por Telegram.

| Red | Vídeo | Carrusel | Etiqueta de IA |
|---|---|---|---|
| Instagram | Reel, también en el feed | Publicación con imágenes | Automática |
| TikTok | Vídeo con título | Publicación de fotos | Automática |
| Facebook | Reel con título | Publicación con imágenes | Manual en los reels |

## Modelo de datos en Notion

| Base | Campos principales | Escribe | Lee |
|---|---|---|---|
| **Contenido** | ID, formato, subnicho, estado, estilo, tipo, fecha, archivo, métricas por red, intentos, último error | Casi todos los bloques | Todos los bloques |
| **Cerebro** | Aprendizaje, área, evidencia, confianza, piezas analizadas, estado | Cerebro y persona | Agente de contenido |
| **Actualidad** | Hallazgo, tipo, resumen, idea de contenido, fuentes, estado | Investigador | Agente de contenido |
| **Preguntas sin respuesta** | Pregunta, fecha, origen, respuesta del bot, estado | Bot | Persona |

**Emparejar Buffer con Notion:** Buffer no guarda el identificador de la ficha. Como cada pieza tiene una hora única, el sistema las une por la hora programada, con un margen de ±2 minutos.
