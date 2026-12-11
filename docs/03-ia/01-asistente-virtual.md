# 3.1 Asistente virtual

![Modelo de texto](../assets/images/MODELO_TEXTOS.png "Modelo de texto")

## 1. Qué vamos a hacer

Vamos a crear un **asistente virtual** que entiende lo que le escribimos. Le pediremos con nuestras propias palabras que encienda o apague la luz, y el asistente encenderá o apagará el **LED RGB** de la placa EchidnaBlack2.

Para que el asistente entienda frases que nunca ha visto, crearemos con **LearningML** un **modelo de texto**: le enseñaremos ejemplos de frases para encender y para apagar la luz, y él aprenderá a reconocerlas.

### 1.1 Qué vamos a aprender

* A crear un **modelo de machine learning** que clasifica **textos**.
* A organizar los datos en **clases** y a añadir **ejemplos** a cada una.
* A **entrenar**, **probar** y **mejorar** un modelo.
* A usar la **confianza** del modelo para decidir si nos fiamos de su respuesta.
* A usar el modelo en EchidnaBlocks para controlar la placa.

### 1.2 Qué vamos a usar

#### Componentes

Usaremos el **LED RGB** de la placa y el **teclado** del ordenador para escribir las órdenes.

![LED RGB en EchidnaBlack2](../assets/images/Lupa_LEDRGB.png "LED RGB en EchidnaBlack2"){ .img-lupa }

#### Programación

Para usar el modelo en nuestro programa usamos el bloque `clasificar texto`:

![Bloque clasificar texto](../assets/images/bloque-clasificar-texto.svg "Bloque clasificar texto"){ .img-bloque }

Le damos un **texto** y nos devuelve la **clase** que el modelo considera más probable; en nuestro caso, **Enciende** o **Apaga**.

## 2. Entrenamos el modelo

Abrimos LearningML y elegimos trabajar con datos de tipo **texto**.

![Elegir modelo de textos](../assets/images/Elegir_modelo_textos.png "Elegir modelo de textos")

### 2.1 Entrenar: clases y ejemplos

Creamos dos **clases** y añadimos a cada una ejemplos de frases:

* **Enciende:** frases que indican que queremos luz, por ejemplo "Luz on", "No veo", "Es de noche", "Quiero leer" o "Hay poca luz".
* **Apaga:** frases que indican que no la necesitamos, por ejemplo "Luz off", "Apaga", "Hay mucha luz", "Voy a dormir" o "Es de día".

<div class="img-row" markdown="1">
![Clase Enciende](../assets/images/Enciende.png "Clase Enciende"){ width="260" }

![Clase Apaga](../assets/images/Apaga.png "Clase Apaga"){ width="260" }
</div>

La **calidad** del modelo depende de los **datos**: cuantos más ejemplos, y mejor elegidos, añadas a cada clase, mejor clasificará las frases nuevas.

### 2.2 Aprender

Pulsamos el botón **Aprender a reconocer textos**. El algoritmo analiza los ejemplos y construye un **modelo** capaz de clasificar textos que no ha visto antes. A esto lo llamamos **aprendizaje a partir de datos**.

![Aprender a reconocer textos](../assets/images/2-_Aprender_textos.png "Aprender a reconocer textos"){ width="201" }

### 2.3 Probar

Escribimos frases **distintas** de los ejemplos y comprobamos en qué clase las coloca el modelo y con qué **confianza** (en %). Así comprobamos que el modelo ha aprendido y no solo ha memorizado los ejemplos.

![Probar el modelo de textos](../assets/images/3-probar_textos.png "Probar el modelo de textos")

En el ejemplo, el modelo clasifica la frase "Me voy a la cama", que no está entre los ejemplos de entrenamiento, como **Apaga** con un 65 % de confianza.

Si el modelo se equivoca o la confianza es baja, volvemos a **2.1 Entrenar**: revisamos los ejemplos, añadimos otros nuevos y aprendemos de nuevo.

## 3. Programamos

### 3.1 Replica el ejemplo

Cuando el modelo funcione bien, abrimos **EchidnaBlocks** y construimos el programa con los bloques de LearningML y los de la placa:

![Bloques programación Asistente virtual](../assets/images/modelo_texto_EchidnaBlocks.png "Bloques programación Asistente virtual")

**Explícalo tú:** antes de probarlo, di con tus palabras qué crees que hará el programa. Después pruébalo, lee cómo funciona y compara.

**Cómo funciona**:

El echidna pregunta "¿Qué necesitas?" y espera nuestra respuesta. Antes de actuar, comprueba la **confianza** del modelo para esa respuesta: solo nos hace caso si es mayor de 60.

```
SI la confianza es mayor de 60:
    SI la clase es "Enciende":
        --> El LED RGB se enciende en blanco (R 255, G 255, B 255).
    SI la clase es "Apaga":
        --> El LED RGB se apaga (R 0, G 0, B 0).
SI NO:
    --> El echidna dice "No te he entendido".
```

Como todo está dentro de un bucle `por siempre`, el echidna vuelve a preguntar "¿Qué necesitas?", listo para una nueva orden.

### 3.2 Mejóralo

Prueba a realizar algunas de estas mejoras en tu proyecto de forma autónoma:

1. **Más exigente:** Cambia el 60 de confianza por 80. ¿Qué ocurre con las frases que antes entendía con dudas?
2. **Entrénalo mejor:** Busca frases que el asistente no entienda o clasifique mal, añádelas como ejemplos a su clase y vuelve a entrenar el modelo. ¿Sube la confianza?
3. **Elige el color:** Añade las clases **Rojo**, **Verde** y **Azul** para que, además de encender y apagar, el asistente cambie el color del LED RGB según lo que le pidas.

### 3.3 Crea

Ahora te toca a ti: crea un proyecto propio con un **modelo de texto** entrenado por ti (tus clases y tus ejemplos) que haga actuar a la placa o al echidna.

??? ideas "Ver ideas"

    * **Portero educado:** el modelo distingue saludos y despedidas, y el echidna te contesta «¡Hola!» o «¡Hasta luego!».
    * **Ventilador:** dos clases, **Tengo calor** y **No tengo calor** (por ejemplo, «¡Qué calor hace!» o «Me estoy asando», y «Qué fresquito» o «Tengo frío»). Según lo que escribas, un **servomotor continuo** conectado al pin **D4** gira como un ventilador o se para.
    * **Detector de ánimo:** clases **Contento** y **Triste**; el echidna te responde y el LED RGB se pone amarillo o azul.

## 4. Reflexionamos

### 4.1 Comprueba lo que sabes

1. ¿Qué es una **clase**? ¿Y un **ejemplo**?
2. ¿Por qué probamos el modelo con frases que **no** están en los ejemplos?
3. ¿Qué hacemos si el modelo se equivoca o la confianza es baja?
4. Escribes «Ya es de día» y el modelo la clasifica como **Apaga** con un **55 %** de confianza. ¿Qué hace el programa?

!!! comprueba "Compruébalo"

    Las respuestas de la 1 a la 3 están en el propio proyecto: la 1 en «2.1 Entrenar: clases y ejemplos» y la 2 y la 3 en «2.3 Probar». Para la 4, escribe en LearningML frases que no estén en los ejemplos hasta encontrar una con menos de 60 % de confianza; después escríbela en el programa y mira qué hace el echidna.

### 4.2 He conseguido

<div class="logros" markdown="1">

* Entrenar un modelo que distingue Enciende y Apaga.
* Encender y apagar el LED RGB escribiendo órdenes.
* Hacer el asistente más exigente con la confianza (Mejóralo 1).
* Mejorar el modelo con nuevos ejemplos (Mejóralo 2).
* Cambiar el color del LED RGB con clases nuevas (Mejóralo 3).

</div>

### 4.3 Qué he aprendido

<div class="logros" markdown="1">

* Sé entrenar en LearningML un modelo que clasifica frases en **Enciende** y **Apaga**.
* Sé explicar qué es una **clase** y qué es un **ejemplo** con este proyecto.
* Sé mejorar el modelo cuando se equivoca: añado ejemplos y vuelvo a aprender.
* Sé explicar qué hace el programa cuando la **confianza** no pasa de 60.
* Sé usar el bloque `clasificar texto` para encender y apagar el LED RGB.

</div>

??? respuestas "Ver respuestas de 4.1"

    1. Una clase es cada categoría en la que el modelo puede clasificar un dato (Enciende, Apaga); un ejemplo es cada dato que añadimos a una clase.
    2. Para comprobar que ha aprendido y no solo ha memorizado los ejemplos.
    3. Volver a Entrenar: revisar los ejemplos, añadir otros nuevos y aprender de nuevo.
    4. No apaga el LED: la confianza (55) no pasa de 60, así que el echidna dice «No te he entendido» y el LED se queda como estaba.
