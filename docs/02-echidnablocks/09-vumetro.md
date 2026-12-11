# 2.9 Vúmetro

![Imagen cabecera Vúmetro](../assets/images/Vumetro.png "Imagen cabecera Vúmetro"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a construir un **vúmetro** o **semáforo de ruido**, que muestra con los LED de la placa cuánto ruido hay a nuestro alrededor. Con silencio se encenderá solo el **LED verde**; si el ruido aumenta, se encenderá también el **naranja**; y si hay mucho ruido, se encenderán los **tres LED**.

### 1.1 Qué vamos a aprender

* A utilizar el **micrófono** para medir la **intensidad del sonido**.
* A usar un condicional `si ... si no` **dentro de otro** para distinguir tres niveles.
* A trabajar con **umbrales numéricos** para definir estados (silencio, ruido moderado y mucho ruido).
* A entender por qué algunas señales, como el sonido, **cambian constantemente**.

### 1.2 Qué vamos a usar

#### Componentes

* **Micrófono:** Convierte las vibraciones del sonido en una señal eléctrica. Da valores bajos con silencio y valores más altos cuanto más intenso es el sonido, entre 0 y 1023.
* **LED verde, naranja y rojo:** Nos indicarán el nivel de ruido.

![Micrófono en EchidnaBlack2](../assets/images/Lupa_Microfono.png "Micrófono en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el micrófono usamos el bloque `leer micrófono`:

![Bloque leer micrófono](../assets/images/bloque-microfono.svg "Bloque leer micrófono"){ .img-bloque }

Si marcas la casilla que hay junto al bloque, verás en el escenario el valor que mide en cada momento.

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que enciende más o menos LED según el ruido que haya.

![Bloques programación Vúmetro](../assets/images/programa-vumetro.svg "Bloques programación Vúmetro")

Es probable que veas que los LED **parpadean** aunque el ruido sea constante. Esto ocurre porque la señal del sonido cambia muy deprisa: el micrófono capta las vibraciones de la onda sonora y cada lectura da un valor distinto. En la primera propuesta de Mejóralo aprenderás a solucionarlo.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    Revisamos continuamente el valor del micrófono y, según el nivel de ruido, encendemos o apagamos cada uno de los tres LED.

    ```
    SI el micrófono registra valores menores de 20 (silencio):
        --> Se enciende el LED verde y se apagan el naranja y el rojo.

    SI NO:
        SI registra valores menores de 50 (entre 20 y 50, ruido moderado):
            --> Se encienden los LED verde y naranja y se apaga el rojo.

        SI NO (50 o más, mucho ruido):
            --> Se encienden los tres LED.
    ```

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Una lectura más estable:** Para que los LED no parpadeen, en lugar de usar cada lectura del micrófono calcula la **media** de varias (por ejemplo, de 10) y usa esa media en los condicionales.

    ??? pista "Ver pista"

        Necesitas una variable que vaya sumando las lecturas (`suma`) y otra que las cuente (`numeroDatos`); la media es `suma / numeroDatos`.

    ??? ayuda "Ver ayuda"

        Puedes encontrar la programación en **Archivo → Ejemplos → Vumetro_media_sonido**.

2. **Calibra tu aula:** Observa qué valores mide el micrófono con silencio, hablando en voz baja y dando una palmada, y ajusta los umbrales (20 y 50) para que el vúmetro funcione bien en tu clase.
3. **Vúmetro virtual en pantalla:** Diseña un vúmetro en la pantalla: crea un objeto en EchidnaML con cuatro disfraces (sin barras, una, dos y tres barras) y haz que cambie de disfraz al mismo tiempo que se encienden los LED de la placa.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio que use el **micrófono** y uno o varios **umbrales** para mostrar el ruido o avisar de él.

??? ideas "Ver ideas"

    * **Biblioteca silenciosa:** si hay demasiado ruido, suena el zumbador y el echidna dice «¡Silencio!».
    * **Interruptor de palmada:** una palmada enciende el LED y otra lo apaga. Usa una variable que recuerde si está encendido o apagado.
    * **Juego del silencio:** el echidna cuenta los segundos que la clase aguanta en silencio. Si alguien hace ruido, suena el zumbador, el echidna dice cuántos segundos habéis aguantado y la cuenta vuelve a 0.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Qué LED se encienden si el micrófono da **35**? ¿Y **50**?
2. ¿Por qué los LED **parpadean** aunque el ruido sea constante?
3. ¿Cómo se calcula la **media** de 10 lecturas?
4. ¿Qué pasa si subimos los umbrales a `200` y `500`?

!!! comprueba "Compruébalo"

    Haz ruido cerca de la placa mirando el valor del micrófono en EchidnaML y los LED. Para la 1, sigue el programa paso a paso con cada valor.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Que los LED muestren el nivel de ruido.
* Que los LED no parpadeen usando la media (Mejóralo 1).
* Ajustar los umbrales al ruido de mi aula (Mejóralo 2).
* Mostrar el vúmetro también en la pantalla (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé leer la intensidad del sonido con el micrófono y explicar cómo se calcula la media de varias lecturas.
* Sé decir qué LED se encienden con un valor dado del micrófono.
* Sé cambiar los umbrales para que el vúmetro sea más o menos sensible.
* Sé explicar por qué los LED parpadean aunque el ruido sea constante.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Con 35, verde y naranja. Con 50, los tres: 50 no es menor de 50.
    2. Porque el sonido es una onda que cambia muy deprisa y cada lectura cae en un punto distinto.
    3. Sumando las 10 lecturas y dividiendo el resultado entre 10.
    4. Hace falta mucho más ruido para que se encienda el naranja o el rojo; con ruido normal solo estará el verde.
