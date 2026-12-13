---
marp: true
theme: echidna
paginate: true
footer: "2.5 El echidna dice la temperatura · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.5 El echidna dice la temperatura

![El echidna dice la temperatura](../assets/images/Temperatura.png)

<div class="descarga"><a href="05-echidna-dice-temperatura.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: la placa y el escenario trabajan juntos. El sensor
mide la temperatura y el personaje de EchidnaML la dice en un bocadillo.
Es el primer proyecto con un sensor analógico: da un número, no
verdadero o falso, y aquí solo se muestra; compararlo con un umbral
llega en 2.6 Interruptor crepuscular. También es el primer proyecto que
empieza con una tecla del ordenador y no con la bandera verde, y el
primero que construye frases con `unir`.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

<div class="dos-columnas">
<div>

Vamos a convertir a nuestro echidna en un **hombre del tiempo**.

Cada vez que pulses la tecla **t** del ordenador, el echidna dirá en un bocadillo qué **temperatura** hace, medida con el sensor de la placa.

</div>
<div class="centro">

![El echidna dice la temperatura](../assets/images/Echidna_dice-temperatura.png)

</div>
</div>

<!--
Pregunta antes de programar: ¿qué temperatura creéis que hace en el
aula? Apuntad las estimaciones y comparadlas con lo que diga el echidna.
-->

---

## Qué vamos a aprender

- A utilizar el **sensor de temperatura** para medir la temperatura ambiente en **grados Celsius** (°C).
- A iniciar un programa al **pulsar una tecla** del ordenador.
- A **unir textos** y valores de un sensor para construir una frase.
- A hacer que un personaje **diga** mensajes en un bocadillo.

---

## Componentes

<div class="dos-columnas">
<div>

- **Sensor de temperatura:** mide la temperatura del ambiente. Entrega un voltaje que depende de la temperatura.

</div>
<div>

![Sensor de temperatura en EchidnaBlack2](../assets/images/Lupa_Temperatura.png)

</div>
</div>

---

## Programación

Para leer la temperatura usamos el bloque `leer temperatura`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-temperatura.svg" alt="Bloque leer temperatura">
</div>

- Convierte el voltaje del sensor directamente a **grados Celsius** (°C).
- Si marcas la **casilla** junto al bloque, verás la temperatura en el escenario.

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

Usa el personaje **Echidna** del escenario y construye este programa:

<div class="centro">

![w:1100 Bloques programación El echidna dice la temperatura](../assets/images/programa-dice-temperatura.svg)

</div>

Pulsa la tecla **t** para ejecutarlo.

<!--
El texto «Hola, hace una temperatura de » lleva un espacio al
final; sin él, el número sale pegado a «de».
-->

---

## Cómo funciona

```
CUANDO se pulsa la tecla t:
    --> Se lee la temperatura del sensor.
    --> El echidna dice la frase durante 2 segundos.
```

`unir` junta el texto, el valor del sensor y «ºC». Como en un `unir` solo caben **dos partes**, usamos un `unir` dentro de otro para juntar las tres.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

Errores típicos:
- El programa está en otro objeto o en el escenario: no habla nadie o
  no habla el echidna.
- Pulsan la tecla t con el foco fuera del escenario (por ejemplo, en
  otra ventana): no ocurre nada.
- El orden de las partes en los `unir` está cambiado y la frase sale
  desordenada.
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Tres retos, de menos a más difícil

---

## Mejóralo 1: Sin tantos decimales

El sensor da la temperatura con decimales (por ejemplo, **16.61**).

Usa el bloque `redondear` para que el echidna diga solo un **número entero**.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** `redondear` está en **Operadores**. Mete `leer temperatura` dentro de `redondear` y pon ese bloque en el `unir`, donde estaba `leer temperatura`.

</div>

---

## Mejóralo 2: Grados Fahrenheit

Haz que el echidna diga también la temperatura en **grados Fahrenheit** (°F).

Para calcularla, **multiplica** los grados Celsius por **1.8** y **súmale 32**.

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** añade un segundo `decir` con otro `unir`. Para el cálculo usa los operadores `*` y `+`: mete `leer temperatura * 1.8` dentro de `+ 32`.

</div>

<!--
Ejemplo: 20 °C son 20 · 1.8 + 32 = 68 °F. El orden importa: primero se
multiplica y después se suma.
-->

---

## Mejóralo 3: Fondo de frío y calor

Añade **dos fondos** al escenario: uno de **frío** (un paisaje nevado) y otro de **calor** (una playa).

Haz que se muestre uno u otro según si la temperatura está **por debajo o por encima** de un valor.

Para probarlo, calienta el sensor tocándolo suavemente con el dedo.

<!--
Reto avanzado: usa un `si` con un operador de comparación (`<` o `>`),
que se presenta en 2.6 Interruptor crepuscular.
-->

---

## Mejóralo 3: Ayuda

<div class="pista">

**Ayuda:** dentro de un `por siempre`, usa un `si ... si no` con `leer temperatura > 25`: en una parte `cambiar fondo a` la playa y en la otra, el paisaje nevado.

</div>

<!--
El valor 25 es orientativo: conviene elegir uno un par de grados por
encima de la temperatura del aula, para que al calentar el sensor con el
dedo cambie el fondo. El sensor tarda unos segundos en calentarse y en
volver a enfriarse.
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio en el que un personaje **informe** con frases construidas con `unir` a partir de los sensores de la placa (temperatura y luz).

Algunas ideas, por si te sirven:

- **Reportero del aula:** el echidna dice en una frase la temperatura y la luz.
- **Entrevista:** otro personaje pregunta qué tiempo hace y el echidna contesta.
- **Récord del día:** el echidna recuerda la temperatura más alta y la dice con la tecla r.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación; vale cualquier proyecto en el que un
personaje informe con frases hechas con `unir` y los sensores.

«Reportero del aula» obliga a anidar más `unir`: «Hace 21 °C y la luz
es 640» tiene cuatro partes (texto, temperatura, texto y luz), así que
hacen falta tres `unir`. En «Entrevista», los personajes se
turnan con mensajes, como en el Mejóralo 3 de Hola Mundo. «Récord del
día» guarda en una variable la temperatura más alta: si la lectura es
mayor que la variable, la variable toma ese valor. Para probarlo,
calentar el sensor con el dedo.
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

1. ¿En qué unidad da la temperatura el bloque `leer temperatura`?
2. ¿Por qué usamos un `unir` dentro de otro?
3. ¿Qué pasa si quitamos el espacio del final de «…temperatura de »?
4. ¿Qué cambiarías para que el programa empiece con la **bandera verde**?

<!--
Respuestas:
1. En grados Celsius (°C).
2. Porque en un `unir` solo caben dos partes y la frase tiene tres.
3. El número sale pegado a la palabra «de».
4. Cambiar `al presionar tecla t` por `al hacer clic en` la bandera
   verde.
-->

---

## He conseguido…

<div class="logros">

- Que el echidna diga la temperatura al pulsar la tecla t.
- Que diga la temperatura sin decimales (Mejóralo 1).
- Que diga también la temperatura en grados Fahrenheit (Mejóralo 2).
- Cambiar el fondo según haga frío o calor (Mejóralo 3).
- Crear un proyecto propio en el que un personaje informa con los sensores (Crea).

</div>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir la frase con `unir`.
- Conseguido: el programa funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve el reto 3 con los fondos y crea un
  proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

- Sé leer la temperatura con el sensor y decir en qué unidad la da.
- Sé cambiar la tecla o el evento que pone en marcha el programa.
- Sé explicar por qué hace falta un `unir` dentro de otro para construir la frase.
- Sé hacer que el echidna diga una frase con el valor de un sensor.

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado marca los que cree haber conseguido.
-->

---

## Comprueba lo que sabes: respuestas

1. En grados Celsius (°C).
2. Porque en un `unir` solo caben dos partes y la frase tiene tres.
3. El número sale pegado a la palabra «de».
4. Cambiar `al presionar tecla t` por `al hacer clic en` la bandera verde.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes hacer que un personaje diga lo que mide la placa.

Siguiente proyecto: **2.6 Interruptor crepuscular**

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
