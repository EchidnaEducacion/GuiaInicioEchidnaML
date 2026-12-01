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
3. **LED virtual en pantalla:** Crea un objeto en EchidnaML que cambie de disfraz para simular en la pantalla el mismo parpadeo que ocurre en la placa real. **Pista:** para sincronizar el objeto LED, lo podemos hacer mediante mensajes.
