# 2.11 Movemos el echidna

![Imagen cabecera Movemos el echidna](../assets/images/Movemos_echidna.png "Imagen cabecera Movemos el echidna"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a convertir la placa en un **mando de videojuego**: al **inclinar la placa** hacia un lado, el personaje de Echidna se moverá por la pantalla en esa dirección, y si **levantas la placa de golpe**, el personaje dará un **salto**.

### 1.1 Qué vamos a aprender

* A utilizar el **acelerómetro** para detectar la **inclinación** y los **movimientos bruscos** de la placa.
* A leer los valores de los tres ejes: **X**, **Y** y **Z**.
* A mover un personaje por el escenario usando sus **coordenadas** (`sumar a x` y `sumar a y`).
* A animar un personaje cambiando de **disfraz**.
* A ejecutar dos programas a la vez usando **dos hilos** de ejecución.

### 1.2 Qué vamos a usar

#### Componentes

* **Acelerómetro:** Sensor que mide los movimientos de la placa en los tres ejes. Con los ejes **X** e **Y** detecta hacia dónde inclinas la placa, gracias a la fuerza de la gravedad. Con el eje **Z** detecta los movimientos bruscos hacia arriba o hacia abajo.

![Acelerómetro en EchidnaBlack2](../assets/images/Lupa_Acelerometro.png "Acelerómetro en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el acelerómetro usamos el bloque `leer acelerómetro`, en el que puedes elegir el eje **x**, **y** o **z**:

![Bloque leer acelerómetro](../assets/images/Bloque_acelerometro.png "Bloque leer acelerómetro"){ .img-bloque }

Estos son los valores que nos da:

* **En reposo:** alrededor de 0 en los ejes X e Y, y alrededor de 1 en el eje Z.
* **Ejes X e Y:** al inclinar la placa, el valor cambia de 0 hasta -1 hacia un lado y hasta 1 hacia el otro.
* **Eje Z:** al mover la placa bruscamente, el valor se aleja mucho de 1.

## 2. Programamos

### 2.1 Replica el ejemplo

Usaremos el personaje de **Echidna** que aparece en el escenario. Construye este programa, que mueve el echidna al inclinar la placa y lo hace saltar al levantarla de golpe.

![Bloques programación Movemos el echidna](../assets/images/Ejemplo_acelerometro.png "Bloques programación Movemos el echidna")

El programa tiene **dos hilos** de ejecución, es decir, dos grupos de bloques que empiezan a la vez al hacer clic en la bandera verde y funcionan al mismo tiempo.

Con la placa plana, los ejes x e y dan valores cercanos a 0. Los valores 0,5 y -0,5 actúan como umbrales.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    * **Hilo de movimiento:** revisa continuamente los ejes X e Y. Si la placa está inclinada, suma o resta 10 a la posición del personaje y cambia de disfraz para que parezca que camina.
    * **Hilo de salto:** revisa continuamente el eje Z. Si detecta un movimiento brusco, el personaje sube 50 pasos (10 veces 5) y vuelve a bajar.

    Hilo de movimiento, el programa revisa continuamente:

    ```
    SI el eje x es menor de -0,5 (placa inclinada a la izquierda):
        --> El personaje se desplaza hacia la izquierda.

    SI el eje x es mayor de 0,5 (placa inclinada a la derecha):
        --> El personaje se desplaza hacia la derecha.

    SI el eje y es menor de -0,5 (placa inclinada hacia atrás):
        --> El personaje se desplaza hacia abajo.

    SI el eje y es mayor de 0,5 (placa inclinada hacia delante):
        --> El personaje se desplaza hacia arriba.
    ```

    Hilo de salto, el programa revisa continuamente:

    ```
    SI el eje z es mayor de 1,5 (placa levantada de golpe):
        --> El personaje salta: sube y vuelve a bajar.
    ```

    Si la placa está casi plana, no se cumple ninguna condición y el personaje se queda quieto.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Sin salirse de la pantalla:** Haz que el personaje vuelva al centro del escenario al hacer clic en la bandera verde y que no pueda salirse por los bordes.

    ??? pista "Ver pista"

        Usa el bloque `rebotar si toca un borde`.

2. **Salto con efectos:** Haz que, cada vez que el personaje salte, suene el **zumbador** y se encienda el **LED RGB**.
3. **Recoge la comida:** Añade un nuevo objeto (por ejemplo, una hormiga) en una posición al azar. Cuando el echidna lo toque, suma un punto a una **variable** y mueve la comida a otra posición al azar.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que el **acelerómetro** detecte la inclinación o los movimientos de la placa.

??? ideas "Ver ideas"

    * **Nivel de burbuja:** el LED verde se enciende cuando la placa está horizontal y el rojo, cuando está inclinada.
    * **Alarma antirrobo:** si alguien levanta o mueve la placa, suena el zumbador y parpadea el LED rojo.
    * **Dado electrónico:** al agitar la placa, el echidna dice un número al azar del 1 al 6.

## 3. Evaluación

### 3.1 Comprueba lo que sabes

1. ¿Qué valor da el eje **z** con la placa en reposo?
2. ¿Qué pasa si inclinas la placa **muy poco**?
3. ¿Qué es un **hilo** y por qué usamos dos?
4. ¿Cuántos pasos sube el echidna al saltar?

!!! comprueba "Compruébalo"

    Inclina y agita la placa mirando los valores del acelerómetro en EchidnaML. Para la 4, sigue el bloque `repetir` del salto.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Mover el echidna inclinando la placa y hacerlo saltar.
* Que no se salga de la pantalla (Mejóralo 1).
* Que suene el zumbador y se encienda el LED RGB al saltar (Mejóralo 2).
* Recoger comida y contar los puntos (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé explicar qué pasa si inclino poco la placa y por qué.
* Sé decir qué valor da el eje z con la placa en reposo.
* Sé calcular cuántos pasos sube el echidna al saltar.
* Sé animar el echidna cambiando de disfraz.
* Sé explicar qué es un hilo y por qué usamos dos.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Alrededor de 1.
    2. Nada: no se llega al umbral de 0,5 y el echidna se queda quieto.
    3. Un grupo de bloques que funciona a la vez que otros. Usamos dos para que el echidna pueda moverse y saltar al mismo tiempo.
    4. 50 pasos: repite 10 veces sumar 5.
