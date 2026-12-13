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

![Bloque leer joystick](../assets/images/bloque-joystick.svg "Bloque leer joystick"){ .img-bloque }

<div class="img-text-row" markdown="1">
![Valores del joystick](../assets/images/valores_joystick.png "Valores del joystick"){ width="300" }

En **reposo**, el joystick da valores alrededor de **512** en los dos ejes. En el **eje X** da **0** si mueves la palanca a la izquierda y **1023** si la mueves a la derecha. En el **eje Y** da **0** si la mueves hacia abajo y **1023** si la mueves hacia arriba.
</div>

## 2. Programamos

### 2.1 Replica el ejemplo

**Añade la extensión Lápiz:** pulsa el botón de extensiones, en la esquina inferior izquierda de EchidnaML, y elige **Lápiz**. Así tendrás los bloques para dibujar en el escenario.

Construye este programa, que mueve el lápiz a izquierda y derecha con el eje **X** de la palanca del joystick.

![Bloques programación Telesketch con el eje X](../assets/images/programa-telesketch-guia-inicio.svg "Bloques programación Telesketch con el eje X")

Con la palanca en reposo, el joystick da valores alrededor de 512. Los valores 900 y 100 actúan como umbrales.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    Al hacer clic en la bandera verde bajamos el lápiz, para que dibuje al moverse. Después revisamos continuamente el eje X del joystick. Si la palanca está desplazada hacia un lado, el objeto apunta en esa dirección y avanza 20 pasos, dibujando una línea.

    ```
    SI el eje x es mayor de 900 (palanca a la derecha):
        --> Apunta en dirección 90 y avanza 20 pasos.

    SI el eje x es menor de 100 (palanca a la izquierda):
        --> Apunta en dirección -90 y avanza 20 pasos.
    ```

    Mientras la palanca está en reposo no se cumple ninguna condición y el lápiz no se mueve. El bloque `esperar 0.3 segundos` evita que el lápiz se mueva demasiado rápido.

### 2.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Completa el eje Y:** Completa el programa para que el lápiz también suba y baje con la palanca del joystick.

    ??? pista "Ver pista"

        Copia los dos `si` del eje X y cambia el eje a `y`. Hacia arriba, el lápiz apunta en dirección `0`, y hacia abajo, en dirección `180`.

2. **Condiciones iniciales:** Cada vez que pulsas la bandera verde, el lápiz empieza donde se quedó y el dibujo anterior sigue en el escenario. Haz que, al empezar, el lápiz vaya al centro del escenario (`x: 0`, `y: 0`), se borre el dibujo y se fijen el grosor y el color del lápiz.

    ??? pista "Ver pista"

        Antes del bloque `bajar lápiz`, añade `ir a x: 0 y: 0`, `borrar todo`, `fijar tamaño de lápiz a` y `fijar color de lápiz a`. Pon `borrar todo` después de `ir a`: así se borra también la línea que dibuja el lápiz al volver al centro.

3. **Borra la pizarra:** Haz que al presionar el joystick (pulsador **SR**) se borre el dibujo y el lápiz vuelva al centro del escenario.
4. **Levanta el lápiz:** Haz que, mientras mantengas pulsado **SL**, el lápiz se levante y puedas moverte sin dibujar, para empezar otro trazo en otro sitio. Al soltarlo, vuelve a bajar.

    ??? pista "Ver pista"

        Añade un `si ¿botón SL pulsado? entonces ... si no` con `subir lápiz` en el `si` y `bajar lápiz` en el `si no`, como en el timbre (2.4). ¿Te atreves a que una pulsación lo suba y otra lo baje? Usa una variable que recuerde si el lápiz está subido, como en el pulsador con memoria (2.3).

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que el **joystick** controle algo usando **umbrales**.

??? ideas "Ver ideas"

    * **Sigue mejorando el Telesketch:** haz que el lápiz cambie de color y que el **LED RGB** se encienda del mismo color, para saber con cuál estás pintando (tú eliges con qué se cambia el color, por ejemplo con una tecla). O borra el dibujo al **agitar la placa**, como en un Telesketch de verdad, con el **acelerómetro**, que verás en el proyecto siguiente: con un movimiento brusco, su eje `z` pasa de `1.5`.
    * **Laberinto:** dibuja un laberinto en el fondo del escenario y mueve un objeto por él con el joystick. Si toca la pared, vuelve al inicio.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Qué valores da el joystick en **reposo**?
2. ¿Qué valor da el eje **x** con la palanca a la **izquierda**?
3. ¿Por qué usamos los umbrales **900** y **100**, y no 512?
4. ¿Qué pasa si quitamos el bloque `bajar lápiz`?

!!! comprueba "Compruébalo"

    Mueve la palanca mirando los valores de x e y en EchidnaML, y quita `bajar lápiz` para ver qué pasa.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Dibujar líneas horizontales moviendo el joystick.
* Dibujar en las cuatro direcciones con el eje Y (Mejóralo 1).
* Empezar siempre en el centro, con el dibujo borrado y el grosor y el color de lápiz que elijo (Mejóralo 2).
* Borrar el dibujo presionando el joystick (Mejóralo 3).
* Levantar el lápiz con SL para moverme sin dibujar (Mejóralo 4).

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
