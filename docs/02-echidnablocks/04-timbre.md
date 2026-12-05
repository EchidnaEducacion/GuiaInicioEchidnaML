# 2.4 Timbre

![Imagen cabecera Timbre](../assets/images/Zumbador.png "Imagen cabecera Timbre"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a programar un timbre eléctrico: el **zumbador** emitirá un tono sonoro únicamente mientras mantengamos presionado el **pulsador izquierdo (SL)**, y se apagará inmediatamente al soltarlo.

### 1.1 Qué vamos a aprender

* A controlar un actuador de sonido (**zumbador**) mediante un botón de entrada.
* A evaluar estados en tiempo real (`presionado` vs `liberado`).
* A usar el condicional **`si ... si no`** para que el zumbador suene solo mientras el pulsador está presionado.

### 1.2 Qué vamos a usar

#### Componentes

* **Pulsador SL (Switch Left / Izquierdo):** Componente de entrada para activar el sonido.
* **Zumbador (Buzzer):** Componente de salida que genera notas o pitidos.

![Zumbador en EchidnaBlack2](../assets/images/Lupa_Zumbador.png "Zumbador en EchidnaBlack2"){ .img-lupa }

#### Programación

Para hacer sonar el zumbador usamos el bloque `encender zumbador`:

![Bloque encender zumbador](../assets/images/Bloque_zumbador.png "Bloque encender zumbador"){ .img-bloque }

En el bloque puedes elegir si quieres **encender** o **apagar** el zumbador. El volumen se ajusta con el potenciómetro **Volume** de la placa.

## 2. Programamos

### 2.1 Replica el ejemplo

Construye este programa, que hace sonar el zumbador con el pulsador SL.

![Bloques programación zumbador](../assets/images/Ejemplo_pulsador-zumbador.png "Bloques programación zumbador")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, abre la explicación y compara.

??? explicacion "Ver cómo funciona"

    La programación se basa en revisar continuamente si el pulsador SL está presionado: si lo está, se activa el zumbador y, si no, se apaga.

    ```
    SI el pulsador SL está presionado:
        --> El zumbador suena.

    SI NO (es decir, si SL está liberado):
        --> El zumbador deja de sonar.
    ```

    De esta forma, el zumbador solo se activa mientras el pulsador se mantiene presionado.

### 2.2 Mejóralo

Prueba a realizar alguna de estas mejoras en tu proyecto:

1. **Alarma intermitente:** Modifica el programa para que, al mantener pulsado **SL**, el sonido no sea continuo, sino que emita pitidos intermitentes tipo alarma (sonido `0.1` segundos, silencio `0.1` segundos).
2. **Emisor de código Morse:** Programa los dos pulsadores para que emitan pitidos de distinta duración: **SL**, un pitido corto (punto, `0.2` segundos), y **SR**, un pitido largo (raya, `0.6` segundos). ¡Combina puntos y rayas para enviar mensajes secretos en código Morse a tus compañeros!
3. **Efecto visual de altavoz (vibración en pantalla):** Crea o selecciona un objeto en EchidnaML con forma de altavoz o campana. Haz que el objeto cambie de tamaño ligeramente o gire de un lado a otro (simulando vibración) mientras el zumbador esté sonando.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que los pulsadores controlen el zumbador (y, si quieres, los LED).

??? ideas "Ver ideas"

    * **Timbre con luz:** al pulsar, además de sonar, se enciende el LED rojo, para quien no oye bien.
    * **Juego de reflejos:** tras una espera, suena el zumbador; quien pulse antes enciende su LED (verde para SL, rojo para SR).

## 3. Evaluación

### 3.1 Comprueba lo que sabes

1. ¿Qué ocurre si quitamos el bloque `apagar zumbador` del `si no`?
2. ¿Cómo bajamos el **volumen** del zumbador?
3. ¿Qué cambiarías para que el timbre funcione con el pulsador **SR**?
4. ¿En qué se diferencia este timbre del **interruptor de luz** (2.3)?

!!! comprueba "Compruébalo"

    Haz cada cambio y escucha el zumbador. Para la 4, prueba los dos proyectos y compara qué pasa al soltar el botón.

### 3.2 He conseguido

<div class="logros" markdown="1">

* Hacer sonar el zumbador solo mientras pulso SL.
* Convertir el timbre en una alarma intermitente (Mejóralo 1).
* Emitir pitidos cortos y largos para enviar Morse (Mejóralo 2).
* Hacer que un objeto vibre en pantalla mientras suena (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé hacer que el zumbador suene con un pulsador y cambiar qué pulsador lo activa.
* Sé explicar en qué se diferencia el timbre del interruptor de luz al soltar el botón.
* Sé explicar qué pasa si quito `apagar zumbador` del `si no`.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. El zumbador empieza a sonar al pulsar SL y ya no deja de sonar.
    2. Girando el potenciómetro Volume de la placa.
    3. Elegir SR en el bloque `¿botón pulsado?`.
    4. En el interruptor, el LED se queda como está al soltar el botón; en el timbre, el sonido dura solo mientras el botón está pulsado.
