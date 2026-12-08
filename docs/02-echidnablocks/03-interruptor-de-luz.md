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
* A tomar decisiones en el programa mediante el bloque condicional **`si ... si no`**: si se cumple la condición se ejecuta una parte del programa y, si no, la otra.
* A utilizar **condicionales anidados** (`si ... si no` y dentro otro `si`).
* A controlar el estado de un actuador (LED) mediante eventos físicos (pulsaciones).

### 1.2 Qué vamos a usar

#### Componentes

* **Pulsador SR (Switch Right / Derecho):** Para encender el LED.
* **Pulsador SL (Switch Left / Izquierdo):** Para apagar el LED.
* **LED rojo:** Componente que cambia de estado según el botón pulsado.

![Pulsadores en EchidnaBlack2](../assets/images/Lupa_Pulsadores.png "Pulsadores en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el estado de los pulsadores usamos el bloque `¿botón SL pulsado?`:

![Bloque ¿botón pulsado?](../assets/images/Bloque_pulsador.png "Bloque ¿botón pulsado?"){ .img-bloque }

En el bloque puedes elegir el pulsador **SL** o **SR**. Devuelve **verdadero** (1) si está pulsado y **falso** (0) si no lo está.

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que enciende y apaga el LED rojo con los dos pulsadores.

![Bloques programación pulsadores](../assets/images/Ejemplo_encender_apagar_led_pulsadores.png "Bloques programación pulsadores")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, lee cómo funciona y compara.

**Cómo funciona**:

El programa comprueba si el pulsador derecho está presionado; en ese caso, enciende el LED rojo. Si no lo está y presionamos el pulsador izquierdo, el LED se apaga.

El programa revisa continuamente:

```
SI el pulsador derecho (SR) está presionado:
    --> Enciende el LED rojo inmediatamente.

SI NO (es decir, si SR no está presionado el programa comprueba la segunda condición):
    SI el pulsador izquierdo (SL) está presionado:
        --> Apaga el LED rojo.
```

### 2.2 Mejóralo

Prueba a realizar algunas de las siguientes modificaciones al proyecto:

1. **Luz cruzada (biestable):** Añade el **LED verde** al programa para que funcionen de forma alterna:
    * Al pulsar **SR**: LED rojo encendido y LED verde apagado.
    * Al pulsar **SL**: LED rojo apagado y LED verde encendido.
2. **LED virtual en pantalla:** Crea un objeto en EchidnaML que cambie de disfraz (encendido/apagado) al mismo tiempo que cambia el LED físico de la placa.
3. **Pulsador con memoria (conmutador):** Programa un solo pulsador (por ejemplo, **SL**) para que funcione como el interruptor de la luz de tu habitación: la primera vez que lo pulsas enciende el LED, y al volverlo a pulsar lo apaga.

    ??? ayuda "Ver ayuda"

        Esta última mejora es más compleja, así que te dejamos una posible solución:

        ![Bloques programación pulsador con memoria](../assets/images/Ejemplo_pulsador_memoria.png "Bloques programación pulsador con memoria")

        La clave es la variable **`estadoLED`**, que recuerda si el LED está apagado (`0`) o encendido (`1`). Cada vez que pulsamos **SL**, el programa cambia el LED al estado contrario y actualiza la variable. El bloque **`esperar hasta que no ¿botón SL pulsado?`** hace que el programa espere a que soltemos el pulsador; sin él, mientras lo mantenemos pulsado el LED se encendería y apagaría muchas veces seguidas.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que los pulsadores SR y SL decidan qué hacen los LED, con `si ... si no`.

??? ideas "Ver ideas"

    * **Botón de aviso:** mientras pulses SR, el LED naranja parpadea; al soltarlo, se apaga.
    * **Alarma:** SR activa la alarma (el LED rojo parpadea) y SL la desactiva.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. En este proyecto, ¿cuál es la **entrada** y cuál la **salida**?
2. ¿Qué devuelve `¿botón SR pulsado?` si no pulsamos el botón?
3. ¿Qué ocurre si pulsamos **SR y SL a la vez**?
4. ¿Qué le pasa al LED cuando **soltamos** el pulsador?

!!! comprueba "Compruébalo"

    Prueba cada caso en la placa: pulsa SR, SL, los dos a la vez y suéltalos, y mira el LED. Para la 2, haz clic en el bloque `¿botón SR pulsado?` sin pulsar el botón. La respuesta a la 1 la tienes en «1.1 Qué vamos a aprender».

### 3.2 He conseguido

<div class="logros" markdown="1">

* Encender y apagar el LED con los pulsadores.
* Hacer que el LED verde funcione al revés que el rojo (Mejóralo 1).
* Simular el LED en la pantalla con mensajes (Mejóralo 2).
* Encender y apagar el LED con un solo pulsador (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé decir qué valor da `¿botón SR pulsado?` con el botón pulsado y sin pulsar.
* Sé señalar cuál es la entrada y cuál la salida en este proyecto.
* Sé explicar qué hace el programa al pulsar SR y al pulsar SL.
* Sé explicar por qué se enciende el LED si pulso SR y SL a la vez.
* Sé explicar por qué el LED se queda como estaba al soltar el pulsador.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Entradas: los pulsadores SR y SL. Salida: el LED rojo.
    2. Falso (0).
    3. Se enciende el LED: el programa comprueba primero SR, y SL solo se mira si SR no está pulsado.
    4. Nada: se queda como estaba, porque el programa solo cambia el LED cuando hay una pulsación.
