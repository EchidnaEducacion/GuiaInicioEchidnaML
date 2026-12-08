# 2.6 Piano de frutas

![Imagen cabecera Piano de frutas](../assets/images/MkMk.png "Imagen cabecera Piano de frutas"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a convertir la entrada **MkMk A0** de nuestra placa en una tecla de piano táctil. Cada vez que toques la entrada (o un objeto conductor conectado a ella), el ordenador emitirá una nota musical.

### 1.1 Qué vamos a aprender

* A detectar la conductividad eléctrica de objetos cotidianos usando el **modo Makey Makey (MkMk)**.
* A conectar cables de cocodrilo en los conectores externos de la placa.
* A entender cómo funciona un **circuito cerrado** a través de nuestro propio cuerpo.
* A reproducir notas musicales y sonidos desde el software.

### 1.2 Qué vamos a usar

#### Componentes

* **Entrada MkMk A0:** Conector táctil para detectar pulsaciones o conductividad.
* **Conector común MkMk I/O (5V):** Indispensable para cerrar el circuito con tu cuerpo. Está en el extremo derecho de la fila de conectores y proporciona 5V.
* **Cables de cocodrilo:** Para conectar objetos externos (frutas, plastilina, papel de aluminio, etc.).

**¡ATENCIÓN!** Para que funcione el modo MkMk debemos poner el selector del modo de funcionamiento hacia la derecha, y se nos encenderá el LED testigo en la parte inferior.

![Conexión en modo MkMk](../assets/images/mkmk_conexion.png "Conexión en modo MkMk")

En la imagen, la fruta está conectada a la entrada **A0** y la pulsera al conector común **MkMk I/O** (5V). Al tocar la fruta con la mano, una corriente muy pequeña pasa a través de tu cuerpo, el circuito se cierra y la placa detecta el contacto en la entrada A0.

#### Programación

Para leer una entrada MkMk usamos el bloque `leer MK MK`:

![Bloque leer MK MK](../assets/images/Bloque_MkMk.png "Bloque leer MK MK"){ .img-bloque }

En el bloque puedes elegir la entrada: **A0**, **A1**, **A2**, **A3**, **A6**, **A7**, **D2** o **D3**. Devuelve **verdadero** (1) cuando detecta que el circuito se ha cerrado (la lectura de la entrada supera **350** en una escala de 0 a 1023) y **falso** (0) cuando el circuito está abierto.

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que toca una nota de piano cuando tocas la fruta.

![Bloques programación MkMk](../assets/images/Ejemplo_MkMk_piano.png "Bloques programación MkMk")

**Añade la extensión Música:** pulsa el botón de extensiones, en la esquina inferior izquierda de EchidnaML, y elige **Música**. Así tendrás los bloques `fijar instrumento a` y `tocar nota`.

La **nota 60** corresponde a la nota *Do central* del piano, y **`0.25` tiempos**, con el tempo por defecto (60 pulsos por minuto), equivalen a un cuarto de segundo.

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    Primero elegimos el instrumento con el bloque **`fijar instrumento a (1) Piano`**. Después revisamos continuamente la entrada MkMk A0: **cuando detecta contacto**, se reproduce la **nota 60** durante **`0.25` tiempos**.

    ```
    SI la entrada MkMk A0 detecta contacto:
        --> Suena la nota 60 (Do central) durante 0.25 tiempos.
    ```

    Si no hay contacto, no ocurre nada y el programa vuelve a comprobar la entrada.

### 2.2 Mejóralo

Prueba a realizar algunas de las siguientes modificaciones al proyecto:

1. **Luz y sonido:** Haz que el **LED RGB** se ilumine de un color distinto cada vez que toques una tecla de tu piano MkMk.
2. **Animación en pantalla:** Añade un objeto en EchidnaML (un instrumento o una nota musical) que cambie de disfraz, baile o salte en la pantalla cada vez que suene la nota.
3. **Ajusta la sensibilidad:** Haz que tu piano suene también con objetos que conducen peor. Para ello, cambia el umbral a partir del cual la placa detecta el contacto y prueba a subirlo y bajarlo.

    ??? pista "Ver pista"

        El bloque `leer MK MK` detecta el contacto cuando la lectura supera **350**, y ese valor no se puede cambiar. En su lugar, usa el bloque `leer entrada analógica A0`, que da la lectura de 0 a 1023, y compárala con tu propio número. Solo se puede hacer en las entradas analógicas (A0, A1, A2, A3, A6 y A7), no en D2 ni D3.

    ??? ayuda "Ver ayuda"

        En este ejemplo del manual, el piano suena cuando la lectura de la entrada **A1** es mayor de **150**:

        ![Bloques programación ajustar la sensibilidad](../assets/images/Ejemplo_MkMk_sensibilidad.png "Bloques programación ajustar la sensibilidad")

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que la entrada MkMk sea un **interruptor de contacto**, con objetos conductores o con tu cuerpo, que haga sonar algo, encienda una luz o haga hablar al echidna.

??? ideas "Ver ideas"

    * **Escala musical:** conecta frutas a las entradas **A1, A2 y A3** y haz que cada una toque una nota distinta (por ejemplo: Do=60, Re=62, Mi=64, Fa=65) para crear un mini teclado.
    * **¿Conduce o no?:** conecta a A0 distintos objetos (una moneda, una goma, un lápiz, un papel, una fruta…) y tócalos. Si el circuito se cierra, el echidna dice «¡Conduce!» y se enciende el LED verde; si no, se enciende el rojo.
    * **Juego de pulso:** conecta un alambre doblado a A0 y una anilla de alambre al conector común MkMk I/O. Pasa la anilla por el alambre sin tocarlo: si lo tocas, suena un error y se enciende el LED rojo.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Por qué hay que llevar la **pulsera** conectada a MkMk I/O?
2. ¿Qué objetos funcionan como tecla? ¿Cuáles no?
3. ¿Qué pasa si mantienes el dedo sobre la fruta?
4. ¿Qué ocurre si cambiamos la nota `60` por `72`?

!!! comprueba "Compruébalo"

    Prueba cada caso con la placa: quítate la pulsera, toca distintos objetos, mantén el dedo sobre la fruta y cambia la nota.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Hacer sonar una nota al tocar una fruta.
* Encender el LED RGB de colores distintos (Mejóralo 1).
* Animar un objeto en la pantalla al tocar la nota (Mejóralo 2).
* Ajustar la sensibilidad del piano cambiando el umbral (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé decir qué objetos sirven como tecla y cuáles no, y por qué.
* Sé conectar la pulsera y una fruta a la placa con los cables de cocodrilo.
* Sé explicar por qué no suena si me quito la pulsera.
* Sé cambiar la nota de una fruta y hacer que suene una octava más aguda.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. Para cerrar el circuito: la corriente va de la pulsera, por el cuerpo, hasta la fruta y la entrada A0.
    2. Funcionan los conductores (fruta, plastilina, papel de aluminio, agua); no funcionan los aislantes (plástico, madera seca, papel).
    3. La nota se repite mientras dure el contacto.
    4. Suena el Do una octava más aguda (12 notas por encima).
