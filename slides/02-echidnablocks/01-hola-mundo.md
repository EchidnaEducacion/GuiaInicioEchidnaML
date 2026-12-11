---
marp: true
theme: echidna
paginate: true
footer: "2.1 Hola Mundo · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.1 Hola Mundo

![Hola Mundo](../assets/images/Hola_Mundo.png)

<div class="descarga"><a href="01-hola-mundo.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: primer proyecto. Antes de empezar, comprueba que la
placa EchidnaBlack2 está conectada y que EchidnaML la detecta (ver la
presentación de EchidnaBlocks en la guía).
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

<div class="dos-columnas">
<div>

Vamos a hacer que el **LED rojo** de la placa se **encienda y se apague** sin parar.

Es el «Hola Mundo» de la electrónica: el primer programa que se hace con una placa nueva.

</div>
<div>

![LED rojo parpadeando en EchidnaBlack2](../assets/images/Hola_Mundo_funcionamiento.gif)

</div>
</div>

<!--
Muestra el resultado antes de programar: así el alumnado sabe a dónde
tiene que llegar.
-->

---

## Qué vamos a aprender

- A crear nuestro **primer programa** en EchidnaML.
- A usar un **bucle infinito** para hacer una **programación cíclica**: tareas que se repiten para siempre.
- A controlar el estado de un componente de la placa: encendido o apagado.

---

## Componentes

<div class="dos-columnas">
<div>

- **LED rojo:** se enciende y se apaga para crear el parpadeo.

La placa tiene tres LED: verde, naranja y rojo.

</div>
<div>

![LED en EchidnaBlack2](../assets/images/Lupa_Ledes.png)

</div>
</div>

---

## Programación

Para encender y apagar los LED usamos el bloque `encender LED`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-led.svg" alt="Bloque encender LED">
</div>

En el bloque elegimos:

- si queremos **encender** o **apagar** el LED,
- **qué LED**: verde, naranja o rojo.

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

Pulsa la **bandera verde** para ejecutarlo.

</div>
<div class="centro">

![Bloques programación Hola Mundo](../assets/images/programa-hola-mundo.svg)

</div>
</div>

<!--
En la web de la guía hay un GIF con el paso a paso para construirlo.
-->

---

## Cómo funciona

`al hacer clic en` (bandera verde): lo que va debajo se ejecuta al pulsar la bandera.

`por siempre` repite estos pasos, de arriba a abajo, sin parar:

1. `encender LED rojo`: enciende el LED.
2. `esperar 1 segundos`: lo mantiene encendido un segundo.
3. `apagar LED rojo`: apaga el LED.
4. `esperar 1 segundos`: lo mantiene apagado un segundo y vuelve al paso 1.

<!--
Errores típicos:
- Falta el segundo `esperar`: el LED se apaga y se vuelve a encender al
  instante, así que parece que está siempre encendido.
- Falta el `por siempre`: el LED parpadea una sola vez.
- El LED elegido en el bloque no es el rojo.
- La placa no está conectada o EchidnaML no la detecta.
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Tres retos, de menos a más difícil

---

## Mejóralo 1: Ritmo rápido

Cambia el tiempo de espera a `0.2` segundos.

- ¿Qué le ocurre al parpadeo?
- ¿Qué ocurre si sigues bajando el tiempo de espera?

<!--
Con tiempos muy pequeños el ojo deja de ver el parpadeo y parece que el
LED está siempre encendido (persistencia de la visión).
-->

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** cambia el valor de los dos bloques `esperar`.

</div>

---

## Mejóralo 2: Sombra de señal

Haz que el LED esté **encendido mucho tiempo** (`2` segundos) y **apagado muy poco** (`0.1` segundos).

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** cada bloque `esperar` controla una parte del ciclo: el primero, el tiempo encendido; el segundo, el tiempo apagado.

</div>

---

## Mejóralo 3: LED virtual en pantalla

Crea un **objeto** en EchidnaML que cambie de **disfraz** para simular en la pantalla el mismo parpadeo que ocurre en la placa.

---

## Mejóralo 3: Ayuda

<div class="pista">

**Ayuda:** para sincronizar el objeto LED, lo podemos hacer mediante **mensajes**.

</div>

<div class="centro">

![width:1136px Bloques para sincronizar el LED virtual con mensajes](../assets/images/AyudaHolaMundo.png)

</div>

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio en el que el LED se encienda y se apague siguiendo **un ritmo que tú decidas**, con `encender LED`, `esperar` y `por siempre`.

Algunas ideas, por si te sirven:

- **Latido:** dos destellos rápidos seguidos y una pausa.
- **SOS:** tres destellos cortos, tres largos y tres cortos, en Morse.
- **Tu nombre en Morse:** el LED escribe tu nombre con destellos cortos y largos.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación; vale cualquier proyecto que use el
LED con los bloques de este proyecto.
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

1. ¿Qué ocurre si quitamos el bloque `por siempre`?
2. ¿Y si quitamos el último bloque `esperar`?
3. ¿Qué cambiarías para que parpadee el LED **verde**?
4. ¿Qué es una **programación cíclica**?

<!--
Respuestas:
1. El LED se enciende y se apaga una sola vez.
2. El LED se apaga y se vuelve a encender al instante: parece que está
   siempre encendido.
3. Elegir «verde» en los dos bloques `encender LED` / `apagar LED`.
4. Un programa con tareas que se repiten para siempre, dentro de un bucle
   infinito como `por siempre`.
-->

---

## He conseguido…

<div class="logros">

| He conseguido | Hecha | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| Hacer parpadear el LED rojo. | | | |
| Cambiar la velocidad del parpadeo (Mejóralo&nbsp;1). | | | |
| Cambiar el tiempo encendido y apagado por separado (Mejóralo&nbsp;2). | | | |
| Simular el LED en la pantalla con mensajes (Mejóralo&nbsp;3). | | | |
| Crear un proyecto propio con un LED que parpadea a su ritmo (Crea). | | | |

</div>

<p class="nota-logros"><em>Con ayuda: has abierto la pista de la guía o te ha ayudado el docente.</em></p>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir el programa o no consigue que
  el LED parpadee.
- Conseguido: el programa funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve el reto 3 sincronizando el objeto con
  mensajes y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

| Qué he aprendido | Sé explicarlo / hacerlo | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| A crear un programa en EchidnaML y ejecutarlo con la bandera verde. | | | |
| A explicar qué es una **programación cíclica** y para qué sirve el bloque `por siempre`. | | | |
| A cambiar el programa para que parpadee otro LED o cambie el ritmo. | | | |

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado gradúa cada uno: lo sabe explicar o hacer, con ayuda o todavía no.
-->

---

## Comprueba lo que sabes: respuestas

1. El LED se enciende y se apaga una sola vez.
2. El LED se apaga y se vuelve a encender al instante: parece que está siempre encendido.
3. Elegir «verde» en los dos bloques `encender LED` / `apagar LED`.
4. Un programa con tareas que se repiten para siempre, dentro de un bucle infinito como `por siempre`.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado compruebe las tres primeras en EchidnaML
haciendo el cambio y mirando el LED.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya has hecho tu primer programa con EchidnaML.

Siguiente proyecto: **2.2 Semáforo**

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
