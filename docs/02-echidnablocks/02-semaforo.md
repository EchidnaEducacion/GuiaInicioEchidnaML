# 2.2 Semáforo

![Imagen cabecera semaforo](../assets/images/EchidnaSemaforo.png "Imagen cabecera semaforo"){ .img-cabecera }

## 1. Qué vamos a hacer

Vamos a realizar un semáforo en el que el LED verde se enciende durante 5 segundos, luego se enciende el LED naranja durante 2 segundos y finalmente el LED rojo durante 5 segundos. El ciclo se repite continuamente.

![Semáforo funcionando en EchidnaBlack2](../assets/images/Semaforo_funcionamiento.gif "Semáforo funcionando en EchidnaBlack2")

### 1.1 Qué vamos a aprender

* A diseñar **secuencias temporizadas** (eventos que ocurren en un orden y tiempo exactos).
* A controlar múltiples componentes digitales (LED) de forma coordinada.
* A estructurar un ciclo de estados infinito (**programación cíclica**).

### 1.2 Qué vamos a usar

#### Componentes

* **LED verde:** Fase de paso.
* **LED naranja:** Fase de precaución.
* **LED rojo:** Fase de detención.

![LED en EchidnaBlack2](../assets/images/Lupa_Ledes.png "LED en EchidnaBlack2"){ .img-lupa }

#### Programación

Para encender y apagar los LED usamos el bloque `encender LED`:

![Bloque encender LED](../assets/images/bloque-led.svg "Bloque encender LED"){ .img-bloque }

En el bloque puedes elegir si quieres **encender** o **apagar** el LED y **qué LED**: verde, naranja o rojo.

## 2. Programamos

### 2.1 Replica el ejemplo

La programación se basa en una secuencia cíclica donde cada LED permanece encendido durante un tiempo específico y luego pasa al siguiente estado de forma automática.

![Bloques programación semáforo](../assets/images/programa-semaforo.svg "Bloques programación semáforo")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, lee cómo funciona y compara.

**Cómo funciona**:

1. El LED verde se enciende durante 5 segundos. Al finalizar este tiempo, se apaga.
2. El LED naranja se enciende durante 2 segundos, y luego se apaga.
3. El LED rojo se enciende durante 5 segundos. Transcurrido este tiempo, se apaga.

Luego, el ciclo vuelve a comenzar con la luz verde y se repite de forma indefinida.

### 2.2 Mejóralo

Prueba a perfeccionar tu semáforo con algunas de estas tres mejoras que te proponemos:

1. **Naranja intermitente:** Modifica la fase intermedia para que el LED naranja no se quede fijo, sino que **parpadee 3 veces rápidas** (encendido `0.3` segundos / apagado `0.3` segundos) antes de pasar al rojo.

    ??? pista "Ver pista"

        ¿Hace falta copiar los bloques tres veces? Busca un bloque que repita algo un número de veces.

2. **Semáforo virtual en pantalla:** Diseña un objeto "Semáforo" en EchidnaML con tres disfraces (Verde, Naranja, Rojo). Programa el objeto para que cambie de disfraz en la pantalla al mismo tiempo que cambian los LED en la placa real.
3. **Semáforo sonoro adaptado:** Añade el **zumbador** de la placa para avisar a personas con discapacidad visual:
    * **Fase verde:** Sonido intermitente lento.
    * **Fase roja:** Sonido continuo o apagado.

### 2.3 Crea

Ahora te toca a ti: crea una secuencia de luces propia con los LED verde, naranja y rojo, con `encender LED`, `apagar LED`, `esperar` y `por siempre`.

??? ideas "Ver ideas"

    * **Cuenta atrás:** los tres LED encendidos se apagan de uno en uno y al final parpadean todos.
    * **Luces que van y vienen:** los LED se encienden de uno en uno (verde, naranja, rojo) y vuelven hacia atrás.
    * **Luces de feria:** inventa un patrón de luces con los tres LED que se repita.

## 3. Reflexionamos

### 3.1 Comprueba lo que sabes

1. ¿Cuánto dura un ciclo completo del semáforo?
2. ¿Qué ocurre si quitamos el bloque `apagar LED verde`?
3. ¿Qué cambiarías para que el rojo dure el **doble**?
4. ¿Qué es una **secuencia temporizada**?

!!! comprueba "Compruébalo"

    Haz cada cambio en EchidnaML y mira el semáforo; para la 1, cronometra un ciclo completo. La respuesta a la 4 la tienes en «1.1 Qué vamos a aprender».

### 3.2 He conseguido

<div class="logros" markdown="1">

* Hacer funcionar el semáforo con sus tres fases.
* Hacer parpadear el naranja antes del rojo (Mejóralo 1).
* Simular el semáforo en la pantalla con mensajes (Mejóralo 2).
* Añadir avisos sonoros con el zumbador (Mejóralo 3).

</div>

### 3.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé calcular cuánto dura un ciclo del semáforo y cambiar el tiempo de una fase.
* Sé explicar qué pasa si falta un bloque `apagar LED` en la secuencia.
* Sé explicar por qué el semáforo vuelve a empezar solo al terminar el ciclo.

</div>

??? respuestas "Ver respuestas de 3.1"

    1. 12 segundos: 5 (verde) + 2 (naranja) + 5 (rojo).
    2. El LED verde no se apaga nunca: se queda encendido junto al naranja y al rojo.
    3. Cambiar el último `esperar` de 5 a 10 segundos.
    4. Una serie de acciones que ocurren en un orden fijo y durante un tiempo exacto, como las fases del semáforo.
