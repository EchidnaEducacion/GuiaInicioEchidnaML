# 3.2 Clasificador de residuos

![Modelo de imágenes](../assets/images/Modelo_IA_imagenes.png "Modelo de imágenes")

## 1. Qué vamos a hacer

Vamos a construir un **clasificador de residuos** que nos ayuda a reciclar. Enseñamos un residuo a la **cámara** y el sistema decide si va al contenedor **amarillo** (envases) o al **azul** (papel y cartón). Después enciende el **LED RGB** del color del contenedor y **abre** su tapa con un **servomotor**.

Para que reconozca los residuos, crearemos con **LearningML** un **modelo de imágenes**: le enseñaremos fotos de envases y de cartones, y él aprenderá a distinguirlos.

### 1.1 Qué vamos a aprender

* A crear un **modelo de machine learning** que clasifica **imágenes**.
* A preparar buenas **imágenes de entrenamiento** para cada **clase**.
* A usar la **cámara** (webcam) en EchidnaBlocks para clasificar lo que ve.
* A mover un **servomotor de posición** a un ángulo concreto.

### 1.2 Qué vamos a usar

#### Componentes

Usaremos la **cámara** del ordenador, el **LED RGB** de la placa y dos **servomotores de posición** conectados a los pines **D7** (contenedor azul) y **D8** (contenedor amarillo).

![Conexión del servomotor](../assets/images/Conexion_Servo_posicion.png "Conexión del servomotor"){ width="320" }

Presta atención al conectar los cables: Vcc, GND y señal se indican con los colores rojo, negro y amarillo. Como vamos a conectar **dos servomotores**, usa alimentación externa y coloca el selector de alimentación en la posición **Vin**.

#### Programación

Para usar el modelo en nuestro programa usamos el bloque `clasificar imagen`:

![Bloque clasificar imagen](../assets/images/Bloque_clasificar_imagen.png "Bloque clasificar imagen"){ .img-bloque }

Le damos una **imagen** (en nuestro caso, la de la cámara, con el bloque `imagen de vídeo`) y nos devuelve la **clase** más probable: **azul** o **amarillo**.

## 2. Entrenamos el modelo

Abrimos LearningML y elegimos trabajar con datos de tipo **imágenes**.

![Elegir modelo de imágenes](../assets/images/imagenes.png "Elegir modelo de imágenes")

### 2.1 Entrenar: clases y ejemplos

Creamos dos **clases**, **azul** y **amarillo**, y añadimos a cada una imágenes de residuos, desde un archivo o haciendo fotos con la cámara:

* **azul:** papel y cartón, por ejemplo hueveras y cajas de cartón.
* **amarillo:** envases, por ejemplo briks y latas.

<div class="img-row" markdown="1">
![Clase azul](../assets/images/imagen_clase_azul.png "Clase azul"){ width="260" }

![Clase amarillo](../assets/images/imagen_clase_amarillo.png "Clase amarillo"){ width="260" }
</div>

Para que el modelo aprenda bien, añade **muchos residuos distintos** a cada clase (en el ejemplo, 22 imágenes por clase), vistos desde varias posiciones.

### 2.2 Aprender

Pulsamos el botón **Aprender a reconocer imágenes**. El algoritmo analiza las imágenes y construye un modelo capaz de reconocer imágenes parecidas, pero distintas. Con imágenes este proceso puede tardar **varios segundos**, y más cuantas más imágenes hayamos añadido.

![Aprender a reconocer imágenes](../assets/images/Aprender_imagenes.png "Aprender a reconocer imágenes"){ width="200" }

### 2.3 Probar

Enseñamos a la cámara residuos **nuevos**, que no hemos usado en el entrenamiento, y comprobamos en qué clase los coloca el modelo y con qué **confianza**.

![Probar el modelo de imágenes](../assets/images/prueba_modelo_imagenes.png "Probar el modelo de imágenes"){ width="300" }

En el ejemplo, el modelo clasifica la imagen de una botella como **amarillo** con un 91,68 % de confianza.

Si el modelo se equivoca, volvemos a **2.1 Entrenar**: añadimos más imágenes o revisamos las que tenemos y aprendemos de nuevo.

## 3. Programamos

### 3.1 Replica el ejemplo

Cuando el modelo funcione bien, abrimos **EchidnaBlocks** y construimos el programa:

![Bloques programación Clasificador de residuos](../assets/images/Ejemplo_modelo_imagenes.png "Bloques programación Clasificador de residuos")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    **Configuración inicial:** al hacer clic en la bandera verde, activamos la cámara, colocamos los dos servos a 90° (tapas cerradas) y apagamos el LED RGB. El echidna dice "Presiona espacio y te digo a qué cubo va.".

    Al pulsar la tecla **espacio**, el programa clasifica la imagen de la cámara:

    ```
    SI la clase es "azul":
        --> El servo D7 se mueve a 180° (abre el contenedor azul).
        --> El LED RGB se ilumina en azul (R 0, G 0, B 255).
        --> Espera 2 segundos, cierra el contenedor (servo D7 a 90°) y apaga el LED.

    SI la clase es "amarillo":
        --> El servo D8 se mueve a 180° (abre el contenedor amarillo).
        --> El LED RGB se ilumina en amarillo (R 255, G 255, B 0).
        --> Espera 2 segundos, cierra el contenedor (servo D8 a 90°) y apaga el LED.
    ```

    Después, el echidna vuelve a decir "Presiona espacio y te digo a qué cubo va.".

### 3.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Dímelo en pantalla:** Haz que el echidna diga a qué contenedor va el residuo ("¡Al amarillo!" o "¡Al azul!").
2. **Solo si está seguro:** Usa el bloque `confianza para la imagen` para que solo abra un contenedor si la confianza es mayor de 70; si no, el echidna dirá "No estoy seguro, prueba otra vez".
3. **Contenedor verde:** Añade la clase **verde** (vidrio) con imágenes de botellas y tarros, un tercer servomotor en el pin **D4** y el LED RGB en verde.

### 3.3 Crea

Ahora te toca a ti: crea un proyecto propio con un **modelo de imágenes** entrenado por ti, con la **cámara**, que haga actuar a la placa o al echidna.

??? ideas "Ver ideas"

    * **Cartulinas de colores:** enseñas una cartulina roja o verde a la cámara y se enciende el LED de ese color.
    * **¿Qué gesto es?:** el modelo reconoce **piedra**, **papel** o **tijera** con tu mano y el echidna dice qué gesto ve. ¿Te atreves a que el echidna juegue contigo? Haz que elija una jugada al azar y diga quién gana.
    * **Puerta de garaje:** el modelo reconoce tu cara y abre la puerta del garaje con el servo. Añade una clase **Otra cosa** (otras caras, el fondo vacío) para que no se abra con cualquier imagen.

## 4. Reflexionamos

### 4.1 Comprueba lo que sabes

1. ¿Por qué conviene añadir **muchas imágenes distintas** a cada clase?
2. Enseñas tu **mano** a la cámara y pulsas espacio. ¿Qué ocurre?
3. ¿Por qué probamos el modelo con residuos que **no** usamos al entrenar?
4. ¿Qué ángulo cierra las tapas? ¿Y cuál las abre?

!!! comprueba "Compruébalo"

    Las respuestas están en el propio proyecto, en «2. Entrenamos el modelo» y «Cómo funciona». Para la 2, enseña tu mano a la cámara, pulsa espacio y mira qué contenedor se abre. Pruébalo también: enseña a la cámara residuos que no usaste al entrenar y mira la clase y la confianza.

### 4.2 He conseguido

<div class="logros" markdown="1">

* Entrenar un modelo que distingue envases y cartón.
* Abrir el contenedor correcto con el servo y encender el LED de su color.
* Que el echidna diga a qué contenedor va (Mejóralo 1).
* Abrir solo si el modelo está seguro (Mejóralo 2).
* Añadir el contenedor verde (Mejóralo 3).

</div>

### 4.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé entrenar un modelo que clasifica imágenes de residuos en sus clases.
* Sé explicar por qué cada clase necesita muchas imágenes distintas.
* Sé usar `imagen de vídeo` y `clasificar imagen` para clasificar lo que ve la cámara.
* Sé mover el servo al ángulo que abre las tapas y al que las cierra.

</div>

??? respuestas "Ver respuestas de 4.1"

    1. Para que el modelo aprenda cómo es la clase y no solo esas fotos concretas: así reconoce residuos nuevos.
    2. Se abre uno de los dos contenedores: el modelo solo conoce las clases azul y amarillo y coloca la mano en una de ellas, y el programa no comprueba la confianza (eso es lo que arregla Mejóralo 2).
    3. Para comprobar que ha aprendido y no solo ha memorizado las imágenes.
    4. 90° las cierra y 180° las abre.
