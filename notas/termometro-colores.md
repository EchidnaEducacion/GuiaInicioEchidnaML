# Copia: 2.8 Termómetro de colores

Copia del proyecto 2.8 de la guía tal como estaba el 14/12/2026 (commit `ebc764a`), por si
se sustituye por el 2.8b Lámpara de ambiente. No forma parte de la guía ni se publica.

---

# 2.8 Termómetro de colores

![Imagen cabecera Termómetro de colores](images/Mezclamos_colores.png "Imagen cabecera Termómetro de colores"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a construir un **termómetro de colores**: el **LED RGB** de la placa cambiará de color automáticamente según la temperatura ambiente. Se encenderá en **azul** si hace frío, en **verde** si la temperatura es agradable y en **rojo** si hace calor.

### 1.1 Qué vamos a aprender

* A utilizar el **LED RGB** y a **mezclar** sus tres colores (rojo, verde y azul) para conseguir otros.
* A ajustar la **intensidad** de cada color con valores de 0 a 255.
* A usar el **sensor de temperatura** como entrada para controlar un actuador.
* A usar un condicional `si ... si no` **dentro de otro** para distinguir tres zonas de temperatura.

### 1.2 Qué vamos a usar

#### Componentes

* **LED RGB:** Componente que tiene dentro tres LED: uno **rojo** (R, *Red*), uno **verde** (G, *Green*) y uno **azul** (B, *Blue*). Al mezclar la luz de los tres podemos conseguir más de 16 millones de colores.
* **Sensor de temperatura:** Mide la temperatura del ambiente en grados Celsius (°C).

![LED RGB en EchidnaBlack2](images/Lupa_LEDRGB.png "LED RGB en EchidnaBlack2"){ .img-lupa }

#### Programación

Para controlar el LED RGB usamos el bloque `LED R G B`, en el que damos a cada color un valor entre **0** (apagado) y **255** (máxima intensidad). Por ejemplo, para conseguir el **naranja Echidna** mezclamos mucho rojo (254), algo de verde (109) y casi nada de azul (4):

![Bloque LED RGB con el naranja Echidna](images/bloque-led-rgb-naranja.svg "Bloque LED RGB con el naranja Echidna"){ .img-bloque }

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que cambia el color del LED RGB según la temperatura.

![Bloques programación Termómetro de colores](images/programa-termometro-rgb.svg "Bloques programación Termómetro de colores")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    Revisamos continuamente la temperatura y encendemos el LED RGB de un color según la zona en la que esté: para el azul solo damos valor al canal B, para el verde solo al G y para el rojo solo al R.

    ```
    SI la temperatura es menor de 20 °C (zona fría):
        --> El LED RGB se ilumina en azul.

    SI NO:
        SI la temperatura es menor de 30 °C (entre 20 °C y 30 °C, zona agradable):
            --> El LED RGB se ilumina en verde.

        SI NO (30 °C o más, zona caliente):
            --> El LED RGB se ilumina en rojo.
    ```

    El segundo `si ... si no` solo se comprueba cuando la temperatura no es menor de 20 °C. Así, con dos condicionales, distinguimos tres zonas.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **El echidna avisa:** Haz que el echidna del escenario diga "¡Qué frío!", "¡Qué bien se está!" o "¡Qué calor!" según el color que se encienda.
2. **Tu paleta de colores:** Prueba a mezclar colores en el bloque `LED R G B` y descubre qué valores necesitas para conseguir **amarillo**, **morado**, **blanco** o tu color favorito. Después úsalos para añadir una zona **muy fría** (menos de 10 °C) y otra **muy caliente** (más de 35 °C).
3. **Color gradual:** En lugar de tres zonas, haz que el LED RGB pase **poco a poco** del azul (frío) al rojo (calor), con un color distinto para cada grado.

    ??? pista "Ver pista"

        El rojo sube con la temperatura y el azul baja. Por ejemplo, pon en el rojo `(temperatura − 10) × 10` y en el azul, `255 −` ese valor: a 10 °C se ve azul, a 22 °C morado y a 35 °C rojo. Guarda el valor del rojo en una variable para no repetir la operación.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio con el **LED RGB**.

??? ideas "Ver ideas"

    * **Lámpara de noche:** cuando se hace de noche, el LED RGB se enciende en un color suave. Con los pulsadores SR y SL puedes elegir otro color.
    * **¿Sube o baja?:** el LED RGB indica hacia dónde va la temperatura: rojo si sube, azul si baja y verde si se mantiene. Guarda la lectura anterior en una variable y compárala con la nueva cada pocos segundos. Para probarlo, calienta el sensor con el dedo.
    * **Mezclador de colores:** elige un sensor para cada color del LED RGB (rojo, verde y azul) y mira cómo cambia la mezcla. **Pista:** escala el valor de cada sensor al rango 0–255, como en «Color gradual» (la luz, por ejemplo, va de 0 a 1023).
    * **Todos los colores:** el LED RGB puede mostrar más de 16 millones de colores (256 × 256 × 256). Haz un programa que los recorra todos, cambiando poco a poco el rojo, el verde y el azul. **Pista:** empieza con un solo color: crea una variable `R`, dale el valor `0` y, dentro de un `repetir 255`, súmale `1` y ponla en el rojo de `LED R G B`. Para recorrer los demás colores, mete un `repetir` dentro de otro. En este ejemplo del manual, tres `repetir` anidados van cambiando las variables `R`, `G` y `B`, y un segundo programa las pone en el LED RGB:

        ![Bloques programación recorrer todos los colores](images/programa-rgb-anidado.svg "Bloques programación recorrer todos los colores")

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Qué valores pondrías en `LED R G B` para encender el LED en **rojo**?
2. ¿De qué color se enciende con **22 °C**? ¿Y con **30 °C**?
3. ¿Por qué hay un `si ... si no` dentro de otro?
4. ¿Qué pasa si pones los tres colores a `255`? ¿Y a `0`?

!!! comprueba "Compruébalo"

    Prueba los valores en el bloque `LED R G B` y mira el color. Para la 2, sigue el programa paso a paso con cada temperatura.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Encender el LED RGB de un color según la temperatura.
* Que el echidna diga si hace frío o calor (Mejóralo 1).
* Crear colores nuevos y añadir más zonas (Mejóralo 2).
* Hacer que el color cambie poco a poco con la temperatura (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé poner los valores de `LED R G B` para conseguir rojo, blanco o apagado.
* Sé ajustar la intensidad de un color con valores entre 0 y 255.
* Sé decir de qué color se enciende el LED con una temperatura dada.
* Sé explicar por qué hace falta un `si ... si no` dentro de otro para tres zonas.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. R = 255, G = 0, B = 0.
    2. Con 22 °C, verde. Con 30 °C, rojo: 30 no es menor de 30.
    3. Porque hay tres zonas y un `si ... si no` solo distingue dos.
    4. Con los tres a 255, blanco; con los tres a 0, apagado.
