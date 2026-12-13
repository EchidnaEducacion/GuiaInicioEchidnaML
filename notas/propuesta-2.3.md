# Propuesta: nuevo 2.3 Interruptor de luz

Borrador para revisar. No forma parte de la guía ni se publica.

**Estado (13/12/2026):** propuesta completa de la guía, sin aplicar. Las diapositivas se
adaptan cuando se apruebe.

## Por qué

El 2.3 es el primer proyecto con condicional y ya presentaba un condicional anidado (`si ...
si no` con otro `si` dentro). Va contra la regla de un concepto computacional nuevo cada vez
(AGENTS.md, «Progresión entre proyectos»). No se puede adelantar el Timbre, porque
presentaría a la vez el pulsador y el zumbador.

## Qué cambia

- **Ejemplo**: dos `si` independientes (SR enciende, SL apaga), sin `si no`.
- **1.1**: el objetivo del condicional pasa a ser el bloque `si`. Se quita el de los
  condicionales anidados. Quedan cuatro objetivos.
- **SR y SL a la vez**: con dos `si`, el LED se enciende y se apaga en cada vuelta. **El error
  se usa en la predicción**: «Explícalo tú» pide predecir qué pasará al pulsar los dos, y
  «Cómo funciona» lo explica para comparar. La P3 lo recupera como evocación y el **Mejóralo 3** («¿Quién manda?») lo resuelve con el `si` dentro del `si no`,
  como mejora y no como objetivo. El reto 3 puede usar bloques que aún no se han visto
  (AGENTS.md, «Mejóralo y Crea»).
- **«Explícalo tú»**: añade los tres casos (SR, SL y los dos a la vez). **Excepción a la frase
  fija** de AGENTS.md: anotarla al aplicar.
- **Mejóralo**: el pulsador con memoria pasa a ser el 4. **Excepción: cuatro Mejóralo**, de
  momento.
- **Crea**: «con `si ... si no`» pasa a «con `si`».
- **He conseguido y Qué he aprendido**: en tablas, como en el piloto del 2.1.
- **Lo que pasa al 2.4 Timbre**: el `si ... si no` es allí lo nuevo; su 1.1 ya lo presenta
  así.

**Qué he aprendido y preguntas que lo comprueban:**

| Fila | Se comprueba con |
|---|---|
| A leer una **entrada digital**: decir qué valor da `¿botón SR pulsado?` con el botón pulsado y sin pulsar. | P2 |
| A distinguir la **entrada** y la **salida** de un proyecto. | P1 |
| A explicar qué hace cada `si` y qué pasa si pulso SR y SL a la vez. | P3 |
| A controlar el LED con pulsaciones y explicar por qué se queda como estaba al soltar el pulsador. | P4 |

## Por hacer o comprobar

- **Probar en la placa** qué se ve al pulsar SR y SL a la vez con los dos `si` (parpadeo,
  encendido a medias o apagado), y ajustar «Cómo funciona», la respuesta 3 y el Mejóralo 3.
- **Programa nuevo en Rgraficos**: `programa-encender-apagar-led-si.svg` (nombre provisional),
  con dos `si` independientes dentro de `por siempre`. La imagen actual,
  `programa-encender-apagar-led.svg` (el anidado, en el que manda SR), pasa a ser la Ayuda
  del Mejóralo 3.
- **Mejóralo 4 (pulsador con memoria)**: comprobar si su solución usa `si ... si no`; si lo
  usa, vale, porque es un reto avanzado.
- **Idea «Alarma» del Crea**: necesita recordar el estado (una variable) o un anidado. Ya era
  así antes. ¿Se mantiene?
- **Telesketch (2.10)**: su objetivo «combinar varios condicionales `si`» ya no es del todo
  nuevo. Se puede remitir al 2.3.
- **Libro** (`itinerario.md`, 5.3): los condicionales anidados pasan al 2.8 y al 2.9.

---

# 2.3 Interruptor de luz

![Imagen cabecera Interruptor de luz](../assets/images/Pulsadores.png "Imagen cabecera Interruptor de luz"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a programar un sistema de encendido y apagado manual con dos botones:

* Al presionar el **pulsador derecho (SR)**, el **LED rojo** se encenderá.
* Al presionar el **pulsador izquierdo (SL)**, el **LED rojo** se apagará.

### 1.1 Qué vamos a aprender

* A leer **entradas digitales** (saber si un botón está presionado o no).
* A diferenciar claramente entre una **Entrada (Input)** y una **Salida (Output)** en robótica:
    * **Entrada (SR y SL):** Detecta la orden del usuario.
    * **Salida (LED rojo):** Produce la respuesta (luz).
* A tomar decisiones en el programa mediante el bloque condicional **`si`**: si se cumple la condición, se ejecuta lo que hay dentro; si no, el programa sigue sin hacerlo.
* A controlar el estado de un actuador (LED) mediante eventos físicos (pulsaciones).

### 1.2 Qué vamos a usar

#### Componentes

* **Pulsador SR (Switch Right / Derecho):** Para encender el LED.
* **Pulsador SL (Switch Left / Izquierdo):** Para apagar el LED.
* **LED rojo:** Componente que cambia de estado según el botón pulsado.

![Pulsadores en EchidnaBlack2](../assets/images/Lupa_Pulsadores.png "Pulsadores en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el estado de los pulsadores usamos el bloque `¿botón SL pulsado?`:

![Bloque ¿botón pulsado?](../assets/images/bloque-pulsador.svg "Bloque ¿botón pulsado?"){ .img-bloque }

En el bloque puedes elegir el pulsador **SL** o **SR**. Devuelve **verdadero** (1) si está pulsado y **falso** (0) si no lo está.

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que enciende y apaga el LED rojo con los dos pulsadores.

![Bloques programación pulsadores](../assets/images/programa-encender-apagar-led-si.svg "Bloques programación pulsadores")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa: al pulsar SR, al pulsar SL y al pulsar **los dos a la vez**. Después pruébalo, lee cómo funciona y compara.

**Cómo funciona**:

El programa comprueba los dos pulsadores, uno detrás de otro, y vuelve a empezar: si el pulsador derecho está presionado, enciende el LED rojo; si el pulsador izquierdo está presionado, lo apaga. Si no pulsamos ninguno, no se cumple ninguna condición y el LED se queda como estaba.

El programa revisa continuamente:

```
SI el pulsador derecho (SR) está presionado:
    --> Enciende el LED rojo.

SI el pulsador izquierdo (SL) está presionado:
    --> Apaga el LED rojo.
```

¿Y si pulsamos los dos a la vez? Los dos `si` se comprueban siempre, uno detrás de otro: el primero enciende el LED y el segundo lo apaga, en cada vuelta. Por eso el LED no se queda encendido ni apagado. *(Por comprobar en la placa: qué se ve exactamente.)* En el Mejóralo 3 lo arreglamos.

### 2.2 Mejóralo

Prueba a realizar algunas de las siguientes modificaciones al proyecto:

1. **Luz cruzada (biestable):** Añade el **LED verde** al programa para que funcionen de forma alterna:
    * Al pulsar **SR**: LED rojo encendido y LED verde apagado.
    * Al pulsar **SL**: LED rojo apagado y LED verde encendido.
2. **LED virtual en pantalla:** Crea un objeto en EchidnaML que cambie de disfraz (encendido/apagado) al mismo tiempo que cambia el LED físico de la placa.
3. **¿Quién manda?:** Si pulsas SR y SL a la vez, el programa enciende y apaga el LED sin parar. Haz que, cuando pulses los dos, mande uno de ellos.

    ??? pista "Ver pista"

        Usa un bloque `si ... si no`: pregunta primero por el pulsador que debe mandar y pon la pregunta por el otro dentro del `si no`. Así, el segundo pulsador solo se comprueba si el primero no está pulsado.

    ??? ayuda "Ver ayuda"

        En esta solución manda SR: si está pulsado, el LED se enciende y el programa ya no mira SL.

        ![Bloques programación pulsadores con prioridad](../assets/images/programa-encender-apagar-led.svg "Bloques programación pulsadores con prioridad")

        En las máquinas, el botón de paro siempre manda sobre el de marcha. ¿Qué cambiarías para que mande SL?

4. **Pulsador con memoria (conmutador):** Programa un solo pulsador (por ejemplo, **SL**) para que funcione como el interruptor de la luz de tu habitación: la primera vez que lo pulsas enciende el LED, y al volverlo a pulsar lo apaga.

    ??? ayuda "Ver ayuda"

        Esta última mejora es más compleja, así que te dejamos una posible solución:

        ![Bloques programación pulsador con memoria](../assets/images/programa-pulsador-memoria.svg "Bloques programación pulsador con memoria")

        La clave es la variable **`estadoLED`**, que recuerda si el LED está apagado (`0`) o encendido (`1`). Cada vez que pulsamos **SL**, el programa cambia el LED al estado contrario y actualiza la variable. El bloque **`esperar hasta que no ¿botón SL pulsado?`** hace que el programa espere a que soltemos el pulsador; sin él, mientras lo mantenemos pulsado el LED se encendería y apagaría muchas veces seguidas.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que los pulsadores SR y SL decidan qué hacen los LED, con `si`.

??? ideas "Ver ideas"

    * **Botón de aviso:** mientras pulses SR, el LED naranja parpadea; al soltarlo, se apaga.
    * **Alarma:** SR activa la alarma (el LED rojo parpadea) y SL la desactiva.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. En este proyecto, ¿cuál es la **entrada** y cuál la **salida**?
2. ¿Qué devuelve `¿botón SR pulsado?` si no pulsamos el botón?
3. ¿Qué ocurre si pulsamos **SR y SL a la vez**? ¿Por qué?
4. ¿Qué le pasa al LED cuando **soltamos** el pulsador?

!!! comprueba "Compruébalo"

    Prueba cada caso en la placa: pulsa SR, SL, los dos a la vez y suéltalos, y mira el LED. Para la 2, haz clic en el bloque `¿botón SR pulsado?` sin pulsar el botón. La respuesta a la 1 la tienes en «1.1 Qué vamos a aprender».

### 3.2 He conseguido

<div class="logros" markdown="1">

| He conseguido | Hecha | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| Encender y apagar el LED con los pulsadores. | | | |
| Hacer que el LED verde funcione al revés que el rojo (Mejóralo 1). | | | |
| Simular el LED en la pantalla con mensajes (Mejóralo 2). | | | |
| Decidir qué pulsador manda si pulso los dos a la vez (Mejóralo 3). | | | |
| Encender y apagar el LED con un solo pulsador (Mejóralo 4). | | | |

</div>

*Con ayuda: has abierto la pista de la guía o te ha ayudado el docente.*

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

| Qué he aprendido | Sé explicarlo / hacerlo | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| A leer una **entrada digital**: decir qué valor da `¿botón SR pulsado?` con el botón pulsado y sin pulsar. | | | |
| A distinguir la **entrada** y la **salida** de un proyecto. | | | |
| A explicar qué hace cada `si` y qué pasa si pulso SR y SL a la vez. | | | |
| A controlar el LED con pulsaciones y explicar por qué se queda como estaba al soltar el pulsador. | | | |

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Entradas: los pulsadores SR y SL. Salida: el LED rojo.
    2. Falso (0).
    3. El LED se enciende y se apaga sin parar: en cada vuelta, el primer `si` lo enciende y el segundo lo apaga, porque los dos se comprueban siempre. *(Por comprobar en la placa: si se ve parpadear, encendido a medias o apagado.)* En el Mejóralo 3 lo arreglamos.
    4. Nada: se queda como estaba. Si no pulsamos ninguno, no se cumple ningún `si` y el programa no cambia el LED.
