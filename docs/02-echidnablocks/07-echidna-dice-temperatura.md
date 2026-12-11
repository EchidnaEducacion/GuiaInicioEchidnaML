# 2.7 El echidna dice la temperatura

![Imagen cabecera El echidna dice la temperatura](../assets/images/Temperatura.png "Imagen cabecera El echidna dice la temperatura"){ .img-cabecera }

## 1. Qué vamos a hacer

<div class="img-text-row" markdown="1">
![El echidna dice la temperatura](../assets/images/Echidna_dice-temperatura.png "El echidna dice la temperatura"){ width="300" }

Vamos a convertir a nuestro echidna en un **hombre del tiempo**: cada vez que pulses la tecla **t** del teclado del ordenador, el echidna nos dirá en un bocadillo qué **temperatura** hace, medida con el sensor de la placa.
</div>

### 1.1 Qué vamos a aprender

* A utilizar el **sensor de temperatura** para medir la temperatura ambiente en **grados Celsius** (°C).
* A iniciar un programa al **pulsar una tecla** del ordenador.
* A **unir textos** y valores de un sensor para construir una frase.
* A hacer que un personaje **diga** mensajes en un bocadillo.

### 1.2 Qué vamos a usar

#### Componentes

* **Sensor de temperatura:** Mide la temperatura del ambiente. Entrega un voltaje que depende de la temperatura.

![Sensor de temperatura en EchidnaBlack2](../assets/images/Lupa_Temperatura.png "Sensor de temperatura en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer la temperatura usamos el bloque `leer temperatura`, que convierte ese voltaje directamente a grados Celsius (°C):

![Bloque leer temperatura](../assets/images/bloque-temperatura.svg "Bloque leer temperatura"){ .img-bloque }

Si marcas la casilla que hay junto al bloque, verás la temperatura en el escenario.

## 2. Programamos

### 2.1 Replica el ejemplo

Usaremos el personaje de **Echidna** que aparece en el escenario. Construye este programa, que hace que el echidna diga la temperatura del aula.

![Bloques programación El echidna dice la temperatura](../assets/images/programa-dice-temperatura.svg "Bloques programación El echidna dice la temperatura")

Dentro de un bloque `unir` solo caben dos partes: para juntar tres, usamos un `unir` dentro de otro.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    El programa empieza al pulsar la tecla **t**: el echidna dice durante 2 segundos una frase formada con el bloque `unir`, que junta tres partes: el texto "Hola, ahora hace una temperatura de ", el valor del sensor y el símbolo "ºC".

    ```
    CUANDO se pulsa la tecla t:
        --> Se lee la temperatura del sensor.
        --> El echidna dice la frase con la temperatura durante 2 segundos.
    ```

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Sin tantos decimales:** El sensor da la temperatura con decimales (por ejemplo, 16.61). Usa el bloque `redondear` para que el echidna diga solo un número entero.
2. **Grados Fahrenheit:** Haz que el echidna diga también la temperatura en grados Fahrenheit (°F). Para calcularla, multiplica los grados Celsius por 1.8 y súmale 32.
3. **Fondo de frío y calor:** Añade dos fondos al escenario de EchidnaML, uno que represente el frío (por ejemplo, un paisaje nevado) y otro el calor (por ejemplo, una playa). Haz que se muestre uno u otro según si la temperatura está por debajo o por encima de un valor. Para probarlo, calienta el sensor tocándolo suavemente con el dedo.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que un personaje **informe** con frases construidas con `unir` a partir de los sensores de la placa (temperatura y luz).

??? ideas "Ver ideas"

    * **Reportero del aula:** al pulsar una tecla, el echidna dice en una sola frase la temperatura y la luz del aula, por ejemplo: «Hace 21 °C y la luz es 640».
    * **Entrevista:** otro personaje pregunta «¿Qué tiempo hace hoy?» y el echidna le contesta con la temperatura. Los dos personajes se turnan con mensajes, como en el Mejóralo 3 de Hola Mundo.
    * **Récord del día:** el echidna recuerda la temperatura más alta que ha medido y, al pulsar la tecla **r**, dice «La máxima de hoy ha sido … °C». Necesitas una variable y un `si`.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿En qué unidad da la temperatura el bloque `leer temperatura`?
2. ¿Por qué usamos un `unir` dentro de otro?
3. ¿Qué pasa si quitamos el espacio del final de «…temperatura de »?
4. ¿Qué cambiarías para que el programa empiece con la **bandera verde**?

!!! comprueba "Compruébalo"

    Haz cada cambio en EchidnaML y mira lo que dice el echidna. La respuesta a la 1 la tienes en «1.1 Qué vamos a aprender».

### 3.2 He conseguido

<div class="logros" markdown="1">

* Que el echidna diga la temperatura al pulsar la tecla t.
* Que diga la temperatura sin decimales (Mejóralo 1).
* Que diga también la temperatura en grados Fahrenheit (Mejóralo 2).
* Cambiar el fondo según haga frío o calor (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé leer la temperatura con el sensor y decir en qué unidad la da.
* Sé cambiar la tecla o el evento que pone en marcha el programa.
* Sé explicar por qué hace falta un `unir` dentro de otro para construir la frase.
* Sé hacer que el echidna diga una frase con el valor de un sensor.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. En grados Celsius (°C).
    2. Porque en un `unir` solo caben dos partes y la frase tiene tres.
    3. El número sale pegado a la palabra «de».
    4. Cambiar `al presionar tecla t` por `al hacer clic en` la bandera verde.
