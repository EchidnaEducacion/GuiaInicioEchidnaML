# Propuesta: el 2.8 pasa a lámpara de ambiente

Borrador para revisar. No forma parte de la guía ni se publica.

**Fecha:** 14/12/2026.

## Por qué

El 2.8 actual, Termómetro de colores, junta tres cosas nuevas:

- el **LED RGB**;
- la **mezcla de colores** con valores de 0 a 255;
- el **condicional anidado** (`si ... si no` dentro de otro) para tres zonas.

Ningún ejemplo de EchidnaBlocks (2.1–2.11) usa **variables** ni el bloque **`repetir`**: solo
aparecen en mejoras e ideas (ver «Variables» en `notas/pendientes.md`). El `repetir` lo sugiere
ya la pista del Mejóralo 1 del Semáforo («Busca un bloque que repita algo un número de veces»).

El proyecto nuevo se centra en el LED RGB (un solo elemento nuevo) y lleva el `repetir` y las
variables a un ejemplo.

El condicional anidado no se pierde:

- el Mejóralo 3 del Interruptor de luz («¿Quién manda?») pone un `si` dentro del `si no`;
- el ejemplo del Vúmetro (2.9) usa un `si ... si no` dentro de otro para tres niveles.

## El proyecto nuevo

Apartado por apartado, como lo tendría la guía.

### Título y cabecera

- **Título provisional:** «Lámpara de ambiente».
- **Imagen de cabecera:** puede servir la actual, `Mezclamos_colores.png`.

### 1. Qué vamos a hacer

Una **lámpara de ambiente** cuyo color cambia poco a poco, como las tiras LED de las
habitaciones.

Y entender cómo se forman los colores en una pantalla: cada **píxel** mezcla luz **roja**,
**verde** y **azul**, como el LED RGB.

### 1.1 Qué vamos a aprender

- El **LED RGB** y la **mezcla de colores** con valores de 0 a 255.
- El bloque **`repetir`**.
- Una **variable** que cambia en cada vuelta.

### 1.2 Qué vamos a usar

- **Componentes:** el LED RGB, con la lupa actual (`Lupa_LEDRGB.png`).
- **Programación:** el bloque `LED R G B`, como ahora (`bloque-led-rgb-naranja.svg`, con el
  naranja Echidna).

### 2.1 Replica el ejemplo

- Una variable `verde` empieza en `0`.
- Dentro de un `repetir 255`, `verde` sube `1` y se pone en el canal **G** del bloque
  `LED R G B`, con un `esperar` corto.
- Sin el `esperar`, el recorrido es tan rápido que no se ve. Es el mismo error que quitar el
  segundo `esperar` del Hola Mundo (allí el LED parece siempre encendido).

«Ver cómo funciona», en pseudocódigo, como en los demás proyectos. Por ejemplo:

```
verde vale 0.
REPITE 255 veces:
    --> Suma 1 a verde.
    --> Pon verde en el canal G del LED RGB (rojo y azul a 0).
    --> Espera un momento.
```

Al terminar, `verde` vale 255 y el LED se queda en verde con toda su intensidad.

### 2.2 Mejóralo

Cada mejora añade otro color, de menos a más difícil. Propuesta para revisar:

1. **La luz respira:** que el verde **baje** después de subir.
2. **Llega el rojo:** que después suba el rojo, y ver cómo verde y rojo juntos dan
   **amarillo**.
3. **Lámpara arcoíris:** que recorra también el **azul**.
4. **Todos los colores** (para el alumnado autónomo): `repetir` anidados para recorrer todas
   las mezclas. Aprovecha el programa de la idea actual «Todos los colores»
   (`programa-rgb-anidado.svg`). Advertir que recorrer los 16 millones de colores
   (256 × 256 × 256) tarda muchísimo: como reto, no como ejemplo.

### 2.3 Crea

Reto abierto con el **LED RGB**. Ideas posibles:

- **Termómetro de colores:** el ejemplo actual, con tres zonas (azul, verde y rojo según la
  temperatura).
- **Mezclador de colores:** un sensor para cada color.
- **Lámpara de noche:** cuando se hace de noche, el LED RGB se enciende en un color suave.

### 3. Reflexionamos

**Comprueba lo que sabes** (posibles preguntas):

1. ¿Cuántas vueltas da el `repetir`?
2. ¿Qué valor tiene la variable `verde` al terminar?
3. ¿Qué pasa si quitas el `esperar`?
4. ¿Cómo se forma el **amarillo** en un píxel de la pantalla?

**He conseguido** (filas posibles):

- Hacer que el LED RGB pase poco a poco del apagado al verde.
- Hacer que la luz respire (Mejóralo 1).
- Añadir el rojo y conseguir el amarillo (Mejóralo 2).
- Recorrer también el azul (Mejóralo 3).
- Recorrer todas las mezclas con `repetir` anidados (Mejóralo 4).

**Qué he aprendido** (filas posibles, una por objetivo del 1.1):

- Sé poner los valores de `LED R G B` para conseguir un color y explicar cómo se forma en un
  píxel.
- Sé decir cuántas vueltas da un `repetir`.
- Sé decir qué valor tiene una variable que cambia en cada vuelta.

Las dos con la tabla graduada (Hecha / Con ayuda / Todavía no) de los proyectos 2.1 y 2.3.

## Qué hay que cambiar en la guía si se aprueba

Lista, sin aplicar:

- **El archivo del 2.8** y su nombre (`docs/02-echidnablocks/08-termometro-de-colores.md`).
- **El enlace** de `docs/02-echidnablocks/index.md`. Por las reglas de navegación de
  `AGENTS.md`, también `nav` en `zensical.toml`, la lista de `docs/index.md` y la del
  `README.md`.
- **Las diapositivas del 2.8** (`slides/02-echidnablocks/08-termometro-de-colores.md`) y su
  tarjeta y miniatura en la web de Echidna (repo `EchidnaEducacion.github.io`).
- **Las imágenes del programa:** las crea el autor.
- **La sección «Variables» de `notas/pendientes.md`:** el primer ejemplo con variables pasaría
  a ser el 2.8.

Otras referencias al Termómetro de colores que habría que revisar:

- Diapositivas del 2.6 Interruptor crepuscular, notas del Crea: «los condicionales anidados
  para varias zonas se ven en 2.8 Termómetro de colores».
- Diapositivas del 2.7 Piano de frutas: la nota del Mejóralo 1 («el LED RGB se presenta en 2.8
  Termómetro de colores») y el cierre («Siguiente proyecto»).
- Diapositivas del 2.9 Vúmetro, notas de la portada: «Repite la estructura del Termómetro de
  colores».
- Diapositivas de la introducción (`00-introduccion.md`): la lista de proyectos.
- 3.3 Mando de inclinación, idea «Termómetro inteligente»: «Compáralo con los `si` del 2.8
  Termómetro de colores».
- `AGENTS.md`: el orden de conceptos («`si ... si no` dentro de otro (2.8 y 2.9)», «Las
  variables aparecen en los Mejóralo») y las excepciones de cuatro Mejóralo (hoy, 2.3 y 2.10).
- `notas/crea.md` (2.8) y `notas/rubricas.md` (2.8).
- Crea: las ideas «¿Sube o baja?» y «Todos los colores» salen del Crea (la segunda pasa al
  Mejóralo 4). La pista del «Mezclador de colores» remite a «Color gradual», que desaparece.

## Qué cambia en el libro

Solo como recordatorio: el libro se cambia allí (`libroEchidna`, capítulo 5,
`capitulos/itinerario.md`).

- La escalera del hardware (puntos 5 y 6).
- La tabla de los proyectos.
- El condicional anidado: ya no está en el termómetro de colores.
- Las variables y el `repetir`: llegan a un ejemplo.
- La lista de objetos de la finalidad: añadir la lámpara; la pantalla del móvil como millones
  de LED RGB.
- Las notas del 5.3.

## Análisis del 2.8b en la progresión (14/12/2026)

Revisión de `docs/02-echidnablocks/08b-lampara-de-ambiente.md` (borrador local) con el libro.
Conclusión: el cambio tiene sentido y mejora la progresión, pero el ejemplo trae demasiado
nuevo a la vez por los dos hilos.

### Hardware: mejora

- **Etapa 5 (salida analógica sola):** el LED RGB tiene ahora un proyecto propio, como la
  temperatura (2.5) para las entradas analógicas: primero se conoce el componente y después se
  usa para decidir. El termómetro juntaba las etapas 5 y 6.
- **Etapa 6 (entrada analógica que controla una salida analógica):** sale del ejemplo, pero no
  se pierde: está en el «Mezclador de colores» del Crea y, en pantalla, en el Mejóralo 4 de
  Movemos el echidna (velocidad proporcional a la inclinación). Responde a la duda 4.
- Las dos vueltas atrás del itinerario (piano de frutas y vúmetro) no cambian.

### Conceptos: mejora, con un problema

El `repetir` y las variables forman una escalera completa:

| | Se asoma en una mejora | Llega al ejemplo | Se vuelve a usar |
|---|---|---|---|
| `repetir` | 2.2, Mejóralo 1 (pista) | 2.8b | 2.11, Mejóralo 3 (el salto, 10 veces 5) |
| Variables | 2.3, Mejóralo 4 (`estadoLED`) | 2.8b | 2.9 (media, interruptor de palmada); 2.11, Mejóralo 4 (`velocidad`) |

Es el patrón de las mejoras que adelantan lo que el ejemplo trae después.

**El problema: los dos hilos del ejemplo.**

- **Carga:** el ejemplo junta el componente nuevo, la mezcla de colores, el `repetir`, la
  variable y el paralelismo. Más que el termómetro, que era lo que se quería evitar.
- **Orden:** el paralelismo llega al final del itinerario y en mejoras (vúmetro; Movemos el
  echidna, Mejóralo 3). Las diapositivas del 2.11 dicen «Es el primer proyecto con dos hilos
  de ejecución»: dejaría de ser cierto.
- **No hace falta:** con un solo programa funciona igual (dentro del `repetir`, `sumar 1 a R`
  y `LED R G B` con `R`). Los dos hilos vienen del programa de «Todos los colores», que es el
  Mejóralo 4.
- Si se quitan, cambian la pregunta 3 de «Comprueba lo que sabes» (por ejemplo, «¿Qué pasaría
  si quitamos `sumar 1 a R`?»), la línea de los dos hilos de «Qué vamos a aprender» y la fila
  de los dos programas de «Qué he aprendido».

### Otras observaciones

- **Sin `esperar`:** en Scratch, cada vuelta de un bucle espera a que se redibuje la pantalla
  (unas 30 por segundo), así que 255 vueltas tardan unos 8 segundos. Si EchidnaBlocks funciona
  igual, no hace falta `esperar`, y no se da el error del Hola Mundo que se proponía en el
  ejemplo. Comprobarlo en la placa.
- **`repetir` dentro de `por siempre`:** son dos bucles anidados en el ejemplo. Asumible (el
  `por siempre` se conoce desde el 2.1). Opción más sencilla: que la lámpara se encienda poco a
  poco una sola vez y que el `por siempre` llegue con el Mejóralo 1 (la luz respira).
- **Crea:** cuatro ideas. «Panel de control» trae otro evento (`al hacer clic en este
  objeto`); como es una idea abierta, no carga el ejemplo.

### Propuesta

1. Quitar los dos hilos del ejemplo: un solo programa; los hilos, solo en el Mejóralo 4.
2. Probar en la placa cuánto tarda el recorrido sin `esperar`.
3. Opcional: el ejemplo sin `por siempre`.

Decisión del autor: lo piensa.

## Dudas abiertas

1. **El título:** ¿«Lámpara de ambiente»?
2. **El color del ejemplo:** ¿verde?
3. **El `repetir`:** ¿se presenta antes, en el Mejóralo 1 del Semáforo?
4. **Un sensor:** ¿alguna mejora usa un sensor, para no perder la etapa «entrada analógica
   que controla una salida analógica»?

Decisión: pendiente.
