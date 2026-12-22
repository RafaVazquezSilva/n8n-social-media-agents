# Sistema de agentes para redes sociales con n8n

**Sistema semiautomático que investiga, escribe, programa, publica, mide y aprende** en Instagram, TikTok y Facebook, construido con n8n autoalojado, OpenAI, Notion, Buffer y Telegram.

`En producción en diciembre de 2026` · `18 piezas publicadas en 3 redes` · `4 flujos de n8n` · `Actualmente en pausa`

---

## El problema

Mantener activo un canal en tres redes exige repetir cada semana el mismo trabajo: buscar temas, escribir guiones, adaptar los textos, programar, comprobar que todo ha salido, reunir las métricas y responder mensajes. Hecho a mano, es lento, y lo aprendido de una semana rara vez llega a la siguiente.

## La solución

Un ciclo semanal en el que cada agente deja su resultado en una memoria compartida (Notion) y el siguiente lo recoge. La persona interviene en dos puntos: **crea y sube las piezas**, y **decide qué aprendizajes se aplican**.

```mermaid
flowchart LR
    A["Investigador<br/>jueves 9:00"] --> B["Agente de contenido<br/>viernes 9:30"]
    B --> C(["Persona<br/>crea y sube las piezas"])
    C --> D["Publicación<br/>cada 15 min"]
    D --> E["Cierre<br/>cada hora"]
    E --> F["Métricas<br/>cada día 8:00"]
    F --> G["Cerebro<br/>lunes 9:30"]
    G --> H(["Persona<br/>aprueba aprendizajes"])
    H --> B
    classDef persona fill:#d6248a,stroke:#8f1259,color:#ffffff
    class C,H persona
```

## Los agentes

| Agente | Qué hace | Cuándo |
|---|---|---|
| **Investigador** | Busca tendencias en la web y descarta las que no tengan fuentes de dos webs distintas | Jueves |
| **Contenido** | Escribe 4 carruseles y sus 4 vídeos: guion, prompts de imagen y vídeo, texto de publicación y hashtags | Viernes |
| **Cerebro** | Compara las métricas y propone aprendizajes con su evidencia y nivel de confianza | Lunes |
| **Atención al cliente** | Responde por Telegram con una base de 50 preguntas aprobada; si no sabe algo, no lo inventa y avisa | 24 h |

Programar, publicar, cerrar y medir **no usa IA**: son reglas fijas en n8n, porque ahí interesa que el resultado sea siempre el mismo. Más detalle en [`docs/AGENTES.md`](docs/AGENTES.md).

## Stack técnico

| Componente | Papel |
|---|---|
| **n8n** (autoalojado) | Orquesta los agentes, los disparadores y las reglas |
| **Hostinger** (VPS, Ubuntu, Docker) | Aloja n8n y sirve los vídeos e imágenes con URL pública |
| **OpenAI API** | Redacción, análisis, búsqueda web y atención al cliente |
| **Notion API** | Memoria compartida: piezas, métricas, aprendizajes y hallazgos |
| **Buffer API** (GraphQL) | Programa en las 3 redes y devuelve las métricas |
| **Telegram** | Avisos y alertas para la persona, y bot de atención |
| **ChatGPT y Google Vids** | Creación manual de imágenes y vídeos con los prompts del agente |
| **Claude** | Asistente de desarrollo y documentación |

## Resultados

Del 3 al 19 de diciembre de 2026:

| Indicador | Resultado |
|---|---|
| Piezas publicadas en Instagram, TikTok y Facebook | 18 (10 vídeos y 8 carruseles) |
| Programadas por el sistema | 12, una al día durante 12 días seguidos |
| Programadas a mano, antes de activar ese bloque | 6 |
| Visualizaciones totales | 18.916 |
| Semanas de contenido generadas | 3 (24 fichas) |
| Hallazgos de actualidad con fuentes | 14 en 3 búsquedas |
| Análisis del Cerebro | 2, con un aprendizaje propuesto en cada uno |

> **Cómo leer estos datos:** demuestran que el sistema funciona de principio a fin, no que el canal haya crecido. Dos vídeos suman el 68 % de las visualizaciones, no hubo comentarios y la muestra es pequeña. El análisis completo está en [`docs/RESULTADOS.md`](docs/RESULTADOS.md).

## Control de calidad

- **Validación antes de guardar:** si la respuesta de un agente no cumple el formato, no se escribe nada y salta una alerta.
- **Límites de uso:** topes diarios de llamadas a OpenAI y Buffer, y de mensajes al bot.
- **Sin duplicados:** cada bloque comprueba el estado de la pieza antes de actuar.
- **Errores visibles:** cualquier fallo del flujo principal llega a Telegram con el nodo y el motivo.
- **Simulacro de fallos:** un flujo aparte provoca errores para comprobar que las protecciones responden.

Más detalle en [`docs/CALIDAD.md`](docs/CALIDAD.md).

## Limitaciones conocidas

- **Es semiautomático.** Las imágenes y los vídeos los crea una persona.
- **El ciclo de aprendizaje está construido, pero no llegó a completarse:** los dos aprendizajes quedaron en «Propuesto», así que ninguno influyó en el contenido.
- **Depende de Buffer**, cuyo plan gratuito admite 10 publicaciones programadas por canal.
- **La etiqueta de IA de Facebook se marca a mano**, porque Buffer no ofrece ese campo.
- **Las mejoras del 17 de diciembre** (vídeos de 15 s, series numeradas y republicación en TikTok) se diseñaron, pero no se aplicaron.

## Contenido del repositorio

```
├── README.md
├── docs/
│   ├── ARQUITECTURA.md   # flujos, bloques, estados y modelo de datos
│   ├── AGENTES.md        # qué recibe, decide y entrega cada agente
│   ├── CALIDAD.md        # validaciones, límites, errores y seguridad
│   ├── RESULTADOS.md     # métricas y lo que se aprendió de ellas
│   └── DECISIONES.md     # decisiones técnicas, descartes e incidencias
└── data/
    └── metricas.csv      # métricas de las 18 piezas
```

Este repositorio documenta el diseño y los resultados del sistema. **No incluye los flujos exportados ni los prompts completos.**

---

## English summary

A semi-automated multi-agent system for social media, built on self-hosted n8n with OpenAI, Notion, Buffer and Telegram. Agents research trends, write weekly content briefs, analyse performance and answer customer questions, while deterministic workflows handle scheduling, publishing, reconciliation and metrics. A person creates the final images and videos and approves what the system learns. In December 2026 it published 18 pieces across Instagram, TikTok and Facebook, 12 of them scheduled by the system on consecutive days. Known limitations, including the fact that the learning loop was built but never fully exercised, are documented openly.

---

## Autor

**José Rafael Vázquez Silva** · [GitHub](https://github.com/RafaVazquezSilva)

© 2026 José Rafael Vázquez Silva. Todos los derechos reservados. Publicado con fines de portafolio.
