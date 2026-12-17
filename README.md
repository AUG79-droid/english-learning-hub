# English Learning Hub · v1.0

Aplicación estática personal para practicar inglés británico, C1 UNED y fluidez cotidiana.

## Empezar
Abre `index.html` en Chrome o Edge, o publícalo en GitHub Pages. No necesita instalación, dependencias, API, servidor ni cuenta dentro de la aplicación.

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub, por ejemplo `english-learning-hub`.
2. Descomprime este ZIP y sube **index.html** y **.nojekyll** a la raíz del repositorio (no a una subcarpeta). Puedes subir también este README.
3. En **Settings → Pages**, elige **Deploy from a branch** → **main** → **/ (root)** y pulsa Save.
4. Espera a que GitHub muestre el enlace publicado y guárdalo en favoritos. El enlace real depende de tu cuenta y nombre del repositorio.

La web es estática; si publicas un repositorio público, su vocabulario y código también serán públicos. Tu progreso permanece en el navegador; no se envía al repositorio.

## Qué incluye
- 85 palabras y expresiones, recuperadas de la hoja de vocabulario y de los ejercicios de la conversación, con ejemplos originales y 10 expresiones iniciales de inglés cotidiano (50 contextos de huecos).
- 45 ejercicios para los 11 tiempos verbales, con prioridad para present/past perfect simple y continuous.
- Bloques de cinco, traducción en ambas direcciones y huecos. En los bloques de traducción: dos aciertos por pregunta. En los bloques de Real Life: cinco contextos por expresión cuando hay suficientes ejemplos, 25 preguntas en total.
- Fallos y pasapalabra reaparecen después de hasta dos preguntas. «Ya me la sé» retira esa expresión del bloque. En «Mi vocabulario» se puede marcar una entrada como dominada o de uso activo.
- Comprobación automática flexible en mayúsculas, puntuación y algunas contracciones comunes. Las variantes válidas que no reconozca el motor se pueden aceptar manualmente.
- Speaking: situaciones, preguntas sucesivas y referencia de vocabulario; la lectura en voz alta usa la voz disponible del navegador. No escucha ni evalúa la voz automáticamente. Para diálogo y corrección personalizada, usa ChatGPT en modo voz.
- Repaso por fallos, recuperación espaciada, vocabulario practicado y tandas mixtas.
- Guardado de progreso y ronda en almacenamiento local del navegador.

## Añadir diez incorporaciones al día
En **Añadir / copias**, pega texto tabulado con tres columnas (inglés, español, ejemplos), o una lista JSON. Selecciona la fecha y pulsa Añadir a Real Life. Las palabras de una fecha se agrupan en tandas de cinco. Prepara cinco entradas de fluidez (chunks, phrasal verbs, verbos, adjetivos/sustantivos/adverbios) y cinco de vocabulario temático. Los 10 términos iniciales recuperados de la hoja son de fluidez; úsalo como punto de partida.

Para hacer cinco preguntas por palabra, añade cinco contextos distintos. En cada frase, encierra entre corchetes exactamente el fragmento que se debe completar. Separa los contextos con `~` si usas TSV. Ejemplo JSON (dos términos de demostración):
```json
[
  {
    "en": "Bring up",
    "es": "Sacar un tema",
    "examples": [
      "Could you [bring up] the issue at the meeting?",
      "I didn't want to [bring up] the subject.",
      "She [brought up] an interesting point.",
      "Let's not [bring up] the same problem again.",
      "He often [brings up] safety concerns."
    ]
  },
  {
    "en": "Colander",
    "es": "Escurridor",
    "examples": [
      "Drain the pasta in a [colander].",
      "I need a [colander] to rinse the vegetables.",
      "The [colander] is in the cupboard.",
      "Put the rice in a [colander] and rinse it.",
      "Wash the [colander] after cooking."
    ]
  }
]
```
Las entradas ya existentes no se duplican; sus nuevos ejemplos se incorporan. Si hay más de cinco contextos, cada ronda selecciona cinco al azar. Si faltan contextos, habrá menos preguntas. Las entradas sin huecos válidos se practican por traducción. No hay generación automática de frases, conexión a Google Sheets ni sincronización automática; las sesiones del chat pueden facilitar las próximas listas en JSON o TSV.

## Progreso
El historial del chat no se puede importar con fiabilidad. No se han dado por dominadas palabras sin tu confirmación. Marca las que ya sabes en Mi vocabulario o en una partida. Exporta una copia JSON antes de cambiar de navegador, limpiar datos o mover la aplicación de un archivo local a GitHub Pages. Restaura la copia desde Añadir / copias. Restaurar sustituye el progreso, conserva el vocabulario añadido en la copia y vuelve al menú (no reanuda una ronda antigua).
