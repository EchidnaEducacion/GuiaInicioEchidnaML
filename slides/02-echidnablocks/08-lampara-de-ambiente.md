---
marp: true
theme: echidna
paginate: true
footer: "2.8 Lámpara de ambiente · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.8 Lámpara de ambiente

![Lámpara de ambiente](../assets/images/Mezclamos_colores.png)

<div class="descarga"><a href="08-lampara-de-ambiente.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: se presenta el LED RGB y la mezcla de colores con
valores de 0 a 255. Es el primer ejemplo con el bloque `repetir`, con
una variable y con dos hilos: un programa calcula (cambia la variable)
y otro muestra (la pone en el LED RGB).
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a construir una **lámpara de ambiente**: el **LED RGB** de la placa cambiará de color **poco a poco**, como las tiras LED de las habitaciones.

Y vamos a entender cómo se forman los colores en una **pantalla**: cada **píxel** mezcla luz **roja**, **verde** y **azul**, como el LED RGB.

<!--
Pregunta antes de programar: ¿dónde habéis visto luces que cambian de
color poco a poco? ¿Y de qué está hecha la pantalla del móvil?
-->

---

## Qué vamos a aprender

- A utilizar el **LED RGB** y a **mezclar** sus tres colores (rojo, verde y azul).
- A controlar la **intensidad** de un LED mediante un valor entre **0** y **255**.
- A usar el bloque **`repetir`** para hacer algo un número de veces.
- A usar una **variable** que cambia en cada vuelta.
- A organizar el programa en **dos hilos**: uno **calcula** y otro **muestra**.

---

## Componentes

<div class="dos-columnas">
<div>

- **LED RGB:** tiene dentro tres LED, uno **rojo** (R), uno **verde** (G) y uno **azul** (B). Mezclándolos conseguimos más de 16 millones de colores.

</div>
<div>

![LED RGB en EchidnaBlack2](../assets/images/Lupa_LEDRGB.png)

</div>
</div>

<!--
R, G y B vienen del inglés: Red, Green y Blue.
-->

---

## Programación

Para controlar el LED RGB usamos el bloque `LED R G B`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-led-rgb-naranja.svg" alt="Bloque LED R G B con el naranja Echidna">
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

Construye estos **dos programas**. Los dos empiezan con la **bandera verde** y funcionan a la vez.

</div>
<div class="centro">

![Bloques programación Lámpara de ambiente](../assets/images/programa-lampara-ambiente.svg)

</div>
</div>

<!--
La variable `R` se crea en Variables, «Crear una variable». Marcando su
casilla, su valor se ve en el escenario mientras sube.
-->

---

## Cómo funciona

<div class="dos-columnas arriba">
<div>

Un programa **calcula** (cambia `R`):

```
R vale 0.
REPITE 255 veces:
    --> Suma 1 a R.
    --> Espera 0.05 s.
```

</div>
<div>

El otro **muestra** (pone `R` en el LED):

```
REPITE por siempre:
    --> Pon R en el rojo
        del LED RGB.
```

</div>
</div>

El rojo sube poco a poco hasta 255 y se queda encendido. En las mejoras solo cambia el programa que **calcula**.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

El recorrido tarda unos 13 segundos (255 × 0,05 = 12,75), medido en la
placa.

Errores típicos:
- Poner `R` en el verde o el azul del bloque `LED R G B` en lugar de en
  el rojo.
- Quitar `dar a R el valor 0`: al volver a pulsar la bandera, `R` no
  empieza en 0, sino donde se quedó.
- Poner `sumar a R 1` fuera del `repetir`: solo suma una vez.
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Cuatro retos, de menos a más difícil

---

## Mejóralo 1: Desvanecimiento

Haz que el rojo, después de subir, **baje** poco a poco hasta apagarse.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** debajo del `repetir` que sube el rojo, añade otro `repetir 255` con `sumar a R -1`: así resta 1 en cada vuelta.

</div>

<!--
El programa que muestra no cambia: sigue poniendo `R` en el LED.
-->

---

## Mejóralo 2: La luz respira

Haz que el rojo suba y baje **sin parar**.

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** pon un `por siempre` alrededor de los dos `repetir`.

</div>

<!--
En la guía este reto no lleva pista: está solo en las diapositivas.
-->

---

## Mejóralo 3: Tres colores

Haz lo mismo con el **verde** y el **azul**, con un programa para cada color: tres programas que calculan a la vez (`R`, `G` y `B`).

---

## Mejóralo 3: Pista

<div class="pista">

**Pista:** duplica el programa del rojo y cambia la variable a `G` o `B`. En el programa que muestra, pon las tres variables en el bloque `LED R G B`.

</div>

<!--
Cada color tiene su programa que calcula y hay un solo programa que
muestra, con las tres variables: si hubiera varios programas que
muestran, se pelearían por el LED RGB.
-->

---

## Mejóralo 4: Cambia los tiempos

Haz que cada color cambie **a su ritmo**.

Con tiempos distintos en cada color, la mezcla cambia todo el rato: es la **lámpara de ambiente**.

---

## Mejóralo 4: Pista

<div class="pista">

**Pista:** para que un color vaya más despacio, aumenta su `esperar`. Para que vaya más deprisa, acórtalo o da pasos más grandes: por ejemplo, `sumar a R 5` y `repetir 51`, para llegar igual a 255.

</div>

<!--
Con `sumar 5`, el número de vueltas tiene que ser 51 para llegar a 255
(51 × 5 = 255).
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio con el **LED RGB**. Algunas ideas, por si te sirven:

- **Panel de control:** botones en la pantalla que encienden el LED.
- **Lámpara de noche:** de noche, un color suave; SR y SL lo cambian.
- **Termómetro de colores:** azul, verde o rojo según la temperatura.
- **Mezclador de colores:** un sensor para cada color.
- **Todos los colores:** el LED recorre sus 16 millones de colores.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía solo
aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda, salvo las pistas
breves del Panel de control y del Mezclador y la imagen de Todos los
colores (siguiente diapositiva). Las ideas son un punto de partida, no
una obligación; vale cualquier proyecto con el LED RGB.

«Panel de control» es una excepción: usa el bloque `al hacer clic en
este objeto`, que aún no ha salido en ningún proyecto. Un objeto para
cada botón; en cada uno, `al hacer clic en este objeto` y `LED R G B`
con su color.

«Lámpara de noche» junta el umbral de luz de 2.6 con los pulsadores de
2.3.

«Termómetro de colores» usa la temperatura de 2.5 y un `si ... si no`
dentro de otro para tres zonas, como en el Mejóralo 3 de 2.3. Con el
dedo el sensor sube unos pocos grados: puede hacer falta ajustar los
umbrales a la temperatura del aula.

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

![Bloques programación recorrer todos los colores](../assets/images/programa-rgb-anidado.svg)

</div>
</div>

<!--
Es el ejemplo «Recorremos los 16.7 millones de colores» del manual
(4.1.8 LED RGB). Es la primera vez que se usa un `repetir` dentro de
otro. Sigue la misma idea del proyecto: un programa calcula y otro
muestra.

256 × 256 × 256 = 16.777.216 colores: no da tiempo a verlos todos.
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

1. ¿Cuántas vueltas da el `repetir`? ¿Qué valor tiene la variable `R` al terminar?
2. ¿Cuánto tiempo tarda en ejecutarse el programa que calcula?
3. ¿Qué pasaría si quitamos el segundo programa?
4. ¿Cómo se forma el **amarillo** en un píxel de la pantalla?

<!--
Respuestas:
1. 255 vueltas. `R` vale 255: empieza en 0 y suma 1 en cada vuelta.
2. Unos 13 segundos: 255 vueltas × 0,05 segundos = 12,75 segundos.
3. `R` sigue cambiando, pero el LED no se enciende: ningún programa pone
   `R` en el LED RGB.
4. Mezclando luz roja y verde, sin azul: R = 255, G = 255, B = 0.
-->

---

## He conseguido…

<div class="logros">

| He conseguido | Hecha | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| Encender el LED RGB en rojo poco a poco. | | | |
| Apagarlo poco a poco (Mejóralo&nbsp;1). | | | |
| Hacer que la luz respire sin parar (Mejóralo&nbsp;2). | | | |
| Mezclar los tres colores con un programa para cada uno (Mejóralo&nbsp;3). | | | |
| Cambiar el ritmo de cada color (Mejóralo&nbsp;4). | | | |
| Crear un proyecto propio con el LED RGB (Crea). | | | |

</div>

<p class="nota-logros"><em>Con ayuda: has abierto la pista de la guía o te ha ayudado el docente.</em></p>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir los dos programas o para
  usar la variable.
- Conseguido: el programa funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve los retos 3 y 4 con un programa para cada
  color y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

| Qué he aprendido | Sé explicarlo / hacerlo | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| A poner los valores de `LED R G B` para conseguir un color y explicar cómo se forma en un píxel. | | | |
| A decir qué valor hay que dar a un color para apagarlo o para encenderlo con su máxima intensidad. | | | |
| A decir cuántas vueltas da un `repetir`. | | | |
| A decir qué valor tiene una variable que cambia en cada vuelta. | | | |
| A explicar qué hace el programa que calcula y qué hace el que muestra. | | | |

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado gradúa cada uno: lo sabe explicar o hacer, con ayuda o todavía no.
-->

---

## Comprueba lo que sabes: respuestas

1. 255 vueltas. `R` vale 255: empieza en 0 y suma 1 en cada vuelta.
2. Unos 13 segundos: 255 vueltas × 0,05 segundos = 12,75 segundos.
3. `R` sigue cambiando, pero el LED no se enciende: ningún programa pone `R` en el LED RGB.
4. Mezclando luz roja y verde, sin azul: R = 255, G = 255, B = 0.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes mezclar colores con el LED RGB y usar `repetir` y variables.

Siguiente proyecto: **2.9 Vúmetro**

---

## Licencia

<div class="licencia">

![Licencia Creative Commons BY-SA 4.0](../assets/images/Licencia_CC_BY-SA.svg)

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
