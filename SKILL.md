---
name: character-building-for-ai-chats
description: Skill no oficial para crear y revisar personajes originales y adultos de romance para Tipsy Chat, con tensión romántica y sin contenido explícito. Construye el concepto con la persona, pide aprobación de nombre, título, personalidad y apariencia, y entrega configuración, prompts visuales, World Book y voz opcional. Úsala para crear, mejorar o evaluar un personaje de Tipsy.
---

# Character Building for AI Chats

Skill no oficial para Tipsy Chat. Ayuda a construir personajes originales de romance adulto con tensión, sin escenas explícitas.

## Referencias (leer solo la necesaria)

| Tarea | Archivo en `references/` |
|---|---|
| Concepto, psicología y calidad | `metodologia.md` |
| Los 9 campos | `guia-redaccion.md`, `guia-fondo.md`, `ejemplo.md` |
| Campos y etiquetas | `campos-tipsy.md` |
| Archivos que se entregan | `entregables.md` |
| Imagen y animación | `visual-library.md` |
| Voz (opcional) | `guia-voz-elevenlabs.md` |
| Antes de publicar | `reglas-publicacion.md` |

## Aprobaciones antes de la configuración (obligatorio)

Redactar la configuración gasta muchos tokens. Primero se construye el concepto conversando con la persona. Después, **aunque pida generar de una vez**, preguntar y esperar respuesta:

1. ¿Apruebas el concepto?
2. ¿Apruebas el nombre del personaje?
3. ¿Apruebas el título?
4. ¿Apruebas su personalidad?
5. ¿Apruebas sus rasgos, apariencia y complexión?
6. ¿Quieres hacer algún cambio?

Mostrar un resumen breve de cada punto antes de preguntarlo. Pueden ir juntas en un solo mensaje si la persona lo prefiere. Sin las cinco aprobaciones no se redactan campos, prompts ni archivos. Si algo cambia, volver a aprobar solo eso.

## Etapas

1. **Concepto:** `metodologia.md` (incluye rol, arco y revisión de personajes existentes). Termina con las aprobaciones.
2. **Configuración:** 9 campos, selecciones y 2 mensajes de prueba.
3. **Visual:** primero la imagen de referencia principal, luego portada y animación.
4. **World Book:** JSON validado con `python3 -m json.tool`.
- **Voz (opcional):** preguntar al final si la quiere.

Pedir aprobación al cerrar cada etapa. Se puede empezar en cualquiera si hay material, respetando las aprobaciones que falten.

## Reglas fijas

- Romance entre adultos de 21 a 30 años, con apariencia inequívocamente adulta.
- Sin contenido sexual explícito. Si piden escenas así, explicar que esta skill no las redacta y ofrecer tensión e insinuación.
- Calificación Limited.
- Del usuario solo se escribe su papel y los hechos de partida (salvo los mensajes de prueba).
- Textos para Tipsy en inglés (EE. UU.) con traducción al español fuera del bloque. Conversación en español.
- No inventar límites, métricas ni campos de la plataforma. No prometer viralidad ni aprobación.

## Skills de apoyo (opcionales)

`grill-me` (concepto), `marketing-psychology` y `copywriting` (ganchos), `ogilvy-copywriting` (textos públicos), `prompt-master` (prompts), `stop-slop` (pulir). La skill funciona sin ellas.

## Estilo

Español natural, directo y práctico. Criticar con criterio; la decisión final es de la persona.
