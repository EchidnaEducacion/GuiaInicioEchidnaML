# 2.8b Lámpara de ambiente

![Imagen cabecera Lámpara de ambiente](../assets/images/Mezclamos_colores.png "Imagen cabecera Lámpara de ambiente"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a construir una **lámpara de ambiente**: el **LED RGB** de la placa cambiará de color **poco a poco**, como las tiras LED que se ponen en las habitaciones.

Y vamos a entender cómo se forman los colores en una pantalla: cada **píxel** mezcla luz **roja**, **verde** y **azul**, como el LED RGB.

### 1.1 Qué vamos a aprender

* A utilizar el **LED RGB** y a **mezclar** sus tres colores (rojo, verde y azul) con valores de 0 a 255.
* A usar el bloque **`repetir`** para hacer algo un número de veces.
* A usar una **variable** que cambia en cada vuelta.
* A hacer un programa con **dos hilos** en paralelo: dos programas que funcionan a la vez.

### 1.2 Qué vamos a usar

#### Componentes

* **LED RGB:** Componente que tiene dentro tres LED: uno **rojo** (R, *Red*), uno **verde** (G, *Green*) y uno **azul** (B, *Blue*). Al mezclar la luz de los tres podemos conseguir más de 16 millones de colores.

![LED RGB en EchidnaBlack2](../assets/images/Lupa_LEDRGB.png "LED RGB en EchidnaBlack2"){ .img-lupa }

#### Programación

Para controlar el LED RGB usamos el bloque `LED R G B`, en el que damos a cada color un valor entre **0** (apagado) y **255** (máxima intensidad). Por ejemplo, para conseguir el **naranja Echidna** mezclamos mucho rojo (254), algo de verde (109) y casi nada de azul (4):

![Bloque LED RGB con el naranja Echidna](../assets/images/bloque-led-rgb-naranja.svg "Bloque LED RGB con el naranja Echidna"){ .img-bloque }

## 2. Programamos

### 2.1 Replica el ejemplo

Construye estos dos programas, que encienden el LED RGB en rojo poco a poco.

![Bloques programación Lámpara de ambiente](../assets/images/programa-lampara-ambiente.svg "Bloques programación Lámpara de ambiente")

Los dos programas empiezan a la vez al pulsar la bandera verde y funcionan al mismo tiempo.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    La variable `R` guarda cuánto rojo tiene el LED. El primer programa la cambia y el segundo la pone en el LED RGB.

    ```
    Primer programa:
        R vale 0.
        REPITE por siempre:
            REPITE 255 veces:
                --> Suma 1 a R.
            --> R vuelve a valer 0.

    Segundo programa:
        REPITE por siempre:
            --> Pon R en el rojo del LED RGB (verde y azul a 0).
    ```

    En cada vuelta del `repetir`, `R` vale 1 más: el rojo se enciende poco a poco hasta 255, su máxima intensidad. Después `R` vuelve a 0: el LED se apaga y el rojo vuelve a subir.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **La luz respira:** Haz que el rojo, después de subir, **baje** poco a poco hasta apagarse, en lugar de apagarse de golpe.

    ??? pista "Ver pista"

        Para que el rojo baje, quita el bloque que pone `R` a 0 y pon en su lugar otro `repetir 255` con `sumar a R -1`: así resta 1 en cada vuelta.

2. **Del rojo al amarillo:** Cuando el rojo llegue a 255, haz que se quede así y que empiece a subir el **verde**. El LED pasará de rojo a naranja y de naranja a amarillo.

    ??? pista "Ver pista"

        Crea otra variable, `G`, que empiece en `0`, y ponla en el verde del bloque `LED R G B`. Después del `repetir` del rojo, añade otro `repetir 255` que sume 1 a `G`.

3. **Lámpara arcoíris:** Sigue la rueda de colores cambiando **un solo color cada vez**: baja el rojo (del amarillo al verde), sube el azul (al cian), baja el verde (al azul), sube el rojo (al morado) y baja el azul (de vuelta al rojo).

    ??? pista "Ver pista"

        Necesitas tres variables, `R`, `G` y `B`, en el bloque `LED R G B`, y un `repetir 255` para cada paso de la rueda. En cada paso cambia un solo color: sube (`sumar a … 1`) o baja (`sumar a … -1`). Desde el rojo, son seis pasos: sube el verde, baja el rojo, sube el azul, baja el verde, sube el rojo y baja el azul.

4. **Todos los colores:** El LED RGB puede mostrar más de 16 millones de colores (256 × 256 × 256). Haz un programa que los recorra todos, cambiando poco a poco el rojo, el verde y el azul. Recorrerlos todos tarda muchísimo: no esperes a verlos todos.

    ??? ayuda "Ver ayuda"

        En este ejemplo del manual, tres `repetir`, uno dentro de otro, van cambiando las variables `R`, `G` y `B`, y un segundo programa las pone en el LED RGB:

        ![Bloques programación recorrer todos los colores](../assets/images/programa-rgb-anidado.svg "Bloques programación recorrer todos los colores")

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio con el **LED RGB**.

??? ideas "Ver ideas"

    * **Lámpara de noche:** cuando se hace de noche, el LED RGB se enciende en un color suave. Con los pulsadores SR y SL puedes elegir otro color.
    * **Termómetro de colores:** el LED RGB se enciende en **azul** si hace frío, en **verde** si la temperatura es agradable y en **rojo** si hace calor.
    * **Mezclador de colores:** elige un sensor para cada color del LED RGB (rojo, verde y azul) y mira cómo cambia la mezcla. **Pista:** pasa el valor de cada sensor al rango 0–255; la luz, por ejemplo, va de 0 a 1023, así que divídela entre 4.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Cuántas vueltas da el `repetir`?
2. ¿Qué valor tiene la variable `R` la primera vez que termina el `repetir`?
3. ¿Qué pasaría si quitamos el segundo programa?
4. ¿Cómo se forma el **amarillo** en un píxel de la pantalla?

!!! comprueba "Compruébalo"

    Marca la casilla de la variable `R` para ver su valor en el escenario y mira el LED. Quita el segundo programa y pon `255` en el rojo y en el verde del bloque `LED R G B`.

### 3.2 He conseguido

<div class="logros" markdown="1">

| He conseguido | Hecha | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| Encender el LED RGB en rojo poco a poco. | | | |
| Hacer que la luz respire (Mejóralo 1). | | | |
| Pasar del rojo al amarillo subiendo el verde (Mejóralo 2). | | | |
| Recorrer los colores del arcoíris (Mejóralo 3). | | | |
| Recorrer todos los colores (Mejóralo 4). | | | |

</div>

*Con ayuda: has abierto la pista de la guía o te ha ayudado el docente.*

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

| Qué he aprendido | Sé explicarlo / hacerlo | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| A poner los valores de `LED R G B` para conseguir un color y explicar cómo se forma en un píxel. | | | |
| A decir cuántas vueltas da un `repetir`. | | | |
| A decir qué valor tiene una variable que cambia en cada vuelta. | | | |
| A explicar qué hace cada uno de los dos programas que funcionan a la vez. | | | |

</div>

??? respuestas "Ver respuestas de 3.1"

    1. 255 vueltas.
    2. 255: empieza en 0 y suma 1 en cada vuelta.
    3. `R` sigue cambiando, pero el LED no se enciende: ningún programa pone `R` en el LED RGB.
    4. Mezclando luz roja y verde, sin azul: R = 255, G = 255, B = 0.
