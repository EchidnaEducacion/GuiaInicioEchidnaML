---
marp: true
theme: echidna
paginate: true
footer: "2.3 Interruptor de luz · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.3 Interruptor de luz

![Interruptor de luz](../assets/images/Pulsadores.png)

<div class="descarga"><a href="03-interruptor-de-luz.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: primer proyecto con entradas. Hasta ahora el programa
solo daba órdenes (encender y apagar LED); ahora también lee lo que hace
el usuario con los pulsadores y decide qué hacer con condicionales.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a programar un **interruptor de luz** con los dos pulsadores de la placa:

- Al pulsar el **pulsador derecho (SR)**, el **LED rojo** se enciende.
- Al pulsar el **pulsador izquierdo (SL)**, el **LED rojo** se apaga.

<!--
Pregunta antes de programar: ¿qué interruptores de este tipo conocen?
(timbres, ascensores, luces de la escalera…). ¿Qué pasa con la luz cuando
soltamos el botón?
-->

---

## Qué vamos a aprender

- A leer **entradas digitales**: saber si un botón está pulsado o no.
- A diferenciar una **entrada** (SR y SL: detectan la orden) de una **salida** (LED rojo: produce la respuesta).
- A tomar decisiones con el bloque condicional **`si`**: si se cumple la condición, se ejecuta lo que hay dentro.
- A controlar un actuador (el LED) con eventos físicos (pulsaciones).

---

## Componentes

<div class="dos-columnas">
<div>

- **Pulsador SR** (derecho): enciende el LED.
- **Pulsador SL** (izquierdo): apaga el LED.
- **LED rojo:** cambia de estado según el botón pulsado.

</div>
<div>

![Pulsadores en EchidnaBlack2](../assets/images/Lupa_Pulsadores.png)

</div>
</div>

---

## Programación

Para leer el estado de los pulsadores usamos el bloque `¿botón SL pulsado?`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-pulsador.svg" alt="Bloque ¿botón pulsado?">
</div>

En el bloque elegimos el pulsador **SL** o **SR**. Devuelve:

- **verdadero** (1) si está pulsado,
- **falso** (0) si no lo está.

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

Antes de probarlo, piensa qué pasará al pulsar SR, al pulsar SL y al pulsar **los dos a la vez**.

Pulsa la **bandera verde** para ejecutarlo y prueba los tres casos.

</div>
<div class="centro">

![Bloques programación pulsadores](../assets/images/programa-encender-apagar-led-si.svg)

</div>
</div>

---

## Cómo funciona

`por siempre` revisa los pulsadores una y otra vez:

```
SI el pulsador derecho (SR) está pulsado:
    --> Enciende el LED rojo.

SI el pulsador izquierdo (SL) está pulsado:
    --> Apaga el LED rojo.
```

Si no pulsamos ninguno, no se cumple ninguna condición: el LED se queda como estaba.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa al pulsar SR, al pulsar SL y al
pulsar los dos a la vez; después, pruébalo y compáralo con la
explicación. Lo normal es que fallen el tercer caso: es el momento de
aprendizaje de la siguiente diapositiva.

Errores típicos:
- SR y SL cambiados en los bloques `¿botón pulsado?`.
- El segundo `si` dentro del primero: SL solo se comprueba con SR
  pulsado, y el LED ya no se apaga con SL.
- Falta el `por siempre`: el programa mira los pulsadores una sola vez,
  al pulsar la bandera, y luego no responde.
-->

---

## ¿Qué pasa cuando pulsamos los dos pulsadores a la vez?

Los dos `si` se comprueban **siempre**, uno detrás de otro:

- el primero **enciende** el LED,
- el segundo lo **apaga**,
- y vuelta a empezar.

Por eso el LED no se queda encendido ni apagado. En el **Mejóralo 3** lo arreglamos.

<!--
Pide que comparen con lo que predijeron. El error no es de la placa: el
programa hace exactamente lo que le hemos dicho. Para que mande uno de
los dos pulsadores hace falta otra estructura (Mejóralo 3).
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Cuatro retos, de menos a más difícil

---

## Mejóralo 1: Luz cruzada

Añade el **LED verde** para que funcione al revés que el rojo:

- Al pulsar **SR**: LED rojo encendido y LED verde apagado.
- Al pulsar **SL**: LED rojo apagado y LED verde encendido.

<!--
Es un biestable: cada pulsador deja la placa en uno de dos estados
estables, y se mantiene al soltar.
-->

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** en cada condición añade un segundo bloque `encender LED` para el verde: en la de SR, que lo apague; en la de SL, que lo encienda.

</div>

---

## Mejóralo 2: LED virtual en pantalla

Crea un **objeto** en EchidnaML que cambie de **disfraz** (encendido y apagado) al mismo tiempo que cambia el LED de la placa.

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** como en Hola Mundo, usa **mensajes**: envía uno al pulsar SR y otro al pulsar SL, y en el objeto cambia de disfraz al recibirlos.

</div>

---

## Mejóralo 3: ¿Quién manda?

Si pulsas **SR y SL a la vez**, el programa enciende y apaga el LED sin parar.

Haz que, cuando pulses los dos, **mande uno de ellos**.

<!--
Reto avanzado: usa el `si ... si no`, que se presenta en el 2.4, y un
`si` dentro del `si no` (condicional anidado). No es un objetivo del
proyecto: es para quien vaya más rápido.
-->

---

## Mejóralo 3: Pista

<div class="pista">

**Pista:** usa un bloque `si ... si no`: pregunta primero por el pulsador que debe mandar y pon la pregunta por el otro dentro del `si no`. Así, el segundo pulsador solo se comprueba si el primero no está pulsado.

</div>

---

## Mejóralo 3: Ayuda

<div class="dos-columnas">
<div>

<div class="pista">

**Ayuda:** en esta solución manda **SR**: si está pulsado, el programa ya no mira SL.

¿Qué cambiarías para que mande **SL**?

</div>

</div>
<div class="centro">

![Bloques programación pulsadores con prioridad](../assets/images/programa-encender-apagar-led.svg)

</div>
</div>

<!--
En las máquinas, el botón de paro siempre manda sobre el de marcha: por
eso tiene sentido que mande SL. Para que mande SL, se pregunta primero
por SL (apagar) y la pregunta por SR va dentro del `si no`.
-->

---

## Mejóralo 4: Pulsador con memoria

Programa **un solo pulsador** (por ejemplo, **SL**) para que funcione como el interruptor de la luz de tu habitación:

- la primera vez que lo pulsas, enciende el LED;
- al volverlo a pulsar, lo apaga.

<!--
Es un conmutador. Necesita recordar el estado del LED, así que es el
primer proyecto con una variable.
-->

---

## Mejóralo 4: Ayuda

<div class="dos-columnas">
<div>

<div class="pista">

**Ayuda:** la variable **`estadoLED`** recuerda si el LED está apagado (`0`) o encendido (`1`). Cada pulsación de SL lo cambia al estado contrario.

</div>

</div>
<div class="centro">

![Bloques programación pulsador con memoria](../assets/images/programa-pulsador-memoria.svg)

</div>
</div>

<!--
`esperar hasta que no ¿botón SL pulsado?` espera a que se suelte el
pulsador. Sin él, mientras se mantiene pulsado SL el LED se
enciende y se apaga muchas veces seguidas y queda en un estado al azar.
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio en el que **los pulsadores SR y SL decidan qué hacen los LED**, con `si`.

Algunas ideas, por si te sirven:

- **Botón de aviso:** mientras pulses SR, el naranja parpadea; al soltarlo, se apaga.
- **Alarma:** SR la activa (el rojo parpadea) y SL la desactiva.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación; vale cualquier proyecto en el que
los pulsadores controlen los LED.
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

1. En este proyecto, ¿cuál es la **entrada** y cuál la **salida**?
2. ¿Qué devuelve `¿botón SR pulsado?` si no pulsamos el botón?
3. ¿Qué ocurre si pulsamos **SR y SL a la vez**? ¿Por qué?
4. ¿Qué le pasa al LED cuando **soltamos** el pulsador?

<!--
Respuestas:
1. Entradas: los pulsadores SR y SL. Salida: el LED rojo.
2. Falso (0).
3. El LED se enciende y se apaga sin parar: en cada vuelta, el primer
   `si` lo enciende y el segundo lo apaga, porque los dos se comprueban
   siempre. En el Mejóralo 3 lo arreglamos.
4. Nada: se queda como estaba. Si no pulsamos ninguno, no se cumple
   ningún `si` y el programa no cambia el LED.

La 3 ya se vio al predecir en «Replica el ejemplo»: aquí se recupera de
memoria y se explica.
-->

---

## He conseguido…

<div class="logros compacta">

| He conseguido | Hecha | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| Encender y apagar el LED con los pulsadores. | | | |
| Hacer que el LED verde funcione al revés que el rojo (Mejóralo&nbsp;1). | | | |
| Simular el LED en la pantalla con mensajes (Mejóralo&nbsp;2). | | | |
| Decidir qué pulsador manda si pulso los dos a la vez (Mejóralo&nbsp;3). | | | |
| Encender y apagar el LED con un solo pulsador (Mejóralo&nbsp;4). | | | |
| Crear un proyecto propio en el que los pulsadores controlan los LED (Crea). | | | |

</div>

<p class="nota-logros"><em>Con ayuda: has abierto la pista de la guía o te ha ayudado el docente.</em></p>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir el programa o confunde los
  pulsadores o el bloque `si`.
- Conseguido: el programa funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve los retos 3 y 4, explica quién manda con el
  `si ... si no` y para qué sirven la variable y el `esperar hasta que`,
  y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

| Qué he aprendido | Sé explicarlo / hacerlo | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| A leer una **entrada digital**: decir qué valor da `¿botón SR pulsado?` con el botón pulsado y sin pulsar. | | | |
| A distinguir la **entrada** y la **salida** de un proyecto. | | | |
| A explicar qué hace cada `si` y qué pasa si pulso SR y SL a la vez. | | | |
| A controlar el LED con pulsaciones y explicar por qué se queda como estaba al soltar el pulsador. | | | |

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado gradúa cada uno: lo sabe explicar o hacer, con ayuda o todavía no.
-->

---

## Comprueba lo que sabes: respuestas

1. Entradas: los pulsadores SR y SL. Salida: el LED rojo.
2. Falso (0).
3. El LED se enciende y se apaga sin parar: en cada vuelta, el primer `si` lo enciende y el segundo lo apaga, porque los dos se comprueban siempre. En el Mejóralo 3 lo arreglamos.
4. Nada: se queda como estaba. Si no pulsamos ninguno, no se cumple ningún `si` y el programa no cambia el LED.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes leer pulsadores y tomar decisiones con condicionales.

Siguiente proyecto: **2.4 Timbre**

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
