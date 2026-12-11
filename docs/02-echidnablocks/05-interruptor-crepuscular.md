# 2.5 Interruptor crepuscular

![Imagen cabecera Interruptor crepuscular](../assets/images/Interruptor_crepuscular.png "Imagen cabecera Interruptor crepuscular"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a programar un sistema automático similar al de las farolas de la calle: el **LED verde** se encenderá automáticamente cuando la luz ambiental baje (de noche) y se apagará cuando haya suficiente luz (de día).

### 1.1 Qué vamos a aprender

* A programar un **sistema automático** que reaccione al entorno.
* A utilizar el **sensor de luz (LDR)** para medir la iluminación ambiental.
* A usar un **operador de comparación** (`<`) para que el condicional `si ... si no` decida a partir de la lectura de un sensor.
* A trabajar con **umbrales numéricos** para definir estados (día/noche).

### 1.2 Qué vamos a usar

#### Componentes

* **Sensor de luz (LDR):** Mide la cantidad de luz que recibe. Cuanto más oscuro esté el entorno, menor será el valor registrado.
* **LED verde:** Funcionará como nuestra luz automática.

![Sensor de luz (LDR) en EchidnaBlack2](../assets/images/Lupa_LDR.png "Sensor de luz (LDR) en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el sensor de luz usamos el bloque `leer sensor luz`:

![Bloque leer sensor luz](../assets/images/bloque-sensor-luz.svg "Bloque leer sensor luz"){ .img-bloque }

Nos da valores entre **0** (no hay luz) y **1023** (mucha luz). Si marcas la casilla que hay junto al bloque, verás en el escenario el valor que mide en cada momento.

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que enciende el LED verde cuando hay poca luz.

![Bloques programación interruptor crepuscular](../assets/images/programa-sensor-luz.svg "Bloques programación interruptor crepuscular")

El valor 200 actúa como el **umbral** que define cuándo debe encenderse o apagarse la luz.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    Revisamos continuamente el valor del sensor de luz: si es menor que un cierto umbral, encendemos el LED; en caso contrario, lo apagamos.

    ```
    SI el sensor de luz registra valores menores de 200:
        --> Se enciende el LED verde.

    SI NO (si registra valores mayores o iguales a 200):
        --> Se apaga el LED verde.
    ```

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Calibra tu aula:** Averigua qué valor lee el sensor de luz en tu mesa y ajusta el umbral exacto para que la luz se encienda solo cuando tapes el sensor con la mano. Para ver en pantalla el valor del sensor de luz, marca la casilla que hay junto al bloque `leer sensor luz`.
2. **Fondo de día y noche:** Añade dos fondos al escenario de EchidnaML (uno soleado y otro nocturno). Haz que el fondo cambie en la pantalla al mismo tiempo que se enciende o apaga el LED en la placa.
3. **Luz blanca:** Sustituye el LED verde por el **LED RGB** para que ilumine más: cuando haya oscuridad, se encenderá en color **blanco**, y cuando haya mucha luz, se apagará.

    ??? pista "Ver pista"

        Con el bloque `LED R G B`, el blanco se consigue poniendo los tres colores a `255`, y para apagarlo los ponemos a `0`.

### 2.3 Crea

Ahora te toca a ti: crea un sistema automático propio que reaccione a la luz, con el sensor de luz y un umbral.

??? ideas "Ver ideas"

    * **Alarma de cajón:** si alguien abre el cajón y entra luz, suena el zumbador.
    * **Medidor de luz:** los LED muestran cuánta luz hay; a oscuras, todos apagados, y cuanta más luz, más LED encendidos, hasta los tres con mucha luz.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Qué valor da el sensor con **mucha luz**? ¿Y a **oscuras**?
2. ¿Qué pasa si subimos el umbral a `800`?
3. ¿Qué ocurre si cambiamos `<` por `>`?
4. ¿Qué es un **umbral**?

!!! comprueba "Compruébalo"

    Tapa y destapa el sensor de luz mirando su valor en EchidnaML, y haz cada cambio en el programa para ver qué hace el LED. Para la 4, busca en tu programa el número que separa el día de la noche.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Encender el LED automáticamente cuando hay poca luz.
* Ajustar el umbral a la luz de mi aula (Mejóralo 1).
* Cambiar el fondo del escenario entre día y noche (Mejóralo 2).
* Encender el LED RGB en blanco (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé explicar por qué el LED se enciende solo, sin tocar la placa.
* Sé decir qué valores da el sensor de luz con mucha luz y a oscuras.
* Sé explicar qué pasa si cambio `<` por `>` en la condición.
* Sé ajustar el umbral para que el LED se encienda con la oscuridad que yo quiera.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Con mucha luz, valores cercanos a 1023; a oscuras, cercanos a 0.
    2. El LED se enciende con muy poca oscuridad: en un aula normal puede estar casi siempre encendido.
    3. Funciona al revés: el LED se enciende de día y se apaga de noche.
    4. El valor que marca el cambio de un estado a otro; aquí, entre día y noche.
