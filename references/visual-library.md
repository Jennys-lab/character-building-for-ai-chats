# Tipsy Visual & Motion Prompt Library v5.0

Construcción de prompts, referencias, edad visual, portada y animación.

## 1. Qué hace que una portada detenga el desplazamiento

Ningún rasgo garantiza viralidad. No hay datos de portadas en Tipsy: son puntos de partida para probar.

| Rasgo | Cómo pedirlo |
|---|---|
| Rostro que se lee al instante | Primer plano o plano medio corto, rostro grande, sin pelo ni sombra tapando los dos ojos |
| Mirada a cámara | `direct eye contact with the viewer` |
| Imagen y título cuentan lo mismo | El gesto u objeto ilustra el conflicto del título |
| Una sola emoción con contradicción | Ojos dicen una cosa, boca o mano otra |
| Un detalle que no encaja | Un solo objeto o señal: anillo en la mano equivocada, camisa mal abotonada, carta rota |
| La usuaria está dentro | Él mira, ofrece, bloquea o espera algo de quien mira |
| Un solo personaje, de cerca | Un adulto, encuadre cercano, mirando a cámara |
| Contraste figura–fondo | Un color dominante, un acento, fondo simple |
| Luz que lleva a los ojos | Luz principal en el rostro, contraluz que recorte la silueta |
| Silueta reconocible | Un rasgo de peinado, prenda o forma propio del personaje |

**Estilo (anime, semirrealista, realista):** no hay ganador universal. Elegir por género y concepto, y probar.

**Errores que matan la portada:** cuerpo entero diminuto, tres ideas compitiendo, fondo recargado, texto dentro de la imagen, pose de catálogo sin situación, belleza perfecta sin intención.

## 2. Composición

- Vertical 9:16, mínimo 768 × 1360.
- El recorte de la tarjeta de Tipsy está SIN VERIFICAR. Por precaución: ojos entre el 28% y el 38% desde arriba, rostro y detalle clave en los dos tercios centrales, 20–25% inferior sin nada importante.
- Comprobar en miniatura (unos 150 px de ancho) y recortada en cuadrado: deben seguir leyéndose emoción y detalle.
- Jerarquía: ojos → expresión → detalle narrativo → ambiente.

## 3. Edad visual

- **Objetivo: aparentar la edad declarada (21–30), inequívocamente adulto.**
- En el prompt se escribe la edad declarada: `[age]-year-old adult`.
- Adulto se pide en positivo: `mature adult proportions, defined adult bone structure, adult neck and shoulders, adult hands`. Sin `boy`, `girl`, `teen`, `boyish`, `schoolboy/schoolgirl`, uniforme escolar, rostro de bebé, mejillas redondeadas infantiles ni poses o entornos que sugieran minoría de edad.
- Ante cualquier duda de que se lea como menor, se descarta (§11).

## 4. Referencias: siempre dos

| Imagen | Papel | Se toma | Se ignora |
|---|---|---|---|
| **1. Identidad** | Personaje base aprobado | Rostro, pelo, piel, complexión y señas | Pose y fondo |
| **2. Pose y composición** | Referencia de encuadre | Pose, ángulo, manos y cámara | Rostro, pelo, ropa, fondo, estilo, elementos modernos, tatuajes y texto |

- La apariencia aprobada es la fuente de verdad; si una referencia la contradice, gana el texto.
- Sin personas reales identificables, fanart, personajes ajenos, marcas de agua ni logos.
- Si una referencia parece de una persona menor o de edad ambigua, no se usa.

## 5. Cómo se construye un prompt

Orden: **uso y formato → referencias y sus papeles → identidad y edad → acción, mirada y manos → composición → luz → color → escenario → vestuario → estilo → cierre**.

1. Escribir en inglés, en frases descriptivas, no en listas de etiquetas.
2. Traducir lo abstracto a algo visible. No `mysterious`; sí `half of his face in shadow, one eyebrow slightly raised`.
3. Nombrar materiales, luz, colores y técnica.
4. Decir encuadre, ángulo, mirada y qué hacen las manos.
5. Describir lo que sí se quiere. ChatGPT no tiene campo de negativos: cerrar con una línea breve (`no text, no watermark, no logo, no extra fingers`) y llevar la edad en positivo dentro del bloque de identidad.
6. Iterar un cambio por vez y repetir lo que no debe cambiar.
7. No pedir personas reales, artistas, obras ni marcas.
8. Vestuario, entorno y atmósfera salen del personaje (Fondo, Opening, reglas del mundo), no de la imaginación del prompt.

## 6. Bloque de identidad

Se deriva del campo *Apariencia* y se copia sin cambios en cada prompt del personaje (2–4 líneas):

```text
A [age]-year-old adult [man/woman], unmistakably adult: mature adult proportions, defined adult bone structure, adult neck, shoulders and hands. [Height/build in one phrase]. [Face shape, eyes (color), brows, nose, lips], [skin tone and texture], [hair: color, length, shape], [2–3 signature marks from the sheet].
```

## 7. Prompt maestro de portada (dos referencias)

Rellenar los corchetes. Borrar las líneas que no aporten.

```text
Create a vertical 9:16 character cover for a romance chat app. It must read clearly as a small thumbnail.

REFERENCES (attached in this order):
Image 1 is the IDENTITY reference: keep this face, hair, skin tone, build and signature marks.
Image 2 is the POSE and COMPOSITION reference: copy only pose, head angle, hand position and framing. Ignore its face, hair, clothing, background, style, modern elements, tattoos and text.
Where the text below describes clothing, expression or setting, the text wins over the references.

CHARACTER: [IDENTITY BLOCK from section 6]

MOMENT: He is [specific action happening right now]. He makes direct eye contact with the viewer. His eyes show [emotion A] while his mouth [shows emotion B]. His [hand] [meaningful gesture with one object]. The one detail that feels wrong: [detail].

COMPOSITION: Medium close-up, [eye-level / slightly low / slightly high angle], following the pose of Image 2 but reframed so the face is large in the upper third, eyes about one third from the top. [He] slightly off-center. Lower quarter calm and uncluttered.

LIGHT: [soft/hard] key light from [direction] on the face, clear catchlights in both eyes, [color] rim light separating hair and shoulders from the background.

COLOR: dominant [color], single accent [color] on [object or eyes].

SETTING: [place from the character's world], simplified and out of focus, only [1–2 cues].

WARDROBE: [garment, material, fit from the sheet], [one story clue on the clothing].

STYLE: [style block from section 8], sharp focus on the eyes, cinematic depth of field.

Single character, anatomically correct hands, no text, no watermark, no logo.
```

### Ejemplo de relleno (demostración, no es un personaje aprobado)

```text
Create a vertical 9:16 character cover for a romance chat app. It must read clearly as a small thumbnail.

REFERENCES (attached in this order):
Image 1 is the IDENTITY reference: keep this face, hair, skin tone, build and signature marks.
Image 2 is the POSE and COMPOSITION reference: copy only pose, head angle, hand position and framing. Ignore its face, hair, clothing, background, style, modern elements, tattoos and text.
Where the text below describes clothing, expression or setting, the text wins over the references.

CHARACTER: A 26-year-old adult man, unmistakably adult: mature adult proportions, defined adult bone structure, adult neck, shoulders and hands. Lean build. Narrow dark eyes, straight nose, tousled black hair falling over one eyebrow, a small healed cut on his lower lip.

MOMENT: He has just opened his apartment door at night and blocks the way with one forearm on the frame. He makes direct eye contact with the viewer; his eyes look worried while his mouth forms a lazy half smile. In his other hand he holds a woman's house key on a red ribbon. The one detail that feels wrong: his shirt is buttoned one button off.

COMPOSITION: Medium close-up, slightly low angle, following the pose of Image 2 but reframed so the face is large in the upper third. Slightly off-center, lower quarter calm.

LIGHT: warm hallway light on one side of his face, cool blue rim light from the room behind, catchlights in both eyes.

COLOR: dominant deep blue, single red accent on the ribbon.

SETTING: door frame and blurred window as the only background cues.

WARDROBE: loose white cotton shirt.

STYLE: polished semi-realistic digital painting, painterly skin with subtle texture, detailed reflective eyes, soft edges, sharp focus on the eyes, cinematic depth of field.

Single character, anatomically correct hands, no text, no watermark, no logo.
```

## 8. Bloques de estilo

Usar uno y mantenerlo en todas las piezas del personaje.

- Semirrealista: `polished semi-realistic digital painting, painterly skin with subtle texture, detailed reflective eyes, soft edges`
- Anime / manhwa: `high-quality contemporary manhwa illustration, clean confident linework, soft cel shading, luminous eyes, adult facial proportions`
- Fotorrealista (persona inventada): `photorealistic portrait, 85mm lens look, natural skin pores, shallow depth of field`

## 9. Piezas, consistencia y variantes

1. **Referencia principal** (§12). Se genera y aprueba primero: fija la identidad. Después, la **portada** (§7).
2. **Bloque de identidad** (§6): idéntico en todas las piezas.
3. **Variante, Opening o expresión** (misma identidad, otra pose):

```text
Image 1 is the IDENTITY reference (the approved character): keep the same face, facial proportions, hair, apparent age and signature marks exactly as established. Image 2 is the POSE reference: copy only pose, head angle, hand position and framing. Change only: [expression / pose / wardrobe / setting]. Keep the same art style and lighting quality.
```

4. **Escena del Opening:** plano medio, el personaje en el lugar y momento del primer mensaje, con el entorno del Opening.
5. **Expresiones** (opcional): neutra, provocadora, vulnerable, molesta; una por imagen.
6. **Variantes A/B de portada:** tres portadas que cambian **una** variable; el resto igual: A mirada y expresión · B gesto u objeto narrativo · C color y luz, o encuadre. Prueba de 5 segundos con adultos; tras publicar, registrar aperturas y chats.

**Paso de cohesión:** si una edición se ve «pegada», unificar tono de piel, proporción entre cuello y hombros y dirección de la luz entre rostro y torso.

## 10. Animación (avatar GIF/MP4 9:16)

Parte de la portada aprobada como única referencia. Movimiento mínimo y un solo gesto con intención. La herramienta de animación no está definida ni verificada por el estudio: el prompt es genérico y se adapta a la que se use.

```text
Animate Image 1 as a seamless 4-6 second vertical loop. Keep face, apparent age, hair, clothing and composition identical. Camera locked. Only: slow breathing, one natural blink, [one intentional micro-action: gaze shifts to the viewer / fingers tighten on the object], slight movement of hair and [fabric / light]. End on the same pose as the first frame. No morphing, no new objects, no text.
```

**Bucle perfecto:** usar la misma imagen como fotograma inicial y final (Start Frame = End Frame).

**Generadores con moderación estricta:** prompts sobrios, con ropa completa, sin desnudez ni poses sexualizadas. Si se rechaza, se ajusta el contenido; no se intenta evadir el filtro.

Video de introducción (opcional): 6–8 s, una acción, un cambio de expresión y un movimiento de cámara lento; sin diálogos que hablen por `{{user}}`.

## 11. Revisión antes de entregar una imagen

| Criterio (0–2) | Pregunta |
|---|---|
| Lectura | ¿En 1 segundo se ve rostro y emoción? |
| Intriga | ¿Hay algo que quiero que me expliquen? |
| Papel | ¿Siento que me lo hace a mí? |
| Coherencia | ¿Coincide con título, tagline y la Apariencia aprobada? |
| Identidad | ¿Se distingue de otras portadas del género? |

Mínimo 8/10 y ningún cero (filtro interno).

**Descartar siempre:** parece menor de 18, tiene rasgos infantiles o edad ambigua; manos o rostro deformes; texto, marcas o logos; parecido con una persona real o un personaje ajeno; contradice la Apariencia aprobada; imagen pública con desnudez o poses y ropa excesivamente sexualizadas.
**Revisar (no descartar):** aparenta una edad adulta distinta de la declarada.

## 12. Imagen de referencia principal del personaje (obligatoria antes de portadas)

**Regla dura:** no generar ningún prompt de portada ni archivo `_02_Prompts_Visuales.md` hasta que el usuario **valide y apruebe la apariencia** del personaje (edad adulta, rostro, piel, ojos, pelo, complexión, señas/tatuajes y vestuario).

Una vez aprobada la apariencia, el **primer prompt** que se entrega es siempre el de la **imagen de referencia base del personaje**, que luego se usará como referencia de identidad en **todos** los demás prompts como Imagen 1 (la pose va en la Imagen 2):
- Un solo personaje
- Vista de 3/4 o de medio cuerpo
- Pose neutra
- Rostro claramente visible
- Peinado y ropa definidos
- Buena iluminación y detalles nítidos
- Fondo sencillo y despejado
- Evita posturas extremas, recortes excesivos o varios personajes
