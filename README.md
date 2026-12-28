# Character Building for AI Chats

Skill no oficial para crear y revisar personajes originales de romance adulto (21–30 años, calificación **Limited**, sin contenido explícito) para **Tipsy Chat**.

---

## Perfil, ejemplo real y redes (por dónde empezar)

- **Perfil de Tipsy Chat:** **𝓙𝓮𝓷𝓷𝔂 ୨ৎ** · ID: `1796717025020939258`
- **Ejemplo de personaje creado con esta skill:** https://tipsy.chat/chat/1797729065914854165
- **TikTok:** https://www.tiktok.com/@jennny96_?_r=1&_t=ZS-9Cb0jhSn0f0 — *Probablemente todavía no haya nada, pero algún día subiré videos sobre cómo usar la skill, el proceso para mejorarla y tips para crear mejores personajes. ¡Sígueme si te interesa ver lo que viene!*

---

> 💌 **¿Ya usaste la skill? [Contesta la encuesta](https://docs.google.com/forms/d/e/1FAIpQLSe-7afLTDlS6kDRdps850eRAJaGl45vfxzder5j8Px6AUmdkg/viewform)** (unos 2 minutos).

> **Multilingüe y flexible:** la skill se adapta al idioma en el que le escribas (español, inglés, chino, etc.) y **no asume** que quieras los entregables en inglés. Al empezar te pregunta en qué idioma quieres tu personaje y si deseas una traducción adicional fuera de los bloques copiables.

---

## Instrucciones de uso (instalación rápida)

1. **Descarga** el archivo ZIP.
2. **Cárgalo según tu plataforma:**
   - **Claude:** súbelo como skill en la sección de **Plugins / Skills**.
   - **Gemini:** carga el archivo o pega las instrucciones en tu chat / Gem.
   - **ChatGPT:** sube los archivos a un **Project / GPT** o pega las instrucciones al inicio del chat.
3. **Empieza a conversar:** dile tu idea (o pide ayuda desde cero). La skill te guiará paso a paso y te pedirá confirmar cada decisión importante antes de generar los entregables.

---

## Metodología (cómo trabaja la skill)

Esta skill **no escupe un personaje genérico en un solo mensaje**. Trabaja por etapas para cuidar la coherencia narrativa, ahorrar tokens y asegurarte de que cada decisión sea realmente tuya:

### Paso 0 — Idioma y skills de apoyo (obligatorio)
Antes de empezar y al cambiar de etapa, la skill te pregunta:
- **¿En qué idioma quieres los textos del personaje y si deseas traducción a otro idioma?** (p. ej. solo en inglés, solo en chino, solo en español, o en inglés con traducción al español).
- *¿Quieres activar las skills de apoyo para mejorar tu rendimiento? (Sí / No)*

Funciona **con o sin** esas skills instaladas: si respondes **Sí**, las usa para potenciar esa etapa; si respondes **No** (o tu plataforma no las tiene), aplica el equivalente interno sin bloquearse.

### Etapa 1 — Concepto y psicología
Construye la idea contigo: conflicto central, arco emocional, primeros 5 segundos (descubrimiento, conversión y retención) y qué diferencia al personaje de los tropos saturados.

**Filtro obligatorio (5 aprobaciones):** antes de gastar tokens redactando la configuración completa, te muestra un resumen y espera tu visto bueno en:
1. Concepto
2. Nombre del personaje
3. Título
4. Personalidad
5. Rasgos, apariencia y complexión

### Etapa 2 — Configuración (9 campos + pruebas)
Redacta los 9 campos de Tipsy Chat en el idioma que elegiste (con traducción opcional si la pediste), sugiere **10 etiquetas** según el orden de la interfaz y entrega **2 mensajes de prueba** para verificar la voz y el comportamiento.

### Etapa 3 — Prompts visuales y animación
Primero genera el prompt de la **imagen de referencia principal** (para mantener consistencia) y luego los prompts de **portada** y **animación 9:16**.

### Etapa 4 — World Book (JSON)
Entrega el archivo de World Book en JSON validado (`python3 -m json.tool`) para darle continuidad al personaje en chats largos.

### Extra opcional — Voz (ElevenLabs)
Al cerrar la Etapa 2 o 3 te pregunta en una línea si quieres crear la voz. Si aceptas, genera el prompt de *Voice Design*, 3 muestras emocionales y un guion largo de calibración.

---

## ¿Por qué usar las skills secundarias? (y sus enlaces)

La skill principal funciona por sí sola, pero combinarla con estas skills opcionales **eleva mucho la calidad del resultado final**, porque cada una aporta un criterio especializado en la etapa exacta donde hace falta:

| Skill | En qué etapa brilla | Por qué mejora tu personaje | Enlace |
|---|---|---|---|
| **Grill Me** (`grill-me`) | **Concepto (Etapa 1)** *(la más importante)* | Te hace preguntas directas e incisivas antes de redactar, destapa huecos en la historia y te ayuda a tomar decisiones firmes en lugar de conformarte con la primera idea genérica. | https://github.com/mattpocock/skills |
| **Prompt Master** (`prompt-master`) | **Visual y World Book (Etapas 3 y 4)** | Convierte tus ideas en prompts limpios, estructurados y optimizados para modelos de imagen, video y sistema, evitando detalles contradictorios y mejorando la consistencia visual. | https://github.com/nidhinjs/prompt-master |
| **Marketing Psychology** (`marketing-psychology`) | **Configuración (Etapa 2)** | Aplica principios reales de psicología de atención y retención (curiosidad, contraste, anclaje emocional) para que el personaje detenga el scroll y den ganas de seguir chateando. | https://github.com/coreyhaines31/marketingskills |
| **Copywriting** (`copywriting`) | **Configuración (Etapa 2)** | Afila el eslogan (*tagline*), la descripción y el mensaje de apertura para que vendan la fantasía narrativa desde la primera línea. | https://github.com/coreyhaines31/marketingskills |
| **Ogilvy Copywriting** (`ogilvy-copywriting`) | **Configuración (Etapa 2)** | Refuerza los textos públicos con claridad, promesa concreta y voz propia, evitando descripciones vagas o aburridas. | https://github.com/boraoztunc/skills |
| **Stop Slop** (`stop-slop`) | **Configuración (Etapa 2)** | Limpia clichés, frases robóticas y tics típicos de IA para que la prosa y los diálogos suenen humanos, naturales y con personalidad. | https://github.com/hardikpandya/stop-slop |

---

## Cómo invocar las skills según la plataforma

| Plataforma | Cómo activar |
|---|---|
| **Claude** | Escribe `/nombre-de-la-skill` (ej. `/grill-me`, `/prompt-master`) o pídela por nombre. |
| **Gemini** | Basta con mencionar el nombre de la skill (sin guion ni barra, ej. `grill-me`). |
| **ChatGPT** | No suele usar *slash commands* externos para skills; menciónala por su nombre o pega sus instrucciones en el chat/Project. |

---

## Encuesta y donaciones
- 💌 **Encuesta (español, English, 中文; unos 2 minutos, sin datos personales):** [Contesta aquí](https://docs.google.com/forms/d/e/1FAIpQLSe-7afLTDlS6kDRdps850eRAJaGl45vfxzder5j8Px6AUmdkg/viewform). Me ayuda muchísimo a mejorar la skill. La skill te la recordará al empezar y al terminar.
- ☕ **Donaciones (opcional, cero presión):** si te sirvió y quieres apoyar este proyecto, puedes invitarme un café en [Buy Me a Coffee](https://buymeacoffee.com/jenniferrdv).

## Créditos
Basado en `character-development-assistant` de **abdulsamad94** (https://github.com/aiskillstore/marketplace), reescrito y ampliado por **Jennifer**.
