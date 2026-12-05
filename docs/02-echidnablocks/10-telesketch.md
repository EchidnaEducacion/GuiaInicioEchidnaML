# 2.10 Telesketch

![Imagen cabecera Telesketch](../assets/images/Telesketch.png "Imagen cabecera Telesketch"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a convertir la pantalla de EchidnaML en un **Telesketch**, la pizarra mágica que dibuja líneas con dos ruedas. En nuestro caso usaremos el **joystick** de la placa: al mover la palanca hacia un lado, el **lápiz** dibujará una línea en el escenario en esa misma dirección.

### 1.1 Qué vamos a aprender

* A utilizar el **joystick** y sus dos ejes: horizontal (**X**) y vertical (**Y**).
* A leer **valores analógicos** entre 0 y 1023.
* A usar la extensión **Lápiz** de EchidnaML para dibujar en el escenario.
* A combinar varios condicionales `si` con **umbrales** (`>` y `<`) para detectar hacia dónde movemos la palanca.
* A mover un objeto por el escenario usando **direcciones** y **coordenadas**.

### 1.2 Qué vamos a usar

#### Componentes

* **Joystick:** Palanca que se mueve en varias direcciones. Por dentro tiene dos potenciómetros, uno para cada eje, que indican hacia dónde y cuánto la has desplazado. Además, al presionar la palanca hacia abajo funciona como un pulsador, que en EchidnaBlack2 es el mismo que el pulsador **SR**.

![Joystick en EchidnaBlack2](../assets/images/Lupa_Joystick.png "Joystick en EchidnaBlack2"){ .img-lupa }

#### Programación

Para leer el joystick usamos el bloque `leer joystick`, en el que puedes elegir el eje **x** o el eje **y**:

![Bloque leer joystick](../assets/images/Bloque_joystick.png "Bloque leer joystick"){ .img-bloque }

<div class="img-text-row" markdown="1">
![Valores del joystick](../assets/images/valores_joystick.png "Valores del joystick"){ width="300" }

En **reposo**, el joystick da valores alrededor de **512** en los dos ejes. En el **eje X** da **0** si mueves la palanca a la izquierda y **1023** si la mueves a la derecha. En el **eje Y** da **0** si la mueves hacia abajo y **1023** si la mueves hacia arriba.
</div>

## 2. Programamos

### 2.1 Replica el ejemplo

**Añade la extensión Lápiz:** pulsa el botón de extensiones, en la esquina inferior izquierda de EchidnaML, y elige **Lápiz**. Así tendrás los bloques para dibujar en el escenario.

**Configuración inicial:** al hacer clic en la bandera verde preparamos el lápiz para que:

* Borre todo lo que haya dibujado en el escenario.
* Se coloque en el centro del escenario, el punto (0, 0).
* Fije el color y el grosor con el que va a pintar.
* Baje el lápiz, para que dibuje al moverse.

**Control con el joystick:** construye este programa, que mueve el lápiz con la palanca del joystick.

<div class="img-row" markdown="1">
![Configuración inicial del lápiz](../assets/images/Ejemplo_joystick_configuracion_inicial.png "Configuración inicial del lápiz"){ width="260" }

![Bloques programación Telesketch](../assets/images/Ejemplo_Pintamos.png "Bloques programación Telesketch"){ width="300" }
</div>

Con la palanca en reposo, el joystick da valores alrededor de 512. Los valores 900 y 100 actúan como umbrales.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    Revisamos continuamente los dos ejes del joystick. Si la palanca está desplazada hacia un lado, el objeto apunta en esa dirección y avanza 20 pasos, dibujando una línea.

    ```
    SI el eje x es mayor de 900 (palanca a la derecha):
        --> Apunta en dirección 90 y avanza 20 pasos.

    SI el eje x es menor de 100 (palanca a la izquierda):
        --> Apunta en dirección -90 y avanza 20 pasos.

    SI el eje y es mayor de 900 (palanca hacia arriba):
        --> Apunta en dirección 0 y avanza 20 pasos.

    SI el eje y es menor de 100 (palanca hacia abajo):
        --> Apunta en dirección 180 y avanza 20 pasos.
    ```

    Mientras la palanca está en reposo no se cumple ninguna condición y el lápiz no se mueve. El bloque `esperar 0.3 segundos` evita que el lápiz se mueva demasiado rápido.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Borra la pizarra:** Como en un Telesketch de verdad, haz que al presionar el joystick (pulsador **SR**) se borre el dibujo y el lápiz vuelva al centro del escenario.
2. **Cambia de color:** Usa el pulsador **SL** para cambiar el color del lápiz cada vez que lo pulses, y enciende el **LED RGB** del mismo color para saber con cuál estás pintando.
3. **Controla la velocidad:** Haz que el lápiz avance más o menos pasos según cuánto muevas la palanca del joystick.

    ??? pista "Ver pista"

        Usa los bloques `cambiar x en` y `cambiar y en` con el valor de cada eje menos 512 (para que en reposo valga 0) y divídelo, por ejemplo, entre 50.

## 3. Evaluación

### 3.1 Comprueba lo que sabes

1. ¿Qué valores da el joystick en **reposo**?
2. ¿Qué valor da el eje **x** con la palanca a la **izquierda**?
3. ¿Por qué usamos los umbrales **900** y **100**, y no 512?
4. ¿Qué pasa si quitamos el bloque `bajar lápiz`?

!!! comprueba "Compruébalo"

    Mueve la palanca mirando los valores de x e y en EchidnaML, y quita `bajar lápiz` para ver qué pasa.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Dibujar en el escenario moviendo el joystick.
* Borrar el dibujo presionando el joystick (Mejóralo 1).
* Cambiar el color del lápiz y del LED RGB con SL (Mejóralo 2).
* Controlar la velocidad con la palanca (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé decir qué eje cambia al mover la palanca a izquierda y derecha, y cuál arriba y abajo.
* Sé decir qué valores da el joystick en reposo y en los extremos.
* Sé explicar qué hace el bloque `bajar lápiz` y qué pasa si lo quito.
* Sé explicar por qué usamos los umbrales 900 y 100, y no 512.
* Sé mover el objeto en las cuatro direcciones con la palanca.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Alrededor de 512 en los dos ejes.
    2. Un valor cercano a 0.
    3. Porque en reposo el valor no es exactamente 512 y varía un poco: con margen, el lápiz solo se mueve cuando desplazamos la palanca.
    4. El objeto se mueve, pero no dibuja.
