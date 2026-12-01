# 2.1 Hola Mundo

![Imagen cabecera Hola Mundo](../assets/images/Hola_Mundo.png "Imagen cabecera Hola Mundo"){ .img-cabecera }

## 1. Qué vamos a hacer

En este primer proyecto haremos que el **LED rojo** de la placa EchidnaBlack2 se encienda y se apague de forma continua (parpadeo).

![LED rojo parpadeando en EchidnaBlack2](../assets/images/Hola_Mundo_funcionamiento.gif "LED rojo parpadeando en EchidnaBlack2")

### 1.1 Qué vamos a aprender

* A crear nuestro primer programa en EchidnaML.
* A utilizar bucles infinitos para realizar una **programación cíclica** (tareas que se repiten para siempre).
* A controlar el estado (encendido/apagado) de un componente de la placa.

### 1.2 Qué vamos a usar

#### Componentes

* **LED rojo:** Se enciende y se apaga para crear el parpadeo.

![LED en EchidnaBlack2](../assets/images/Lupa_Ledes.png "LED en EchidnaBlack2"){ .img-lupa }

#### Programación

Para encender y apagar los LED usamos el bloque `encender LED`:

![Bloque encender LED](../assets/images/Bloque_LED.png "Bloque encender LED"){ .img-bloque }

En el bloque puedes elegir si quieres **encender** o **apagar** el LED y **qué LED**: verde, naranja o rojo.

## 2. Programamos

### 2.1 Replica el ejemplo

Este programa utiliza un bucle continuo para ejecutar la siguiente secuencia lógica, creando un parpadeo constante en el LED rojo.

Construye el siguiente código arrastrando los bloques a tu área de trabajo:

=== "Programa"

    ![Bloques programación Hola Mundo](../assets/images/HolaMundo.png "Bloques programación Hola Mundo")

=== "Paso a paso"

    ![Proceso de programación Hola Mundo](../assets/images/HolaMundo_programacion.gif "Proceso de programación Hola Mundo"){ .solo-web }

**Cómo funciona**:

El programa empieza con el bloque **`al hacer clic en`** (bandera verde): todo lo que coloquemos debajo se ejecutará cuando pulsemos la bandera verde en EchidnaML.

El bloque **`por siempre`** crea un ciclo infinito que ejecuta los pasos en orden, de arriba a abajo:

1. **`encender LED rojo`**: Envía la señal para encender el LED.
2. **`esperar 1 segundos`**: Mantiene el LED encendido durante un segundo.
3. **`apagar LED rojo`**: Envía la señal para apagar el LED.
4. **`esperar 1 segundos`**: Mantiene el LED apagado durante un segundo antes de volver al paso 1.

### 2.2 Mejóralo

Una vez que consigas hacer parpadear el LED, prueba a realizar estas modificaciones por tu cuenta:

1. **Ritmo rápido:** Cambia el tiempo de espera a `0.2` segundos. ¿Qué le ocurre al parpadeo? ¿Qué ocurre si sigues bajando el tiempo de espera?
2. **Sombra de señal:** Intenta que el LED esté encendido mucho tiempo (`2` segundos) y apagado muy poco tiempo (`0.1` segundos).
3. **LED virtual en pantalla:** Crea un objeto en EchidnaML que cambie de disfraz para simular en la pantalla el mismo parpadeo que ocurre en la placa real.

    ??? pista "Ver pista"

        Para sincronizar el objeto LED, lo podemos hacer mediante mensajes.

### 2.3 Crea

Ahora te toca a ti: crea un proyecto propio en el que el LED se encienda y se apague siguiendo un ritmo que tú decidas. Usa los bloques de este proyecto: `encender LED`, `esperar` y `por siempre`.

Algunas ideas, por si te sirven:

* **Faro:** un destello corto y una pausa larga, como la luz de un faro.
* **SOS:** tres destellos cortos, tres largos y tres cortos, la señal de socorro en Morse.
* **Latido:** dos destellos rápidos seguidos y una pausa, como un corazón.

!!! plan "Tu plan"

    Antes de programar, escribe en una frase qué hará tu proyecto y qué componentes usará: «Mi proyecto hará … y usará …».

**Muéstralo:** cuando funcione, enséñaselo a un compañero o a la clase y explica cómo funciona y qué decisiones has tomado.

## 3. Evaluación

### 3.1 Comprueba lo que sabes

1. ¿Qué ocurre si quitamos el bloque `por siempre`?
2. ¿Y si quitamos el último bloque `esperar`?
3. ¿Qué cambiarías para que parpadee el LED **verde**?
4. ¿Qué es una **programación cíclica**?

!!! comprueba "Compruébalo"

    Haz cada cambio en EchidnaML y mira qué hace el LED. La respuesta a la 4 la tienes en «1.1 Qué vamos a aprender».

### 3.2 He conseguido

<div class="logros" markdown="1">

* Hacer parpadear el LED rojo.
* Cambiar la velocidad del parpadeo (Mejóralo 1).
* Cambiar el tiempo encendido y apagado por separado (Mejóralo 2).
* Simular el LED en la pantalla con mensajes (Mejóralo 3).
* Crear un proyecto propio con un LED que parpadea a su ritmo (Crea).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé crear un programa en EchidnaML y ejecutarlo con la bandera verde.
* Sé explicar qué pasa si quito el bloque `por siempre`.
* Sé cambiar el programa para que parpadee otro LED o cambie el ritmo.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. El LED se enciende y se apaga una sola vez.
    2. El LED se apaga y se vuelve a encender al instante: parece que está siempre encendido.
    3. Elegir «verde» en los dos bloques `encender LED` / `apagar LED`.
    4. Un programa con tareas que se repiten para siempre, dentro de un bucle infinito como `por siempre`.
