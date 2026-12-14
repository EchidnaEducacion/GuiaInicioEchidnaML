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

## Dudas abiertas

1. **El título:** ¿«Lámpara de ambiente»?
2. **El color del ejemplo:** ¿verde?
3. **El `repetir`:** ¿se presenta antes, en el Mejóralo 1 del Semáforo?
4. **Un sensor:** ¿alguna mejora usa un sensor, para no perder la etapa «entrada analógica
   que controla una salida analógica»?

Decisión: pendiente.
