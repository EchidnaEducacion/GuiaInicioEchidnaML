---
marp: true
theme: echidna
paginate: true
footer: "3.3 Mando de inclinación · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 3.3 Mando de inclinación

![Modelo de números](../assets/images/MODELO_Numeros.png)

<div class="descarga"><a href="03-mando-inclinacion.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: tercer proyecto con IA, ahora con un modelo de
números. Los datos salen de un sensor de la placa (el acelerómetro), que ya
se usó en 2.11 Movemos el echidna: allí la dirección se decidía con
umbrales fijos y aquí la aprende el modelo.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a convertir la placa EchidnaBlack2 en un **mando**: al inclinarla hacia la **derecha** o hacia la **izquierda** y pulsar **SL**, el echidna se desplazará por el escenario en esa dirección.

Para saber hacia dónde inclinamos la placa, crearemos con **LearningML** un **modelo de números** con los valores del **acelerómetro** en cada posición.

---

## Qué vamos a aprender

- A crear un **modelo de machine learning** que clasifica **números**.
- A recoger **datos** de un sensor para entrenar un modelo.
- A introducir ejemplos con **varias columnas** (en nuestro caso, los ejes X e Y del acelerómetro).
- A usar el modelo en EchidnaBlocks para controlar un personaje.

---

## Componentes

<div class="dos-columnas">
<div>

- **Acelerómetro:** mide la inclinación de la placa.
- **Pulsador SL:** al pulsarlo, el echidna se mueve.

</div>
<div>

![Acelerómetro en EchidnaBlack2](../assets/images/Lupa_Acelerometro.png)

</div>
</div>

---

## Programación

Para usar el modelo en nuestro programa usamos el bloque `clasificar números`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-clasificar-numeros.svg" alt="Bloque clasificar números">
</div>

Le damos un **conjunto de números separados por comas** y nos devuelve la **clase** más probable; en nuestro caso, **Derecha** o **Izquierda**.

---

<!-- _class: seccion -->

## **2** Entrenamos el modelo

Entrenar, aprender y probar en LearningML

---

## Entrenar: clases y ejemplos

<div class="dos-columnas">
<div>

Elegimos un modelo de **números** con **2 columnas**: eje **X** y eje **Y**.

Creamos las clases **Derecha** e **Izquierda**. Cada ejemplo es una pareja `X,Y`.

Inclina la placa y anota los valores: hacia la izquierda, X **negativo**; hacia la derecha, **positivo**.

</div>
<div class="centro">

![Clases Izquierda y Derecha](../assets/images/Clases_numeros.png)

</div>
</div>

<!--
Los valores se ven en el escenario marcando la casilla junto al bloque
`leer acelerómetro`. El eje X va de -1 a 1. Conviene recoger inclinaciones
suaves y fuertes en cada clase. La coma separa las columnas; los decimales
se escriben con punto (0.3).
-->

---

## Aprender

<div class="dos-columnas" style="grid-template-columns: 3fr 2fr;">
<div>

Pulsamos **Aprender a reconocer números**.

El algoritmo analiza los ejemplos y construye un **modelo** capaz de clasificar números nuevos.

</div>
<div class="centro">

![Aprender a reconocer números](../assets/images/Aprender_numeros.png)

</div>
</div>

---

## Probar

<div class="dos-columnas">
<div>

Escribimos parejas de números **nuevas** y vemos su clase y su **confianza**.

`0.3,0.05` sale **Derecha** con un 82,08 %.

Si se equivoca, volvemos a **Entrenar**: más ejemplos o revisamos los que hay.

</div>
<div class="centro">

![Probar el modelo de números](../assets/images/Probar_numeros.png)

</div>
</div>

---

<!-- _class: seccion -->

## **3** Programamos

Replica, mejora y crea

---

<!-- _class: subseccion -->

## **3.1** Replica el ejemplo

Construimos el programa y vemos cómo funciona

---

## El programa: leer el acelerómetro

<div class="dos-columnas">
<div>

El primer script guarda los ejes X e Y en `acelX` y `acelY`.

También guarda la confianza y la clase en `Confianza` y `Sentido`, para verlas en el escenario mientras inclinamos la placa.

</div>
<div class="centro">

![Lectura del acelerómetro](../assets/images/programa-modelo-numeros-1.svg)

</div>
</div>

---

## El programa: mover el echidna

<div class="centro">

![h:480px Bloques programación Mando de inclinación](../assets/images/programa-modelo-numeros-2.svg)

</div>

---

## Cómo funciona

Al pulsar **SL**, `unir` junta `acelX` y `acelY` con una coma y el modelo los clasifica:

```
SI la confianza es mayor de 70:
    SI la clase es "Derecha":
        --> El echidna avanza 20 pasos a la derecha.
    SI la clase es "Izquierda":
        --> El echidna avanza 20 pasos a la izquierda.
--> Espera 0.5 segundos.
```

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

Derecha es `sumar a x 20`; izquierda, `sumar a x -20`.

Errores típicos:
- Falta la coma en `unir`: el modelo recibe un solo número.
- Los nombres de las clases del programa no coinciden con los del modelo.
- Ejemplos solo con inclinaciones fuertes: con la placa poco inclinada, la
  confianza no llega a 70 y el echidna no se mueve.
-->

---

<!-- _class: subseccion -->

## **3.2** Mejóralo

Tres retos, de menos a más difícil

---

## Mejóralo 1: Pasos de gigante

Cambia los **20 pasos** y el **tiempo de espera** para que el echidna se mueva más rápido o más despacio.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** cambia el valor de los dos `sumar a x` (20 y -20) y el del `esperar 0.5 segundos`.

</div>

---

## Mejóralo 2: Placa quieta

Añade la clase **Quieta** con ejemplos de la placa en horizontal, para que el echidna no se mueva cuando no la inclinas.

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** con la placa en horizontal, X e Y están cerca de **0**. Añade esos ejemplos a la clase **Quieta** y vuelve a pulsar **Aprender**; en el programa no hace falta añadir nada.

</div>

---

## Mejóralo 3: Cuatro direcciones

Añade las clases **Adelante** y **Atrás** (inclinando la placa en el eje Y) para que el echidna también se mueva hacia arriba y hacia abajo.

---

## Mejóralo 3: Pista

<div class="pista">

**Pista:** entrena las dos clases nuevas en LearningML y añade dos `si` más con `sumar a y 20` (Adelante) y `sumar a y -20` (Atrás).

</div>

---

<!-- _class: subseccion -->

## **3.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio con un **modelo de números** entrenado por ti con los datos de los **sensores** de la placa.

Algunas ideas, por si te sirven:

- **¿Cómo está la placa?:** boca arriba, boca abajo o de canto, con los tres ejes.
- **Termómetro inteligente:** Frío, Agradable o Calor encienden el LED RGB.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación.

Recuerda las fases: entrenar (clases y ejemplos), aprender y probar con
valores que no estén en los ejemplos, y comprobar la confianza en el
programa. Los ejemplos se anotan mirando los valores del sensor en el
escenario, como en este proyecto.

«¿Cómo está la placa?»: tres columnas (x, y, z). Boca arriba, z cerca
de 1; boca abajo, cerca de -1; de canto, x o y cerca de 1 o -1. Para el
dado hacen falta más clases (una por posición).

«Termómetro inteligente»: una sola columna. Los ejemplos se pueden
escribir a mano (por ejemplo, 15 Frío, 22 Agradable, 30 Calor): en el
aula la temperatura casi no cambia. Sirve para comparar el modelo, que
aprende el límite de los ejemplos, con los `si` de 2.8, donde lo pone
quien programa.
-->

---

## Crea: tu plan

Antes de programar, escribe en una frase qué hará tu proyecto y qué clases tendrá tu modelo:

<div class="pista">

**Mi proyecto** hará … y mi modelo tendrá las clases …

</div>

<!--
Revisa el plan antes de que empiecen: que sea concreto, que las clases
se distingan bien entre sí y que se pueda hacer con lo aprendido.
-->

---

## Crea: muéstralo

Cuando funcione, enséñaselo a un compañero o a la clase y explica:

- **qué clases** tiene tu modelo y **qué ejemplos** les has dado,
- **cómo funciona** tu programa y qué hace si la confianza es baja.


---

<!-- _class: seccion -->

## **4** Reflexionamos

Comprueba lo que has conseguido

---

## Comprueba lo que sabes

1. ¿Por qué el modelo tiene **2 columnas**?
2. ¿Qué valores da el eje X al inclinar la placa a la **izquierda**? ¿Y a la **derecha**?
3. Inclinas la placa a la **derecha** y mantienes pulsado **SL** durante **2&nbsp;segundos**. ¿Cuántos pasos se mueve el echidna?
4. ¿Qué diferencia hay con **2.11 Movemos el echidna**, que también usa el acelerómetro?

<!--
Respuestas:
1. Porque cada ejemplo tiene dos números: el eje X y el eje Y.
2. Negativos (hasta -1) a la izquierda y positivos (hasta 1) a la derecha.
3. Unos 80 pasos a la derecha: mientras SL sigue pulsado, el programa
   clasifica y suma 20 a x cada 0,5 segundos, unas 4 veces en 2 segundos.
4. En 2.11 la dirección se decide con umbrales que pone quien programa
   (0,5 y -0,5); aquí la aprende el modelo a partir de ejemplos.
-->

---

## He conseguido…

<div class="logros">

- Entrenar un modelo con datos del acelerómetro.
- Mover el echidna inclinando la placa y pulsando SL.
- Cambiar la velocidad del echidna (Mejóralo 1).
- Que el echidna no se mueva con la placa quieta (Mejóralo 2).
- Mover el echidna en cuatro direcciones (Mejóralo 3).
- Crear y entrenar un modelo de números propio con los sensores de la placa (Crea).

</div>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para recoger los datos o entrenar el modelo,
  o el echidna no se mueve.
- Conseguido: el mando funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve el reto 3 con las cuatro direcciones y crea
  un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

- Sé entrenar un modelo que reconoce hacia dónde inclino la placa.
- Sé recoger ejemplos del acelerómetro para cada clase.
- Sé explicar por qué cada ejemplo tiene dos columnas y cómo las junta el bloque `unir`.
- Sé explicar en qué se diferencia este mando del programa de 2.11, que usa umbrales.

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado marca los que cree haber conseguido.
-->

---

## Comprueba lo que sabes: respuestas

1. Porque cada ejemplo tiene dos números: el eje X y el eje Y.
2. Negativos (hasta -1) a la izquierda y positivos (hasta 1) a la derecha.
3. Unos 80 pasos a la derecha: mientras SL sigue pulsado, el programa clasifica y suma 20 a x cada 0,5 segundos, unas 4 veces en 2 segundos.
4. En 2.11 la dirección se decide con umbrales que pone quien programa (0,5 y -0,5); aquí la aprende el modelo a partir de ejemplos.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 4.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Has terminado los Proyectos de inicio con EchidnaML.

Ya puedes crear tus propios proyectos con la placa y con IA.

---

## Licencia

<div class="licencia">

![Licencia Creative Commons BY-SA 4.0](../assets/images/Licencia_CC_BY-SA.svg)

**Proyectos de inicio con EchidnaML**

**Autor:** José Pujol · **Edita:** Echidna Educación

A partir del manual de Echidna, elaborado por el equipo de Echidna.

Licencia <a href="https://creativecommons.org/licenses/by-sa/4.0/deed.es" target="_blank" rel="noopener">Creative Commons Reconocimiento-CompartirIgual 4.0 (CC BY-SA 4.0)</a>

</div>

<div class="dos-columnas arriba">
<div>

Puedes:

- **Compartir:** copiar y redistribuir el material.
- **Adaptar:** remezclar, transformar y crear a partir de él, incluso con fines comerciales.

</div>
<div>

Siempre que:

- **Reconocimiento:** cites la autoría, enlaces la licencia e indiques si has hecho cambios.
- **Compartir igual:** difundas tu obra con la misma licencia.

</div>
</div>
