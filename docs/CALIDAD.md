# Control de calidad, errores y seguridad

## Validaciones

| Punto | Qué se comprueba | Si falla |
|---|---|---|
| Contenido | Que cada carrusel traiga sus diapositivas y el guion de vídeo | No se guarda nada y salta la alerta |
| Investigación | Que haya fuentes de dos webs distintas | Se descarta el hallazgo |
| Cerebro | Que la respuesta tenga el formato previsto y haya datos suficientes | No se guarda, o solo se avisa |
| Publicación | Que la pieza tenga archivos y texto | Pasa a «Error» con el motivo |
| Buffer | El contenido de la respuesta, no solo el código HTTP | Se indica qué redes sí se programaron |
| Cierre | Que las 3 redes confirmen el envío | «Error» si hay un fallo o si no aparece nada en 6 horas |

## Límites de uso

| Recurso | Límite |
|---|---|
| OpenAI, agentes de contenido y análisis | 20 llamadas al día |
| OpenAI, gasto | 5 $ al mes |
| Investigación | 1 búsqueda al día |
| Buffer | 30 llamadas de programación al día |
| Bot | 20 mensajes por persona y 300 en total al día |

## Reintentos

- **OpenAI:** 2 intentos como máximo, con 5 segundos entre ellos.
- **Resto de servicios:** ninguno. Repetir una llamada de publicación puede duplicar contenido.

## Alertas

Los fallos del flujo principal envían un aviso por Telegram con el flujo, el nodo, el motivo y el enlace a la ejecución. Los problemas de una pieza concreta quedan además anotados en su ficha.

**Caso real:** una pieza llegó a publicación sin texto. El sistema no la publicó y la dejó en «Error». Se añadió el texto y salió en la fecha prevista.

## Simulacro de fallos

Un flujo de prueba provoca un error 429 (límite de peticiones). El 2 de diciembre hizo 2 intentos en 5,8 segundos, se detuvo y el aviso de prueba llegó a Telegram.

## Reglas del contenido

- Sin promesas de resultados, testimonios inventados ni consejos médicos.
- Sin marcas ni precios en las piezas.
- Con un texto que indica que el contenido se ha creado con IA.

## Seguridad

- Las claves se guardan en el gestor de credenciales de n8n, nunca en los nodos ni en la documentación.
- La clave de OpenAI y la integración de Notion tienen los permisos mínimos.
- El formulario de subida pide usuario y contraseña.
- Los archivos usan nombres difíciles de adivinar y se vacían después de publicarse.
- El servidor usa verificación en dos pasos y copias de seguridad.
