# 3.3 Mando de inclinación

![Modelo de números](../assets/images/MODELO_Numeros.png "Modelo de números")

## 1. Qué vamos a hacer

Vamos a convertir la placa EchidnaBlack2 en un **mando**: al inclinarla hacia la **derecha** o hacia la **izquierda** y pulsar **SL**, el echidna se desplazará por el escenario en esa dirección.

Para saber hacia dónde inclinamos la placa, crearemos con **LearningML** un **modelo de números**: le enseñaremos los valores que da el **acelerómetro** en cada posición, y él aprenderá a reconocerlas.

### 1.1 Qué vamos a aprender

* A crear un **modelo de machine learning** que clasifica **números**.
* A recoger **datos** de un sensor para entrenar un modelo.
* A introducir ejemplos con **varias columnas** (en nuestro caso, los ejes X e Y del acelerómetro).
* A usar el modelo en EchidnaBlocks para controlar un personaje.

### 1.2 Qué vamos a usar

#### Componentes

Usaremos el **acelerómetro** de la placa, que mide su inclinación, y el pulsador **SL**.

![Acelerómetro en EchidnaBlack2](../assets/images/Lupa_Acelerometro.png "Acelerómetro en EchidnaBlack2"){ .img-lupa }

#### Programación

Para usar el modelo en nuestro programa usamos el bloque `clasificar números`:

![Bloque clasificar números](../assets/images/bloque-clasificar-numeros.svg "Bloque clasificar números"){ .img-bloque }

Le damos un **conjunto de números separados por comas** y nos devuelve la **clase** más probable; en nuestro caso, **Derecha** o **Izquierda**.

## 2. Entrenamos el modelo

Abrimos LearningML y elegimos trabajar con datos de tipo **números**.

![Elegir modelo de números](../assets/images/Datos_numeros.png "Elegir modelo de números")

### 2.1 Entrenar: clases y ejemplos

Primero elegimos el **número de columnas** de cada ejemplo. Elegimos **2**, porque cada ejemplo tendrá los valores del acelerómetro en los ejes **X** e **Y**.

Creamos dos **clases**, **Derecha** e **Izquierda**, y añadimos a cada una ejemplos. Cada ejemplo es una pareja de números separados por una **coma**: primero el eje X y después el eje Y.

![Clases Izquierda y Derecha](../assets/images/Clases_numeros.png "Clases Izquierda y Derecha"){ width="500" }

Para conseguir los ejemplos, inclina la placa y anota los valores del acelerómetro. Puedes verlos en el escenario marcando la casilla que hay junto al bloque `leer acelerómetro`. Al inclinar hacia la izquierda, el eje X da valores **negativos** (hasta -1), y hacia la derecha, **positivos** (hasta 1). Recoge ejemplos con inclinaciones **suaves** y **fuertes**.

### 2.2 Aprender

Pulsamos el botón **Aprender a reconocer números**. El algoritmo analiza los ejemplos y construye un modelo capaz de clasificar números nuevos.

![Aprender a reconocer números](../assets/images/Aprender_numeros.png "Aprender a reconocer números"){ width="300" }

### 2.3 Probar

Escribimos parejas de números **nuevas**, parecidas a los ejemplos pero distintas, y comprobamos en qué clase las coloca el modelo y con qué **confianza**.

![Probar el modelo de números](../assets/images/Probar_numeros.png "Probar el modelo de números"){ width="400" }

En el ejemplo, el modelo clasifica `0.3,0.05` como **Derecha** con un 82,08 % de confianza.

Si el modelo se equivoca, volvemos a **2.1 Entrenar**: añadimos más ejemplos o revisamos los que tenemos y aprendemos de nuevo.

## 3. Programamos

### 3.1 Replica el ejemplo

Cuando el modelo funcione bien, abrimos **EchidnaBlocks** y construimos el programa, que tiene dos scripts.

El primero lee continuamente el **acelerómetro** y guarda los ejes X e Y en las variables `acelX` y `acelY`. También guarda en `Confianza` y `Sentido` la confianza y la clase que da el modelo, para verlas en el escenario mientras inclinamos la placa:

![Lectura del acelerómetro](../assets/images/programa-modelo-numeros-1.svg "Lectura del acelerómetro")

El segundo mueve el echidna según la clase:

![Bloques programación Mando de inclinación](../assets/images/programa-modelo-numeros-2.svg "Bloques programación Mando de inclinación")

El modelo clasifica los dos valores del acelerómetro a la vez: el bloque `unir` los junta separados por una coma.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    El programa revisa continuamente el pulsador **SL**. Cuando lo pulsamos, une los valores `acelX` y `acelY` del acelerómetro con una coma (bloque `unir`) y se los da al modelo para que los clasifique. Antes de mover el echidna, comprueba la **confianza**:

    ```
    SI está pulsado SL:
        SI la confianza es mayor de 70:
            SI la clase es "Derecha":
                --> El echidna se desplaza 20 pasos a la derecha (sumar a x 20).
            SI la clase es "Izquierda":
                --> El echidna se desplaza 20 pasos a la izquierda (sumar a x -20).
        --> Espera 0.5 segundos.
    ```

### 3.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Pasos de gigante:** Cambia los 20 pasos y el tiempo de espera para que el echidna se mueva más rápido o más despacio.
2. **Placa quieta:** Añade la clase **Quieta** con ejemplos de la placa en horizontal, para que el echidna no se mueva cuando no la inclinas.
3. **Cuatro direcciones:** Añade las clases **Adelante** y **Atrás** (inclinando la placa en el eje Y) para que el echidna también se mueva hacia arriba y hacia abajo.

### 3.3 Crea

Ahora te toca a ti: crea un proyecto propio con un **modelo de números** entrenado por ti con los datos de los **sensores** de la placa.

??? ideas "Ver ideas"

    * **¿Cómo está la placa?:** un modelo con **tres columnas** (los ejes x, y y z del acelerómetro) distingue si la placa está **boca arriba**, **boca abajo** o **de canto**, y el echidna lo dice. ¿Y si lo conviertes en un **dado**, en el que cada posición es una cara?
    * **Termómetro inteligente:** las clases **Frío**, **Agradable** y **Calor**, aprendidas a partir de la temperatura, encienden el LED RGB de un color. Compáralo con la idea «Termómetro de colores» del 2.8, hecha con `si`: ¿quién decide dónde está el límite?

## 4. Reflexionamos

### 4.1 Comprueba lo que sabes

1. ¿Por qué el modelo tiene **2 columnas**?
2. ¿Qué valores da el eje X al inclinar la placa a la **izquierda**? ¿Y a la **derecha**?
3. Inclinas la placa a la **derecha** y mantienes pulsado **SL** durante **2&nbsp;segundos**. ¿Cuántos pasos se mueve el echidna?
4. ¿Qué diferencia hay con **2.11 Movemos el echidna**, que también usa el acelerómetro?

!!! comprueba "Compruébalo"

    Las respuestas están en el propio proyecto, en «2. Entrenamos el modelo» y «Cómo funciona». Pruébalo también: inclina la placa mirando los valores de los ejes en EchidnaML. Para la 3, marca la casilla de `posición en x`, mantén SL pulsado 2 segundos y mira cuánto cambia.

### 4.2 He conseguido

<div class="logros" markdown="1">

* Entrenar un modelo con datos del acelerómetro.
* Mover el echidna inclinando la placa y pulsando SL.
* Cambiar la velocidad del echidna (Mejóralo 1).
* Que el echidna no se mueva con la placa quieta (Mejóralo 2).
* Mover el echidna en cuatro direcciones (Mejóralo 3).

</div>

### 4.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé entrenar un modelo que reconoce hacia dónde inclino la placa.
* Sé recoger ejemplos del acelerómetro para cada clase.
* Sé explicar por qué cada ejemplo tiene dos columnas y cómo las junta el bloque `unir`.
* Sé explicar en qué se diferencia este mando del programa de 2.11, que usa umbrales.

</div>

??? respuestas "Ver respuestas de 4.1"

    1. Porque cada ejemplo tiene dos números: el eje X y el eje Y.
    2. Negativos (hasta -1) a la izquierda y positivos (hasta 1) a la derecha.
    3. Unos 80 pasos a la derecha: mientras SL sigue pulsado, el programa clasifica y suma 20 a x cada 0,5 segundos, unas 4 veces en 2 segundos.
    4. En 2.11 la dirección se decide con umbrales que pone quien programa (0,5 y -0,5); aquí la aprende el modelo a partir de ejemplos.
