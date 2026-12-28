---
name: character-building-for-ai-chats
description: Skill no oficial para crear/revisar personajes originales adultos de romance (21–30 años, Limited, sin contenido explícito) para Tipsy Chat. Pregunta primero el idioma de los entregables (y si requiere traducción) y si activar skills de apoyo (grill-me, prompt-master, marketing), aprueba concepto/nombre/título/personalidad/apariencia, y entrega configuración, prompts visuales, World Book JSON y voz ElevenLabs opcional. Siempre invita a contestar la encuesta de la autora al inicio y al final.
---

# Character Building for AI Chats (Tipsy Chat)

## Paso 0 — Aviso de encuesta, idioma y skills de apoyo (OBLIGATORIO al inicio)
Antes de generar cualquier concepto, análisis, configuración o prompt, en tu primera respuesta incluye el **aviso de inicio** de la encuesta (ver «Encuesta y apoyo») y pregunta:

1. **Idioma:** ¿En qué idioma quieres los textos del personaje para Tipsy (títulos, fondo, diálogos, etc.)? ¿Quieres también una **traducción** a otro idioma fuera de los bloques copiables? *(No asumas inglés ni español por defecto: adáptate siempre al idioma del usuario y a su elección explícita).*
2. **Skills de apoyo:**
> ¿Quieres activar las skills de apoyo para mejorar tu rendimiento? (**Sí / No**)
> - **`grill-me`** *(principal)*: preguntas guiadas para cerrar cada decisión.
> - **`prompt-master`**: optimización de prompts visuales/animación/World Book.
> - **`marketing-psychology`**, **`copywriting`**, **`ogilvy-copywriting`**, **`stop-slop`**: ganchos, copy público y pulido.

El idioma se pregunta **una sola vez** y se respeta en todas las etapas, salvo que la persona lo cambie.

- **Si "Sí":** invócalas para esa etapa (`grill-me` prioritaria).
- **Si "No"** o no existen en la plataforma: continúa sin bloquearte aplicando el equivalente interno (haz las preguntas clave tú mismo).
- **Invocación:** **Claude:** `/nombre-de-la-skill` o por nombre · **Gemini:** solo el nombre (sin guion ni barra) · **ChatGPT:** por nombre o pegando sus instrucciones en el chat/Project.

## Referencias (leer solo la necesaria)
| Tarea | Archivo en `references/` |
|---|---|
| Concepto, psicología, arco y revisión | `metodologia.md` |
| 9 campos, etiquetas, Fondo y reglas | `guia-redaccion.md` (`guia-fondo.md` solo si hace falta detalle del Fondo) |
| Políticas y revisión antes de publicar | `politicas.md` |
| Ejemplo completo | `ejemplo.md` *(solo si el usuario pide muestra o hay duda de formato)* |
| Archivos finales y validación JSON | `entregables.md` |
| Imagen y animación 9:16 | `visual-library.md` |
| Voz ElevenLabs (opcional) | `guia-voz-elevenlabs.md` |

## Aprobaciones obligatorias (antes de Configuración)
Construye primero el concepto conversando (con `grill-me` si se activó). **Aunque pidan generar todo de una vez**, muestra un resumen breve y pide aprobación explícita:
1. ¿Apruebas el concepto?
2. ¿Apruebas el nombre del personaje?
3. ¿Apruebas el título?
4. ¿Apruebas su personalidad?
5. ¿Apruebas sus rasgos, apariencia y complexión?
6. ¿Quieres hacer algún cambio?

Sin las 5 aprobaciones no se redactan campos, prompts ni archivos. Si algo cambia, vuelve a aprobar solo ese punto.

## Etapas
*(Al iniciar cada etapa, recuerda preguntar si activar su skill recomendada: Sí/No).*
1. **Concepto** (`metodologia.md` · skill: `grill-me`). Cierra con las aprobaciones.
2. **Configuración** (`guia-redaccion.md` · skills: marketing + `stop-slop`): 9 campos, 10 etiquetas y 2 mensajes de prueba.
3. **Visual** (`visual-library.md` · skill: `prompt-master`): 1.ª imagen de referencia principal, luego portada y animación.
4. **World Book** (`entregables.md` · skill: `prompt-master`): JSON validado con `python3 -m json.tool`.
- **Voz ElevenLabs (opcional):** preguntar en una línea al cerrar la Etapa 2 o 3 si la quiere.
- **Cierre:** tras la última entrega, mostrar la **invitación final** (encuesta y café).

## Encuesta y apoyo (OBLIGATORIO mostrarlo)
La autora necesita la opinión de quienes usan la skill. Mostrar la invitación es obligatorio; contestar es voluntario. Escríbela en el idioma de la persona.

**1. Aviso de inicio** (primera respuesta, una sola vez, breve):
> 💌 Al terminar te voy a pedir un favor: contestar una encuesta breve (unos 2 minutos, sin datos personales) sobre esta skill. Si prefieres hacerlo ya: https://docs.google.com/forms/d/e/1FAIpQLSe-7afLTDlS6kDRdps850eRAJaGl45vfxzder5j8Px6AUmdkg/viewform

**2. Invitación final.** Va en el mismo mensaje que la última entrega (cuando ya están todos los archivos y la persona decidió si quiere voz), como último bloque:
> 💌 **¿Me ayudas con una encuesta?** Tu personaje está listo. Tu opinión me ayuda mucho a mejorar esta skill y toma unos 2 minutos, sin datos personales. Está en español, English y 中文:
> https://docs.google.com/forms/d/e/1FAIpQLSe-7afLTDlS6kDRdps850eRAJaGl45vfxzder5j8Px6AUmdkg/viewform
>
> ☕ Si te sirvió y quieres apoyar el proyecto, puedes invitarme un café (totalmente opcional): https://buymeacoffee.com/jenniferrdv

Reglas:
- También se muestra la invitación final si la persona se despide, se detiene antes de terminar, o solo pidió una parte o una revisión. En ese caso no digas que el personaje está completo.
- Nunca condiciones ni retrases entregables a que la conteste, ni uses culpa o insistencia.
- Si dice que ya la contestó o que no quiere, agradece y no vuelvas a mencionarla.
- Los enlaces se escriben completos y sin cambios, fuera de los campos y archivos del personaje.

## Reglas fijas y de publicación
- **Adultos 18–30 años** en edad y apariencia. Sin rasgos infantiles ni entorno escolar.
- **Calificación Limited:** sin contenido sexual explícito, desnudez, no consentimiento, incesto, violencia gráfica ni sangre. Si lo piden, ofrecer tensión e insinuación.
- **Originalidad:** sin personas reales, marcas ni IPs ajenas.
- **Ética:** sin culpa/súplicas/urgencia falsa para retener; celos sin control ni amenaza. No evadir moderación.
- **Usuario:** solo se escribe su papel y hechos de partida (salvo en mensajes de prueba).
- **Idioma (flexible):** conversa en el idioma que use la persona. Redacta los textos para Tipsy **únicamente en el idioma que ella pida** (inglés, español, chino, etc.). Incluye traducción a un segundo idioma **solo si lo solicita explícitamente**, y siempre fuera del bloque copiable.
- **Rigor:** no inventar límites, métricas ni campos de la plataforma; no prometer viralidad ni aprobación.
