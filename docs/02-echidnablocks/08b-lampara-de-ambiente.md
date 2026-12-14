# 2.8b Lámpara de ambiente

![Imagen cabecera Lámpara de ambiente](../assets/images/Mezclamos_colores.png "Imagen cabecera Lámpara de ambiente"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a construir una **lámpara de ambiente**: el **LED RGB** de la placa cambiará de color **poco a poco**, como las tiras LED que se ponen en las habitaciones.

Y vamos a entender cómo se forman los colores en una pantalla: cada **píxel** mezcla luz **roja**, **verde** y **azul**, como el LED RGB.

### 1.1 Qué vamos a aprender

* A utilizar el **LED RGB** y a **mezclar** sus tres colores (rojo, verde y azul).
* A controlar la **intensidad** de un LED mediante un valor entre **0** y **255**.
* A usar el bloque **`repetir`** para hacer algo un número de veces.
* A usar una **variable** que cambia en cada vuelta.
* A organizar el programa en **dos hilos** que funcionan a la vez: uno **calcula** (cambia la variable) y otro **muestra** (la pone en el LED RGB).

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

    Un programa **calcula**: cambia la variable `R`, que guarda cuánto rojo tiene el LED. El otro **muestra**: pone `R` en el rojo del LED RGB. En las mejoras solo cambiarás el que calcula.

    ```
    Programa que calcula:
        R vale 0.
        REPITE 255 veces:
            --> Suma 1 a R.
            --> Espera 0.05 segundos.

    Programa que muestra:
        REPITE por siempre:
            --> Pon R en el rojo del LED RGB (verde y azul a 0).
    ```

    En cada vuelta del `repetir`, el rojo sube un poco, hasta 255, su máxima intensidad. Después se queda encendido.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Desvanecimiento:** Haz que el rojo, después de subir, **baje** poco a poco hasta apagarse.

    ??? pista "Ver pista"

        Debajo del `repetir` que sube el rojo, añade otro `repetir 255` con `sumar a R -1`: así resta 1 en cada vuelta.

2. **La luz respira:** Haz que el rojo suba y baje **sin parar**.

3. **Tres colores:** Haz lo mismo con el **verde** y el **azul**, con un programa para cada color: tres programas que calculan a la vez (`R`, `G` y `B`).

    ??? pista "Ver pista"

        Duplica el programa del rojo y cambia la variable a `G` o `B`. En el programa que muestra, pon las tres variables en el bloque `LED R G B`.

4. **Cambia los tiempos:** Haz que cada color cambie a su ritmo. Con tiempos distintos en cada color, la mezcla cambia todo el rato: es la lámpara de ambiente.

    ??? pista "Ver pista"

        Para que un color vaya más despacio, aumenta su `esperar`. Para que vaya más deprisa, acórtalo o da pasos más grandes: por ejemplo, `sumar a R 5` y `repetir 51`, para llegar igual a 255.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio con el **LED RGB**.

??? ideas "Ver ideas"

    * **Panel de control:** crea en la pantalla un panel con botones de colores, un objeto para cada botón. Al hacer clic en un botón, el LED RGB se enciende de ese color; añade otro botón para apagarlo. **Pista:** cada botón empieza con el bloque `al hacer clic en este objeto`.
    * **Lámpara de noche:** cuando se hace de noche, el LED RGB se enciende en un color suave. Con los pulsadores SR y SL puedes elegir otro color.
    * **Termómetro de colores:** el LED RGB se enciende en **azul** si hace frío, en **verde** si la temperatura es agradable y en **rojo** si hace calor.
    * **Mezclador de colores:** elige un sensor para cada color del LED RGB (rojo, verde y azul) y mira cómo cambia la mezcla. **Pista:** pasa el valor de cada sensor al rango 0–255; la luz, por ejemplo, va de 0 a 1023, así que divídela entre 4.
    * **Todos los colores:** el LED RGB puede mostrar más de 16 millones de colores (256 × 256 × 256). Haz un programa que los recorra todos, cambiando poco a poco el rojo, el verde y el azul. Recorrerlos todos tarda muchísimo: no esperes a verlos todos. En este ejemplo del manual, tres `repetir`, uno dentro de otro, van cambiando las variables `R`, `G` y `B`, y un segundo programa las pone en el LED RGB:

        ![Bloques programación recorrer todos los colores](../assets/images/programa-rgb-anidado.svg "Bloques programación recorrer todos los colores")

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Cuántas vueltas da el `repetir`? ¿Qué valor tiene la variable `R` al terminar?
2. ¿Cuánto tiempo tarda en ejecutarse el programa que calcula?
3. ¿Qué pasaría si quitamos el segundo programa?
4. ¿Cómo se forma el **amarillo** en un píxel de la pantalla?

!!! comprueba "Compruébalo"

    Marca la casilla de la variable `R` para ver su valor en el escenario y mira el LED. Para la 2, cronometra cuánto tarda el rojo en llegar a 255. Quita el segundo programa y pon `255` en el rojo y en el verde del bloque `LED R G B`.

### 3.2 He conseguido

<div class="logros" markdown="1">

| He conseguido | Hecha | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| Encender el LED RGB en rojo poco a poco. | | | |
| Apagarlo poco a poco (Mejóralo 1). | | | |
| Hacer que la luz respire sin parar (Mejóralo 2). | | | |
| Mezclar los tres colores con un programa para cada uno (Mejóralo 3). | | | |
| Cambiar el ritmo de cada color (Mejóralo 4). | | | |

</div>

*Con ayuda: has abierto la pista de la guía o te ha ayudado el docente.*

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

| Qué he aprendido | Sé explicarlo / hacerlo | Con ayuda | Todavía no |
|---|:-:|:-:|:-:|
| A poner los valores de `LED R G B` para conseguir un color y explicar cómo se forma en un píxel. | | | |
| A decir qué valor hay que dar a un color para apagarlo o para encenderlo con su máxima intensidad. | | | |
| A decir cuántas vueltas da un `repetir`. | | | |
| A decir qué valor tiene una variable que cambia en cada vuelta. | | | |
| A explicar qué hace el programa que calcula y qué hace el que muestra. | | | |

</div>

??? respuestas "Ver respuestas de 3.1"

    1. 255 vueltas. `R` vale 255: empieza en 0 y suma 1 en cada vuelta.
    2. Unos 13 segundos: 255 vueltas × 0,05 segundos = 12,75 segundos.
    3. `R` sigue cambiando, pero el LED no se enciende: ningún programa pone `R` en el LED RGB.
    4. Mezclando luz roja y verde, sin azul: R = 255, G = 255, B = 0.
