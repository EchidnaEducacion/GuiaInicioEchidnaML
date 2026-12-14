# 2.11 Movemos el echidna

![Imagen cabecera Movemos el echidna](../assets/images/Movemos_echidna.png "Imagen cabecera Movemos el echidna"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a convertir la placa en un **mando de videojuego**: al **inclinar la placa** hacia un lado, el personaje de Echidna se moverá por la pantalla en esa dirección, y si **levantas la placa de golpe**, el personaje dará un **salto**.

### 1.1 Qué vamos a aprender

* A utilizar el **acelerómetro** para detectar la **inclinación** y los **movimientos bruscos** de la placa.
* A leer los valores de los tres ejes: **X**, **Y** y **Z**.
* A mover un personaje por el escenario usando sus **coordenadas** (`sumar a x` y `sumar a y`).
* A animar un personaje cambiando de **disfraz**.
* A ejecutar dos programas a la vez usando **dos hilos** de ejecución (en el Mejóralo 3).

### 1.2 Qué vamos a usar

#### Componentes

* **Acelerómetro:** Sensor que mide los movimientos de la placa en los tres ejes. Con los ejes **X** e **Y** detecta hacia dónde inclinas la placa, gracias a la fuerza de la gravedad. Con el eje **Z** detecta los movimientos bruscos hacia arriba o hacia abajo.

![Acelerómetro en EchidnaBlack2](../assets/images/Lupa_Acelerometro.png "Acelerómetro en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el acelerómetro usamos el bloque `leer acelerómetro`, en el que puedes elegir el eje **x**, **y** o **z**:

![Bloque leer acelerómetro](../assets/images/bloque-acelerometro.svg "Bloque leer acelerómetro"){ .img-bloque }

Estos son los valores que nos da:

* **En reposo:** alrededor de 0 en los ejes X e Y, y alrededor de 1 en el eje Z.
* **Ejes X e Y:** al inclinar la placa, el valor cambia de 0 hasta -1 hacia un lado y hasta 1 hacia el otro.
* **Eje Z:** al mover la placa bruscamente, el valor se aleja mucho de 1.

## 2. Programamos

### 2.1 Replica el ejemplo

Usaremos el personaje de **Echidna** que aparece en el escenario. Construye este programa, que mueve el echidna a izquierda y derecha al inclinar la placa.

![Bloques programación Movemos el echidna con el eje X](../assets/images/programa-movemos-el-echidna-guia-inicio.svg "Bloques programación Movemos el echidna con el eje X")

Con la placa plana, el eje x da valores cercanos a 0. Los valores 0,5 y -0,5 actúan como umbrales.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    El programa revisa continuamente el eje X. Si la placa está inclinada, suma o resta 10 a la posición x del personaje y cambia de disfraz para que parezca que camina.

    ```
    SI el eje x es menor de -0,5 (placa inclinada a la izquierda):
        --> El personaje se desplaza hacia la izquierda.

    SI el eje x es mayor de 0,5 (placa inclinada a la derecha):
        --> El personaje se desplaza hacia la derecha.
    ```

    Si la placa está casi plana, no se cumple ninguna condición y el personaje se queda quieto.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Completa el eje Y:** Completa el programa para que el echidna también suba y baje al inclinar la placa hacia delante y hacia atrás.

    ??? pista "Ver pista"

        Copia los dos `si` del eje X, cambia el eje a `y` y usa `sumar a y` en lugar de `sumar a x`.

2. **Sin salirse de la pantalla:** Haz que el personaje vuelva al centro del escenario al hacer clic en la bandera verde y que no pueda salirse por los bordes.

    ??? pista "Ver pista"

        Usa el bloque `rebotar si toca un borde`.

3. **Salta:** Haz que el echidna dé un salto al levantar la placa de golpe: con un movimiento brusco, el eje **z** pasa de `1.5`. Para que pueda saltar mientras camina, usa un segundo programa que también empiece con la bandera verde. Así el programa tiene **dos hilos** de ejecución, es decir, dos grupos de bloques que empiezan a la vez y funcionan al mismo tiempo.

    ??? ayuda "Ver ayuda"

        Para saltar, el echidna sube 50 pasos (10 veces 5) y vuelve a bajar. Este es el programa completo, con los dos hilos:

        ![Bloques programación Movemos el echidna con salto](../assets/images/programa-movemos-el-echidna.svg "Bloques programación Movemos el echidna con salto")

4. **Más inclinación, más velocidad:** Haz que el echidna camine más deprisa cuanto más inclines la placa, y más despacio si la inclinas poco.

    ??? pista "Ver pista"

        Crea una variable `velocidad` y, dentro del `por siempre`, guarda en ella `leer acelerómetro x` multiplicado por `20`. Después usa `sumar a x` con la variable `velocidad`. ¿Siguen haciendo falta los dos `si`? ¿Qué pasa con la placa plana?

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que el **acelerómetro** detecte la inclinación o los movimientos de la placa.

??? ideas "Ver ideas"

    * **Sigue mejorando el videojuego:** añade comida (por ejemplo, una hormiga) en una posición al azar; cuando el echidna la toque, suma un punto a una **variable** y la comida va a otra posición al azar. O haz que, cada vez que el echidna salte, suene el **zumbador** y se encienda el **LED RGB**.
    * **Nivel de burbuja:** el LED verde se enciende cuando la placa está horizontal y el rojo, cuando está inclinada.
    * **Alarma antirrobo:** si alguien levanta o mueve la placa, suena el zumbador y parpadea el LED rojo.
    * **Dado electrónico:** al agitar la placa, el echidna dice un número al azar del 1 al 6.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Qué valor da el eje **x** con la placa plana?
2. ¿Qué pasa si inclinas la placa **muy poco**?
3. ¿Qué pasa si quitamos el bloque `siguiente disfraz`?
4. ¿Qué cambiarías para que el echidna camine **más deprisa**?

!!! comprueba "Compruébalo"

    Inclina la placa mirando los valores del acelerómetro en EchidnaML. Para la 3 y la 4, haz el cambio y prueba el programa.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Mover el echidna a izquierda y derecha inclinando la placa.
* Moverlo también arriba y abajo con el eje Y (Mejóralo 1).
* Que no se salga de la pantalla (Mejóralo 2).
* Hacerlo saltar con un segundo hilo (Mejóralo 3).
* Que camine más deprisa cuanto más inclino la placa (Mejóralo 4).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé explicar qué pasa si inclino poco la placa y por qué.
* Sé decir qué valor da el eje x con la placa plana.
* Sé hacer que el echidna camine más deprisa cambiando `sumar a x`.
* Sé explicar qué pasa si quito `siguiente disfraz`.
* Sé explicar qué es un hilo y por qué usamos dos para saltar (Mejóralo 3).

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Alrededor de 0.
    2. Nada: no se llega al umbral de 0,5 y el echidna se queda quieto.
    3. El echidna se desplaza, pero sin mover las patas: parece que se desliza.
    4. Sumar más en `sumar a x`, por ejemplo `20` y `-20` en lugar de `10` y `-10`.
