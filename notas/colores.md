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

Decisión del autor: ver la sección siguiente.

## Decisión del autor: se mantienen los dos hilos (14/12/2026)

El autor descarta quitar los hilos del ejemplo: con un solo hilo, las mejoras se complican
mucho, porque hay que controlar a la vez las variables y el LED RGB, y mezclar las dos ideas
perjudica más de lo que ayuda. Con dos hilos, **un programa calcula** (cambia las variables) y
**otro muestra** (pone las variables en el LED). Las mejoras solo tocan el programa que calcula;
el que muestra no cambia. Conviene que «Ver cómo funciona» lo diga con esas palabras.

Nueva secuencia, una cosa nueva en cada paso:

- **Ejemplo:** un solo `repetir`, sin `por siempre`: la lámpara se enciende poco a poco una
  vez. Dos hilos: el que calcula `R` y el que la pone en el LED.
- **Mejóralo 1:** desvanecimiento: otro `repetir` que resta 1 a `R`.
- **Mejóralo 2:** un `por siempre`, para que la luz respire sin parar.
- **Mejóralo 3:** lo mismo con `G` y `B`, **un hilo para cada color**: tres hilos que calculan
  a la vez, más el que muestra (decisión del autor: más sencillo que ampliar un solo hilo).
- **Mejóralo 4:** cambiar los tiempos. Más despacio, con un `esperar` dentro del `repetir`;
  más deprisa, sumando más en cada vuelta (`sumar 5`), porque, si EchidnaBlocks funciona como
  Scratch, cada vuelta espera al redibujado de la pantalla. Con tiempos distintos en cada
  hilo, los colores se mezclan de forma cambiante: es la lámpara de ambiente.
- «Todos los colores» (los `repetir` anidados) sale de las mejoras; puede pasar al Crea.

Consecuencias:

- **Guía:** en las diapositivas del 2.11, quitar «Es el primer proyecto con dos hilos de
  ejecución». El paralelismo llega en el ejemplo del 2.8b y vuelve en el vúmetro y en Movemos
  el echidna.
- **Libro (5.2):** el párrafo del paralelismo («llega al final y también en las mejoras») y la
  tabla de los proyectos.

## Prompt para aplicar la decisión al 2.8b (14/12/2026)

```text
Vamos a rehacer el borrador del 2.8b Lámpara de ambiente según la decisión anotada en
notas/colores.md, sección «Decisión del autor: se mantienen los dos hilos». Toca solo
docs/02-echidnablocks/08b-lampara-de-ambiente.md. No toques el 08 actual, las diapositivas ni
otros proyectos. En el 08b hay un cambio mío sin commit (la idea «Panel de control» del Crea):
mantenlo. En notas/ hay archivos míos sin seguimiento (crea.md y 08-RGB_rojo-solo.svg): no los
toques.

QUÉ CAMBIA
1. «1.1 Qué vamos a aprender»: la línea de los dos hilos pasa a decir que el programa se
   organiza en dos hilos: uno calcula (cambia la variable) y otro muestra (la pone en el LED).

2. «2.1 Replica el ejemplo»: dos programas que empiezan con la bandera verde.
   - El que calcula: `R` vale 0 y, dentro de un `repetir 255`, suma 1 a `R`. Sin `por siempre`:
     la lámpara se enciende poco a poco una sola vez.
   - El que muestra: `por siempre`, `LED R G B` con `R` en el rojo y 0 en el verde y el azul.
   - «Ver cómo funciona»: pseudocódigo nuevo y una frase que lo diga así: un programa calcula
     y el otro muestra; las mejoras solo cambian el que calcula.
   - La imagen del programa la rehago yo: deja la referencia a programa-lampara-ambiente.svg.

3. «2.2 Mejóralo», cada mejora añade una sola cosa, con su pista:
   1) **Desvanecimiento:** después de subir, el rojo baja poco a poco hasta apagarse (otro
      `repetir 255` que suma -1 a `R`).
   2) **La luz respira:** que suba y baje sin parar (un `por siempre` alrededor de los dos
      `repetir`).
   3) **Tres colores:** lo mismo con el verde y el azul, un programa para cada color: tres
      programas que calculan a la vez (`R`, `G` y `B`) y el que muestra pone las tres variables
      en el LED. Pista: duplica el programa del rojo y cambia la variable.
   4) **Cambia los tiempos:** más despacio, con un `esperar` dentro del `repetir`; más deprisa,
      sumando más en cada vuelta (por ejemplo, `sumar 5` y `repetir 51`, para llegar a 255).
      Con tiempos distintos en cada color, la mezcla cambia todo el rato: la lámpara de
      ambiente. Explica en la pista por qué para ir más deprisa hay que dar pasos más grandes
      (cada vuelta del bucle tarda lo mismo).

4. «2.3 Crea»: «Todos los colores» sale de las mejoras y pasa a ser una idea del Crea, con la
   imagen programa-rgb-anidado.svg. Serían cinco ideas: dime si quitarías alguna.

5. «3. Reflexionamos»: revisa que las preguntas y respuestas sigan valiendo con el ejemplo
   nuevo. «He conseguido»: una fila para el ejemplo y una para cada Mejóralo (1 a 4), con la
   tabla graduada. «Qué he aprendido»: la fila de los dos programas pasa a ser «A explicar qué
   hace el programa que calcula y qué hace el que muestra».

CUANDO SE APRUEBE EL 2.8b (no ahora)
- En las diapositivas del 2.11 Movemos el echidna, «Es el primer proyecto con dos hilos de
  ejecución» deja de ser cierto: los hilos llegan en el 2.8b.
- Las diapositivas del 2.8b, el índice y el cambio de nombre del archivo.

FORMA DE TRABAJAR
- Antes de cambiar nada, dime cómo quedará cada apartado y espera mi visto bueno.
- Comprueba los Mejóralo en EchidnaML si puedes; si no, dímelo.
- Un commit para el 08b. No subas nada a GitHub hasta que te lo pida.
```

## Dudas abiertas

1. ~~**El título:** ¿«Lámpara de ambiente»?~~ Resuelta: «Lámpara de ambiente».
2. ~~**El color del ejemplo:** ¿verde?~~ Resuelta: rojo.
3. **El `repetir`:** ¿se presenta antes, en el Mejóralo 1 del Semáforo? (Hoy su pista ya
   sugiere un bloque que repite.) Sin decidir.
4. ~~**Un sensor:**~~ Resuelta en el análisis: la etapa está en el «Mezclador de colores» del
   Crea y en el Mejóralo 4 de Movemos el echidna.

Decisión: aplicada (14/12/2026). El 2.8 Lámpara de ambiente sustituye al Termómetro de colores
en la guía y las diapositivas; copia del termómetro en `notas/termometro-colores.md` y
`notas/termometro-colores-diapositivas.md`. Queda fuera de este repositorio: la tarjeta y la
miniatura del 2.8 en `EchidnaEducacion.github.io` y el libro.
