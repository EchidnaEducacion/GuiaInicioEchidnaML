---
marp: true
theme: echidna
paginate: true
footer: "2.8 Termómetro de colores · Proyectos de inicio con EchidnaML"
---

<!--
Copia de las diapositivas del 2.8 Termómetro de colores tal como estaban el 14/12/2026
(commit ebc764a), por si se sustituye por el 2.8b Lámpara de ambiente. No se publica.
La guía está en notas/termometro-colores.md.
-->

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.8 Termómetro de colores

![Termómetro de colores](images/Mezclamos_colores.png)

<div class="descarga"><a href="08-termometro-de-colores.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: se presenta el LED RGB y la mezcla de colores con
valores de 0 a 255. También es el primer proyecto con un condicional
dentro de otro, para distinguir tres casos en lugar de dos.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a construir un **termómetro de colores**: el **LED RGB** de la placa cambiará de color según la temperatura.

- **Azul** si hace frío.
- **Verde** si la temperatura es agradable.
- **Rojo** si hace calor.

<!--
Pregunta antes de programar: ¿dónde habéis visto colores que indican
frío o calor? (grifos, mapas del tiempo, termostatos…).
-->

---

## Qué vamos a aprender

- A utilizar el **LED RGB** y a **mezclar** sus tres colores (rojo, verde y azul) para conseguir otros.
- A ajustar la **intensidad** de cada color con valores de 0 a 255.
- A usar el **sensor de temperatura** como entrada para controlar un actuador.
- A usar un condicional `si ... si no` **dentro de otro** para distinguir tres zonas de temperatura.

---

## Componentes

<div class="dos-columnas">
<div>

- **LED RGB:** tiene dentro tres LED, uno **rojo** (R), uno **verde** (G) y uno **azul** (B). Mezclándolos conseguimos más de 16 millones de colores.
- **Sensor de temperatura:** mide la temperatura en grados Celsius (°C).

</div>
<div>

![LED RGB en EchidnaBlack2](images/Lupa_LEDRGB.png)

</div>
</div>

<!--
R, G y B vienen del inglés: Red, Green y Blue.
-->

---

## Programación

Para controlar el LED RGB usamos el bloque `LED R G B`:

<div class="centro">
<img class="img-bloque" src="images/bloque-led-rgb-naranja.svg" alt="Bloque LED R G B con el naranja Echidna">
</div>

- Cada color va de **0** (apagado) a **255** (máxima intensidad).
- El **naranja Echidna**: mucho rojo (254), algo de verde (109) y casi nada de azul (4).

---

<!-- _class: seccion -->

## **2** Programamos

Replica, mejora y crea

---

<!-- _class: subseccion -->

## **2.1** Replica el ejemplo

Construimos el programa y vemos cómo funciona

---

## El programa

<div class="dos-columnas">
<div>

Construye este programa arrastrando los bloques al área de trabajo.

Pulsa la **bandera verde** y calienta el sensor con el dedo.

</div>
<div class="centro">

![Bloques programación Termómetro de colores](images/programa-termometro-rgb.svg)

</div>
</div>

<!--
Para el azul solo damos valor al canal B, para el verde solo al G y
para el rojo solo al R.

Con el dedo el sensor sube unos pocos grados y tarda en enfriarse: para
ver el cambio de color en el aula puede hacer falta ajustar los valores
20 y 30 a la temperatura real.
-->

---

## Cómo funciona

```
SI la temperatura es menor de 20 °C (frío):
    --> El LED RGB se ilumina en azul.
SI NO:
    SI la temperatura es menor de 30 °C (agradable):
        --> El LED RGB se ilumina en verde.
    SI NO (30 °C o más, calor):
        --> El LED RGB se ilumina en rojo.
```

El segundo `si ... si no` solo se comprueba cuando la temperatura **no** es menor de 20 °C: con dos condicionales distinguimos **tres zonas**.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

Errores típicos:
- Poner los dos `si` uno detrás de otro en lugar de uno dentro del otro:
  con menos de 20 °C se cumplen los dos y el LED parpadea entre azul y
  verde.
- Confundir el orden de R, G y B en el bloque.
- Usar `>` en lugar de `<` en alguna de las condiciones.
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Tres retos, de menos a más difícil

---

## Mejóralo 1: El echidna avisa

Haz que el echidna del escenario diga **«¡Qué frío!»**, **«¡Qué bien se está!»** o **«¡Qué calor!»** según el color que se encienda.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** añade un bloque `decir` en cada parte del condicional, junto a su bloque `LED R G B`.

</div>

<!--
El programa tiene que estar en el objeto Echidna para que sea él quien
hable.
-->

---

## Mejóralo 2: Tu paleta de colores

Mezcla colores en el bloque `LED R G B` y descubre qué valores necesitas para conseguir **amarillo**, **morado**, **blanco** o tu color favorito.

Después, úsalos para añadir una zona **muy fría** (menos de 10 °C) y otra **muy caliente** (más de 35 °C).

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** el amarillo sale de mezclar rojo y verde; el morado, de rojo y azul; y el blanco, de los tres a `255`. Para cada zona nueva, añade otro `si ... si no` dentro.

</div>

<!--
Valores orientativos: amarillo 255, 255, 0; morado 128, 0, 128;
blanco 255, 255, 255.

Las zonas se comprueban de la más fría a la más caliente: < 10, < 20,
< 30 y < 35 (o > 35 al final).
-->

---

## Mejóralo 2: Ayuda

<div class="dos-columnas">
<div class="pista">

**Ayuda:** en la web podemos usar un selector de colores y copiar su código RGB. En la imagen hemos elegido el naranja Echidna, que tiene los valores R = `254`, G = `109` y B = `4`.

</div>
<div class="centro">

![Selector de colores con el naranja Echidna](images/Selector_colores_RGB.png)

</div>
</div>

---

## Mejóralo 3: Color gradual

En lugar de tres zonas, haz que el LED RGB pase **poco a poco** del azul (frío) al rojo (calor).

Cada grado tendrá un color distinto.

---

## Mejóralo 3: Pista

<div class="pista">

**Pista:** el rojo sube con la temperatura y el azul baja. Guarda en una variable `rojo` el valor `(temperatura − 10) × 10` y pon en el LED RGB `rojo`, `0` y `255 − rojo`: a 10 °C se ve azul, a 22 °C morado y a 35 °C rojo.

</div>

<!--
Es la primera vez que se escala un valor al rango 0–255 del LED; se
reutiliza en el Crea («Mezclador de colores»).

Por debajo de 10 °C o por encima de 35,5 °C los valores salen de 0–255:
comprobar qué hace `LED R G B` con ellos (o limitar el rango con un
`si`). En el aula la temperatura cambia poco: para verlo, calentar el
sensor con los dedos.
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio con el **LED RGB**.

Algunas ideas, por si te sirven:

- **Lámpara de noche:** de noche se enciende en un color suave; SR y SL lo cambian.
- **¿Sube o baja?:** rojo si la temperatura sube, azul si baja y verde si se mantiene.
- **Mezclador de colores:** cada color del LED lo controla un sensor (escala su valor a 0–255).
- **Todos los colores:** el LED recorre sus más de 16 millones de colores.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda, salvo la del
Mezclador y la de Todos los colores (siguiente diapositiva). Las ideas
son un punto de partida, no una obligación; vale cualquier proyecto con
el LED RGB.

«Lámpara de noche» junta el umbral de luz de 2.6 con los pulsadores de
2.3. En «¿Sube o baja?», una variable guarda la lectura anterior y se
compara con la nueva cada pocos segundos; para probarlo, calentar el
sensor con el dedo. El sensor da decimales y oscila un poco: conviene
redondear o dejar un margen para que no cambie de color sin parar.

«Mezclador de colores» es libre: vale cualquier sensor, también los que
vendrán (micrófono, joystick, acelerómetro). Para escalar: luz,
micrófono y joystick (0 a 1023), entre 4; la temperatura casi no cambia
en el aula y hay que estirarla, por ejemplo (temperatura − 15) × 20; el
acelerómetro (más o menos de −1 a 1), (valor + 1) × 127.
-->

---

## Crea: Todos los colores

<div class="dos-columnas">
<div>

<div class="pista">

**Pista:** tres `repetir` anidados van cambiando las variables `R`, `G` y `B`, y un segundo programa las pone en el LED RGB.

</div>

</div>
<div class="centro">

![Bloques programación recorrer todos los colores](images/programa-rgb-anidado.svg)

</div>
</div>

<!--
Es el ejemplo «Recorremos los 16.7 millones de colores» del manual
(4.1.8 LED RGB). Es la primera vez que se usa un `repetir` dentro de
otro. Si cuesta, que empiecen con un solo color: una variable `R` que
va de 0 a 255 con `repetir 255` y `sumar a R 1`.

256 × 256 × 256 = 16.777.216 colores: no da tiempo a verlos todos.

Conviene hacerlo en un programa aparte (o quitar el del termómetro):
si los dos funcionan a la vez, se pelean por el LED RGB.
-->

---

## Crea: tu plan

Antes de programar, escribe en una frase qué hará tu proyecto y qué componentes usará:

<div class="pista">

**Mi proyecto** hará … y usará …

</div>

<!--
Revisa el plan antes de que empiecen a programar: que sea concreto y que
se pueda hacer con lo aprendido.
-->

---

## Crea: muéstralo

Cuando funcione, enséñaselo a un compañero o a la clase y explica:

- **cómo funciona** tu programa,
- **qué decisiones** has tomado y por qué.

---

<!-- _class: seccion -->

## **3** Reflexionamos

Comprueba lo que has conseguido

---

## Comprueba lo que sabes

1. ¿Qué valores pondrías en `LED R G B` para encender el LED en **rojo**?
2. ¿De qué color se enciende con **22 °C**? ¿Y con **30 °C**?
3. ¿Por qué hay un `si ... si no` dentro de otro?
4. ¿Qué pasa si pones los tres colores a `255`? ¿Y a `0`?

<!--
Respuestas:
1. R = 255, G = 0, B = 0.
2. Con 22 °C, verde. Con 30 °C, rojo: 30 no es menor de 30.
3. Porque hay tres zonas y un `si ... si no` solo distingue dos.
4. Con los tres a 255, blanco; con los tres a 0, apagado.
-->

---

## He conseguido…

<div class="logros">

- Encender el LED RGB de un color según la temperatura.
- Que el echidna diga si hace frío o calor (Mejóralo 1).
- Crear colores nuevos y añadir más zonas (Mejóralo 2).
- Hacer que el color cambie poco a poco con la temperatura (Mejóralo 3).
- Crear un proyecto propio con el LED RGB (Crea).

</div>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir el condicional dentro de
  otro.
- Conseguido: el programa funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve el reto 3 (el color cambia poco a poco con
  la temperatura) y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

- Sé poner los valores de `LED R G B` para conseguir rojo, blanco o apagado.
- Sé ajustar la intensidad de un color con valores entre 0 y 255.
- Sé decir de qué color se enciende el LED con una temperatura dada.
- Sé explicar por qué hace falta un `si ... si no` dentro de otro para tres zonas.

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado marca los que cree haber conseguido.
-->

---

## Comprueba lo que sabes: respuestas

1. R = 255, G = 0, B = 0.
2. Con 22 °C, verde. Con 30 °C, rojo: 30 no es menor de 30.
3. Porque hay tres zonas y un `si ... si no` solo distingue dos.
4. Con los tres a 255, blanco; con los tres a 0, apagado.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes mezclar colores con el LED RGB.

Siguiente proyecto: **2.9 Vúmetro**

---

## Licencia

<div class="licencia">

![Licencia Creative Commons BY-SA 4.0](images/Licencia_CC_BY-SA.svg)

**Proyectos de inicio con EchidnaML**

**Autor:** José Pujol · **Edita:** Echidna Educación

A partir del manual de Echidna, elaborado por el equipo de Echidna.

Licencia <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.es" target="_blank" rel="noopener">Creative Commons Reconocimiento-CompartirIgual 4.0 (CC BY-SA 4.0)</a>

</div>

<div class="dos-columnas arriba">
<div>

Puedes:

- **Compartir:** copiar y redistribuir el material.
- **Adaptar:** remezclar, transformar y crear a partir de él, incluso con fines comerciales.

</div>
<div>

Siempre que:

- **Reconocimiento:** cites la autoría, enlaces la licencia e indiques si has hecho cambios.
- **Compartir igual:** difundas tu obra con la misma licencia.

</div>
</div>
