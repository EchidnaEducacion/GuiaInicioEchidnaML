---
marp: true
theme: echidna
paginate: true
footer: "2.4 Timbre · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.4 Timbre

![Timbre](../assets/images/Zumbador.png)

<div class="descarga"><a href="04-timbre.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: primer proyecto con sonido. Antes de empezar, baja el
volumen con el potenciómetro Volume de cada placa: con muchas placas
sonando a la vez el aula se vuelve ruidosa.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a programar un **timbre eléctrico**:

- el **zumbador** suena **mientras mantenemos pulsado** el **pulsador izquierdo (SL)**,
- y deja de sonar en cuanto lo **soltamos**.

<!--
Compáralo con el interruptor de luz (2.3): allí el LED se quedaba
encendido al soltar el botón; aquí el sonido dura solo mientras el botón
está pulsado.
-->

---

## Qué vamos a aprender

- A controlar un actuador de sonido (el **zumbador**) con un botón de entrada.
- A evaluar estados en tiempo real: pulsado o soltado.
- A usar el condicional **`si ... si no`** para que el zumbador suene solo mientras el pulsador está pulsado.

---

## Componentes

<div class="dos-columnas">
<div>

- **Pulsador SL** (izquierdo): entrada que activa el sonido.
- **Zumbador:** salida que genera pitidos.

El volumen se ajusta con el potenciómetro **Volume**.

</div>
<div>

![Zumbador en EchidnaBlack2](../assets/images/Lupa_Zumbador.png)

</div>
</div>

<!--
Si hay algo conectado al jack de audio, el zumbador se desconecta y no
suena.
-->

---

## Programación

Para hacer sonar el zumbador usamos el bloque `encender zumbador`:

<div class="centro">
<img class="img-bloque" src="../assets/images/Bloque_zumbador.png" alt="Bloque encender zumbador">
</div>

En el bloque elegimos si queremos **encender** o **apagar** el zumbador.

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

Pulsa la **bandera verde** para ejecutarlo y mantén pulsado **SL**.

</div>
<div class="centro">

![Bloques programación zumbador](../assets/images/Ejemplo_pulsador-zumbador.png)

</div>
</div>

---

## Cómo funciona

`por siempre` revisa el pulsador una y otra vez:

```
SI el pulsador SL está pulsado:
    --> El zumbador suena.

SI NO (SL está soltado):
    --> El zumbador deja de sonar.
```

Así, el zumbador solo suena mientras mantenemos pulsado SL.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

Errores típicos:
- Falta el `apagar zumbador` en el `si no`: el zumbador empieza a sonar y
  ya no se calla.
- Se ha elegido SR en lugar de SL.
- El volumen está al mínimo o hay algo conectado al jack: parece que el
  programa no funciona.
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Tres retos, de menos a más difícil

---

## Mejóralo 1: Alarma intermitente

Haz que, al mantener pulsado **SL**, el sonido no sea continuo, sino **pitidos intermitentes** tipo alarma:

- sonido `0.1` segundos,
- silencio `0.1` segundos.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** dentro del `si`, enciende el zumbador, espera `0.1` segundos, apágalo y vuelve a esperar `0.1` segundos.

</div>

---

## Mejóralo 2: Emisor de código Morse

Programa los dos pulsadores para que emitan pitidos de **distinta duración**:

- **SL:** pitido corto (punto, `0.2` segundos).
- **SR:** pitido largo (raya, `0.6` segundos).

Combina puntos y rayas para enviar **mensajes secretos** en código Morse a tus compañeros.

<!--
En Morse, la raya dura tres veces el punto. Por ejemplo, SOS es
· · · — — — · · ·
-->

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** usa un `si` para cada pulsador. Dentro de cada uno, enciende el zumbador, espera el tiempo del pitido y apágalo.

</div>

---

## Mejóralo 3: Efecto visual de altavoz

Crea o elige un **objeto** con forma de altavoz o campana.

Haz que **cambie de tamaño** o **gire** de un lado a otro, como si vibrara, mientras el zumbador está sonando.

---

## Mejóralo 3: Ayuda

<div class="pista">

**Ayuda:** en el objeto, usa `al hacer clic en` y `por siempre` con un `si ¿botón SL pulsado? entonces`:

- en el `si`: `girar 15 grados` a un lado, `esperar 0.1 segundos`, `girar 15 grados` al otro y `esperar 0.1 segundos`;
- en el `si no`: `apuntar en dirección 90`, para dejarlo recto.

</div>

<div class="centro">

![width:700px Bloques girar 15 grados a un lado y al otro](../assets/images/AyudaTimbre.png)

</div>

<!--
También puede hacerse con mensajes, como en los retos de LED virtual de
2.1 y 2.3.
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio en el que **los pulsadores controlen el zumbador** (y, si quieres, los LED).

Algunas ideas, por si te sirven:

- **Timbre con luz:** al pulsar, suena y se enciende el LED rojo, para quien no oye bien.
- **Juego de reflejos:** tras una espera suena el zumbador; quien pulse antes enciende su LED.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación; vale cualquier proyecto en el que
los pulsadores controlen el zumbador.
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

## **3** Evaluación

Comprueba lo que has conseguido

---

## Comprueba lo que sabes

1. ¿Qué ocurre si quitamos el bloque `apagar zumbador` del `si no`?
2. ¿Cómo bajamos el **volumen** del zumbador?
3. ¿Qué cambiarías para que el timbre funcione con el pulsador **SR**?
4. ¿En qué se diferencia este timbre del **interruptor de luz** (2.3)?

<!--
Respuestas:
1. El zumbador empieza a sonar al pulsar SL y ya no deja de sonar.
2. Girando el potenciómetro Volume de la placa.
3. Elegir SR en el bloque `¿botón pulsado?`.
4. En el interruptor, el LED se queda como está al soltar el botón; en el
   timbre, el sonido dura solo mientras el botón está pulsado.
-->

---

## He conseguido…

<div class="logros">

- Hacer sonar el zumbador solo mientras pulso SL.
- Convertir el timbre en una alarma intermitente (Mejóralo 1).
- Emitir pitidos cortos y largos para enviar Morse (Mejóralo 2).
- Hacer que un objeto vibre en pantalla mientras suena (Mejóralo 3).
- Crear un proyecto propio que usa el zumbador con los pulsadores (Crea).

</div>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir el programa o el zumbador no
  deja de sonar al soltar SL.
- Conseguido: el programa funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve el reto 3 (el objeto se mueve solo mientras
  suena el zumbador) y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

- Sé hacer que el zumbador suene con un pulsador y cambiar qué pulsador lo activa.
- Sé explicar en qué se diferencia el timbre del interruptor de luz al soltar el botón.
- Sé explicar qué pasa si quito `apagar zumbador` del `si no`.

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado marca los que cree haber conseguido.
-->

---

## Comprueba lo que sabes: respuestas

1. El zumbador empieza a sonar al pulsar SL y ya no deja de sonar.
2. Girando el potenciómetro Volume de la placa.
3. Elegir SR en el bloque `¿botón pulsado?`.
4. En el interruptor, el LED se queda como está al soltar el botón; en el timbre, el sonido dura solo mientras el botón está pulsado.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes hacer sonar la placa al pulsar un botón.

Siguiente proyecto: **2.5 Interruptor crepuscular**

---

## Licencia

<div class="licencia">

![Licencia Creative Commons BY-SA 4.0](../assets/images/Licencia_CC_BY-SA.svg)

**Proyectos de inicio con EchidnaML** · **Autoría:** Echidna Educación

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
