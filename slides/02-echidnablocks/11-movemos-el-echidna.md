---
marp: true
theme: echidna
paginate: true
footer: "2.11 Movemos el echidna · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.11 Movemos el echidna

![Movemos el echidna](../assets/images/Movemos_echidna.png)

<div class="descarga"><a href="11-movemos-el-echidna.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: último proyecto con EchidnaBlocks. Se presenta el
acelerómetro y la placa pasa a ser un mando de videojuego. Los dos hilos
de ejecución, que llegaron en 2.8 Lámpara de ambiente, vuelven en el
Mejóralo 3.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a convertir la placa en un **mando de videojuego**:

- al **inclinar la placa** hacia un lado, el echidna se moverá por la pantalla en esa dirección;
- si **levantas la placa de golpe**, el echidna dará un **salto**.

<!--
Pregunta antes de programar: ¿qué mandos o móviles conocéis que
reaccionan al inclinarlos? (mandos de consola, juegos de carreras en el
móvil, la pantalla que gira…).
-->

---

## Qué vamos a aprender

- A utilizar el **acelerómetro** para detectar la **inclinación** y los **movimientos bruscos** de la placa.
- A leer los valores de los tres ejes: **X**, **Y** y **Z**.
- A mover un personaje por el escenario usando sus **coordenadas** (`sumar a x` y `sumar a y`).
- A animar un personaje cambiando de **disfraz**.
- A ejecutar dos programas a la vez usando **dos hilos** de ejecución (en el Mejóralo 3).

---

## Componentes

<div class="dos-columnas">
<div>

- **Acelerómetro:** mide los movimientos de la placa en tres ejes.
- **X** e **Y**: hacia dónde **inclinas** la placa.
- **Z**: los movimientos **bruscos** hacia arriba o abajo.

</div>
<div>

![Acelerómetro en EchidnaBlack2](../assets/images/Lupa_Acelerometro.png)

</div>
</div>

<!--
Los ejes X e Y detectan la inclinación gracias a la fuerza de la
gravedad.
-->

---

## Programación

Para leer el acelerómetro usamos el bloque `leer acelerómetro`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-acelerometro.svg" alt="Bloque leer acelerómetro">
</div>

- En **reposo**: alrededor de **0** en X e Y, y de **1** en Z.
- **Ejes X e Y:** al inclinar la placa, van de **-1** a **1**.
- **Eje Z:** con un movimiento brusco se aleja mucho de **1**.

<!--
En el bloque se elige el eje: x, y o z. Marcar la casilla junto al
bloque para ver los valores en el escenario mientras se inclina la
placa.
-->

---

<!-- _class: seccion -->

## **2** Programamos

Replica, mejora y crea

---

<!-- _class: subseccion -->

## **2.1** Replica el ejemplo

Construimos el programa y vemos cómo funciona

---

## El programa

<div class="dos-columnas">
<div>

En el **Echidna**, un programa que empieza con la **bandera verde** y mueve el echidna a **izquierda y derecha** al inclinar la placa.

</div>
<div class="centro">

![Bloques programación Movemos el echidna con el eje X](../assets/images/programa-movemos-el-echidna-guia-inicio.svg)

</div>
</div>

<!--
El ejemplo solo controla el eje X: completar el eje Y es el Mejóralo 1
y el salto, con el segundo hilo, el Mejóralo 3.

El cambio de disfraz hace que parezca que camina.
-->

---

## Cómo funciona

```
SI el eje x es menor de -0,5 (inclinada a la izquierda):
    --> El echidna se desplaza hacia la izquierda.
SI el eje x es mayor de 0,5 (inclinada a la derecha):
    --> El echidna se desplaza hacia la derecha.
```

Con la placa **casi plana**, el echidna se queda quieto.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

Los valores 0,5 y -0,5 son los umbrales.

Errores típicos:
- Confundir el signo: el echidna va al revés.
- Poner `sumar a y` donde va `sumar a x`.
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Cuatro retos, de menos a más difícil

---

## Mejóralo 1: Completa el eje Y

Completa el programa para que el echidna también **suba y baje** al inclinar la placa hacia delante y hacia atrás.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** copia los dos `si` del eje X, cambia el eje a `y` y usa `sumar a y` en lugar de `sumar a x`.

</div>

<!--
Hacia delante, y mayor de 0,5: el echidna sube (`sumar a y 10`). Hacia
atrás, y menor de -0,5: baja (`sumar a y -10`).
-->

---

## Mejóralo 2: Sin salirse de la pantalla

Haz que el echidna **vuelva al centro** del escenario al hacer clic en la bandera verde y que **no pueda salirse** por los bordes.

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** al empezar, usa `ir a x: 0 y: 0`. Para que no se salga, usa el bloque `rebotar si toca un borde`.

</div>

---

## Mejóralo 3: Salta

Haz que el echidna dé un **salto** al **levantar la placa de golpe**: con un movimiento brusco, el eje **z** pasa de `1.5`.

Para que pueda saltar mientras camina, usa un **segundo programa** que también empiece con la bandera verde: **dos hilos** que funcionan al mismo tiempo.

---

## Mejóralo 3: Ayuda

<div class="dos-columnas">
<div>

<div class="pista">

**Ayuda:** en el segundo hilo, si el eje `z` pasa de `1.5`, el echidna sube 50 pasos (10 veces 5) y vuelve a bajar.

</div>

</div>
<div class="centro">

![Bloques programación Movemos el echidna con salto](../assets/images/programa-movemos-el-echidna.svg)

</div>
</div>

<!--
Como en 2.8 Lámpara de ambiente, el programa tiene dos hilos de
ejecución. Si todo estuviera en un solo `por siempre`, durante el salto el echidna no podría moverse
hacia los lados.

Aviso: al levantar la placa de golpe, sujetarla bien y con cuidado del
cable USB.
-->

---

## Mejóralo 4: Más inclinación, más velocidad

Haz que el echidna camine **más deprisa** cuanto más inclines la placa, y **más despacio** si la inclinas poco.

---

## Mejóralo 4: Pista

<div class="pista">

**Pista:** crea una variable `velocidad` y, dentro del `por siempre`, guarda en ella `leer acelerómetro x` multiplicado por `20`. Después usa `sumar a x` con la variable `velocidad`. ¿Siguen haciendo falta los dos `si`? ¿Qué pasa con la placa plana?

</div>

<!--
Con la velocidad proporcional, los dos `si` con umbral ya no hacen
falta. Pero con la placa casi plana el eje x no da exactamente 0 y el
echidna puede desplazarse despacio él solo. Es un buen momento para
depurar: que el equipo decida si mantiene un umbral para que se quede
quieto.
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio en el que el **acelerómetro** detecte la **inclinación** o los **movimientos** de la placa.

Algunas ideas, por si te sirven:

- **Sigue mejorando el videojuego:** comida que el echidna recoge y puntos, o efectos al saltar.
- **Nivel de burbuja:** LED verde con la placa horizontal y rojo si se inclina.
- **Alarma antirrobo:** si alguien mueve la placa, suena el zumbador y parpadea el LED rojo.
- **Dado electrónico:** al agitar la placa, el echidna dice un número del 1 al 6.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación; vale cualquier proyecto en el que
el acelerómetro detecte la inclinación o los movimientos de la placa.

«Sigue mejorando el videojuego»:
- Comida: en el nuevo objeto «comida», crear la variable `puntos` y
  ponerla a `0` al empezar. Dentro de un `por siempre`, `si ¿tocando
  Echidna? entonces` con `sumar a puntos 1` e `ir a posición aleatoria`.
  El programa va en el objeto de la comida, no en el echidna; marcando
  la casilla de la variable, los puntos se ven en el escenario.
- Efectos al saltar: en el hilo de salto, dentro del `si`, encender el
  zumbador y el `LED R G B` antes de subir y apagarlos al bajar.

«Nivel de burbuja»: la placa está horizontal si los ejes x e y están
cerca de 0 (por ejemplo, entre -0,1 y 0,1); se puede hacer con `si`
anidados o con el bloque `y`.

«Alarma antirrobo»: el eje z pasa de 1,5 al levantar la placa de golpe
(como el salto); para detectar movimientos más suaves, mirar también si
x o y se alejan de 0. Con la placa unida al ordenador por el cable USB
no se puede andar con ella: por eso no hay podómetro.

«Dado electrónico»: al agitar, el eje z pasa de 1,5; el número sale del
bloque `número aleatorio entre 1 y 6` (Operadores). Conviene esperar un
poco tras cada tirada para que una sola agitación no dé varios números.
-->

---

## Crea: tu plan

Antes de programar, escribe en una frase qué hará tu proyecto y qué componentes usará:

<div class="pista">

**Mi proyecto** hará … y usará …

</div>

<!--
Revisa el plan antes de que empiecen a programar: que sea concreto y que
se pueda hacer con lo aprendido.
-->

---

## Crea: muéstralo

Cuando funcione, enséñaselo a un compañero o a la clase y explica:

- **cómo funciona** tu programa,
- **qué decisiones** has tomado y por qué.

---

<!-- _class: seccion -->

## **3** Reflexionamos

Comprueba lo que has conseguido

---

## Comprueba lo que sabes

1. ¿Qué valor da el eje **x** con la placa plana?
2. ¿Qué pasa si inclinas la placa **muy poco**?
3. ¿Qué pasa si quitamos el bloque `siguiente disfraz`?
4. ¿Qué cambiarías para que el echidna camine **más deprisa**?

<!--
Respuestas:
1. Alrededor de 0.
2. Nada: no se llega al umbral de 0,5 y el echidna se queda quieto.
3. El echidna se desplaza, pero sin mover las patas: parece que se
   desliza.
4. Sumar más en `sumar a x`, por ejemplo `20` y `-20` en lugar de `10`
   y `-10`.
-->

---

## He conseguido…

<div class="logros">

- Mover el echidna a izquierda y derecha inclinando la placa.
- Moverlo también arriba y abajo con el eje Y (Mejóralo 1).
- Que no se salga de la pantalla (Mejóralo 2).
- Hacerlo saltar con un segundo hilo (Mejóralo 3).
- Que camine más deprisa cuanto más inclino la placa (Mejóralo 4).
- Crear un proyecto propio que se controla con el movimiento de la placa (Crea).

</div>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir los condicionales.
- Conseguido: el juego funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve el reto 3 con los dos hilos y el reto 4
  con la velocidad proporcional, y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

- Sé explicar qué pasa si inclino poco la placa y por qué.
- Sé decir qué valor da el eje x con la placa plana.
- Sé hacer que el echidna camine más deprisa cambiando `sumar a x`.
- Sé explicar qué pasa si quito `siguiente disfraz`.
- Sé explicar qué es un hilo y por qué usamos dos para saltar (Mejóralo 3).

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado marca los que cree haber conseguido.
-->

---

## Comprueba lo que sabes: respuestas

1. Alrededor de 0.
2. Nada: no se llega al umbral de 0,5 y el echidna se queda quieto.
3. El echidna se desplaza, pero sin mover las patas: parece que se desliza.
4. Sumar más en `sumar a x`, por ejemplo `20` y `-20` en lugar de `10` y `-10`.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes usar la placa como mando de videojuego.

Siguiente proyecto: **3.1 Asistente virtual**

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
