# Tipsy Entregables v3.0

Qué archivos se entregan, qué contiene cada uno y los criterios del World Book.

## Regla

Cada personaje se entrega en **3 archivos**, descargables, uno al cerrar su etapa. El chat solo resume; el contenido completo va en el archivo. Un personaje está terminado cuando existen los tres. Las etapas pueden producirse en cualquier orden o aportarse ya hechas .

| Archivo | Nombre | Etapa | Contenido |
|---|---|---|---|
| 1. Configuración | `<Nombre>_01_Configuracion.txt` | 2 | 9 campos listos para pegar, selecciones y 2 mensajes de prueba |
| 2. Prompts visuales | `<Nombre>_02_Prompts_Visuales.md` | 3 | Dirección de arte y prompts de imagen (ChatGPT, dos referencias) y de animación |
| 3. World Book | `<Nombre>_03_WorldBook.json` | 4 | Entradas de lore activables (formato Lorebook con `key`) |
| 4. Voz (opcional) | `<Nombre>_04_Voz_ElevenLabs.md` | Opcional | Solo si se pide: prompt de Voice Design, 3 guiones, 1 guion continuo y ajustes (Eleven v4) |

La etapa 1 (concepto) no genera entregable. La ficha `Personaje_<Nombre>.md` es memoria interna, no un cuarto entregable.

**Antes de cualquier archivo** deben estar aprobados concepto, nombre, título, personalidad y apariencia con complexión (ver `SKILL.md`).

## Idioma

Todo lo que se pega en Tipsy va en el **idioma que eligió la persona** (Paso 0). Solo si pidió traducción, va debajo de cada bloque con la etiqueta «Traducción (no pegar)». Los encabezados y las explicaciones van en el idioma de la conversación. Los prompts de imagen y animación van en inglés.

## Archivo 1: Configuración

Contiene, en este orden: los 9 campos, las selecciones y los **mensajes de prueba**.
Cómo se escribe cada campo, empezando por el Fondo: `guia-redaccion.md`. Modelo de forma: `ejemplo.md`. Campos, etiquetas y límites: `guia-redaccion.md`. Revisión antes de publicar: `politicas.md`.

### Mensajes de prueba (obligatorios)

Dos mensajes escritos desde la perspectiva de quien chatea con el personaje, para evaluar personalidad, coherencia, voz, interacción, reacciones y cumplimiento de las instrucciones narrativas. Van al final del archivo 1 bajo el encabezado `## 10. Mensajes de prueba (no se pegan en Tipsy)`.

- **Mensaje A — apertura.** Responde al Opening de forma libre y natural. Evalúa: voz reconocible desde la primera línea, coherencia con el Opening, longitud y ritmo según la Response Configuration, ausencia de control sobre `{{user}}`, cierre abierto.
- **Mensaje B — presión.** Una acción que fuerza una reacción, elegida según el mayor riesgo del concepto: negar un «recuerdo», preguntar el secreto de frente, rechazar, provocar o desconfiar. Evalúa: personalidad bajo presión, manejo de secretos, consecuencias, límites y respeto de las instrucciones narrativas.
- Cada mensaje: bloque copiable en el idioma elegido (25–80 palabras) + traducción si se pidió + **Evalúa** (3–5 criterios, en el idioma de la conversación) + **Falla si** (señales concretas, en el idioma de la conversación).
- Son entradas externas de evaluación: no se pegan en Tipsy, no son un campo, no añaden hechos canónicos sobre el personaje y no revelan secretos. Son la única excepción a la regla de no escribir palabras de `{{user}}`.
- Claude los entrega con sus criterios; no afirma que se hayan probado en Tipsy hasta que el usuario lo confirme.

## Archivo 2: Prompts visuales

Destino: ChatGPT. Todo prompt de imagen usa **dos imágenes de referencia**: identidad y pose (la referencia principal se crea primero, solo con la descripción aprobada). Método y plantillas: `visual-library.md`.

0. **Validación previa obligatoria:** NO generar este archivo hasta que la apariencia del personaje esté aprobada explícitamente.
1. Dirección de arte (idioma de la conversación): concepto de portada, emoción, detalle que no encaja, paleta, estilo, encuadre.
2. Bloque de identidad (inglés), derivado del campo Apariencia, reutilizado sin cambios.
3. **Prompt de Imagen de Referencia Principal del Personaje** (base obligatoria para todos los prompts): un solo personaje, vista de 3/4 o medio cuerpo, pose neutra, rostro claramente visible, peinado y ropa definidos, buena iluminación y detalles nítidos, fondo sencillo y despejado; evitar posturas extremas, recortes excesivos o varios personajes. Se combina con una **segunda referencia opcional solo para la pose**.
4. Prompt de portada principal.
5. Variantes A/B/C de portada.
6. Prompt de escena del Opening.
7. Prompt de avatar animado.
8. Negativos.
9. Checklist de revisión.

Cada prompt: bloque copiable en inglés, resumen de una línea en el idioma de la conversación y qué imagen adjuntar como Imagen 1 (identidad) e Imagen 2 (pose). Si no hay generador disponible en la conversación, el usuario genera y sube las imágenes para revisión. Las imágenes se generan después de aprobar dirección de arte y prompts.

## Archivo 3: World Book

Aquí se define qué entra y con qué formato.

**Principio:** el Fondo y la Response Configuration están siempre en el contexto; el World Book solo entra cuando una palabra clave lo activa. Por eso contiene **lo que el chatbot necesita recuperar a demanda para dar continuidad**, sin repetir el Fondo.

**Prioridad de contenido:**
1. Personajes secundarios: lo que quieren, saben y creen, cómo hablan y qué tienen con otros. Solo el detalle que el Fondo no da.
2. Relaciones entre personajes y facciones.
3. Lugares con detalle usable en escena.
4. Acontecimientos y cronología: qué pasó, cuándo y quién lo sabe.
5. Reglas del mundo ampliadas: costos, excepciones y consecuencias (el Fondo guarda la versión corta).
6. Objetos, organizaciones o términos propios que tengan reglas.

**No entra:** texto copiado del Fondo; rasgos o psicología del protagonista; ambiente decorativo; biografía que nunca se usará en chat; palabras, acciones o estados de `{{user}}`; instrucciones de estilo o contenido sexual explícito; explicaciones sobre cómo funciona el lore.

**Reglas de cada entrada:**
- Un tema, autosuficiente, sin depender de otras entradas.
- Palabras clave: 3–6, específicas (nombre, apodos, término propio). Evitar palabras que aparezcan en casi todos los turnos.
- Contenido de unas 50–120 palabras (orientación del estudio, no es un límite de Tipsy), en tercera persona y presente, hechos antes que adjetivos, con qué sabe y qué ignora cada personaje.
- Secretos: viven en el Fondo con su escalera de revelación. En el World Book solo van pistas ya visibles, y toda entrada que roce un secreto indica la condición para revelarlo.
- Fusionar entradas que compartan tema o palabras clave. Cantidad: la mínima que cubra lo recuperable (orientación 6–12; sin límite oficial verificado).
- Coherencia exacta con el Fondo en nombres, edades y hechos. En el idioma elegido, texto plano. La traducción, si se pidió, va en un archivo aparte o en el chat, nunca dentro del JSON.

Con esquema de Tipsy verificado (un JSON exportado o documentación que aporte la persona): usarlo. Sin esquema: entregar como **borrador neutral del estudio** y decir junto al archivo que la compatibilidad con Tipsy no está verificada.

```json
{
  "entries": {
    "0": {
      "uid": 0,
      "key": ["keyword1", "keyword2", "keyword3"],
      "keysecondary": [],
      "comment": "Entry Title",
      "content": "Self-contained lore entry in the chosen language.",
      "constant": false,
      "selective": true,
      "selectiveLogic": 0,
      "addMemo": true,
      "order": 100,
      "position": 0,
      "disable": false,
      "excludeRecursion": false,
      "preventRecursion": false,
      "probability": 100,
      "useProbability": true,
      "depth": 4,
      "role": null
    }
  }
}
```

*Usar siempre `"key"` (no `"keywords"`) en formato Lorebook estándar para maximizar compatibilidad con Tipsy; si la plataforma rechaza el archivo, pedir captura del error o un JSON exportado de ejemplo.*

## Antes de entregar

- Los tres archivos coinciden en nombre, edad, apariencia, secretos y tono.
- Sin HTML, sin `[[char]]`, sin acciones ni palabras de `{{user}}` (salvo los mensajes de prueba, fuera de los campos).
- Textos en el idioma elegido, pasados por `stop-slop` si está disponible, con traducción solo si se pidió.
- Revisado con la lista de `politicas.md`.
- Sin contenido sexual explícito en textos ni imágenes. Opening, Descripción y portada o video sincronizados.
- Archivo 1 incluye los 2 mensajes de prueba con «Evalúa» y «Falla si».
- Archivo 2 usa Imagen 1 = identidad e Imagen 2 = pose y respeta la Apariencia aprobada.
- JSON validado con `python3 -m json.tool`; si la plataforma no puede ejecutar código, decir que no se validó.
- Después de la última entrega: invitación final a la encuesta (`SKILL.md`).
- Lo no verificado, declarado.
