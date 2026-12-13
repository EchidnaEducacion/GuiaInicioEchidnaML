---
marp: true
theme: echidna
paginate: true
footer: "2.10 Telesketch · Proyectos de inicio con EchidnaML"
---

<!-- _class: portada -->
<!-- _paginate: false -->
<!-- _footer: "Echidna Educación" -->

Proyectos de inicio con EchidnaML

# 2.10 Telesketch

![Telesketch](../assets/images/Telesketch.png)

<div class="descarga"><a href="10-telesketch.pdf">Descargar en PDF</a></div>

<!--
Notas del docente: se presentan el joystick (dos ejes analógicos) y la
extensión Lápiz. Es el primer proyecto con varios `si` seguidos e
independientes, uno por dirección, y con coordenadas del escenario.
-->

---

<!-- _class: seccion -->

## **1** Qué vamos a hacer

El reto, lo que aprenderemos y lo que vamos a usar

---

## El reto

Vamos a convertir la pantalla de EchidnaML en un **Telesketch**, la pizarra mágica que dibuja líneas con dos ruedas.

Usaremos el **joystick** de la placa: al mover la palanca hacia un lado, el **lápiz** dibujará una línea en el escenario en esa misma dirección.

<!--
Pregunta antes de programar: ¿alguien ha usado un Telesketch? ¿Cómo se
dibuja una diagonal con dos ruedas? ¿Y con nuestro joystick?
-->

---

## Qué vamos a aprender

- A utilizar el **joystick** y sus dos ejes: horizontal (**X**) y vertical (**Y**).
- A leer **valores analógicos** entre 0 y 1023.
- A usar la extensión **Lápiz** de EchidnaML para dibujar en el escenario.
- A combinar varios condicionales `si` con **umbrales** (`>` y `<`) para detectar hacia dónde movemos la palanca.
- A mover un objeto por el escenario usando **direcciones** y **coordenadas**.

---

## Componentes

<div class="dos-columnas">
<div>

- **Joystick:** palanca que se mueve en varias direcciones. Tiene dos potenciómetros, uno para cada eje, que indican hacia dónde y cuánto la has desplazado.
- Al **presionar** la palanca funciona como el pulsador **SR**.

</div>
<div>

![Joystick en EchidnaBlack2](../assets/images/Lupa_Joystick.png)

</div>
</div>

---

## Programación

Para leer el joystick usamos el bloque `leer joystick`:

<div class="centro">
<img class="img-bloque" src="../assets/images/bloque-joystick.svg" alt="Bloque leer joystick">
</div>

- Puedes elegir el eje **x** (horizontal) o el eje **y** (vertical).
- Da valores entre **0** y **1023**.

---

## Valores del joystick

<div class="dos-columnas">
<div>

- En **reposo**: alrededor de **512** en los dos ejes.
- **Eje X:** **0** a la izquierda y **1023** a la derecha.
- **Eje Y:** **0** hacia abajo y **1023** hacia arriba.

</div>
<div class="centro">

![height:440px Valores del joystick](../assets/images/valores_joystick.png)

</div>
</div>

<!--
Marcar la casilla junto a `leer joystick` para ver los valores en el
escenario mientras se mueve la palanca. En reposo no siempre da 512
exacto: por eso el programa usa umbrales con margen.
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

Añade la extensión **Lápiz**: pulsa el botón de extensiones (abajo a la izquierda) y elige **Lápiz**.

Al pulsar la **bandera verde**, el lápiz **baja** para dibujar. Después revisamos continuamente el **eje X** del joystick.

Si la palanca está desplazada a un lado, el objeto **apunta** en esa dirección y **avanza 20 pasos**, dibujando una línea.

</div>
<div class="centro">

![Bloques programación Telesketch con el eje X](../assets/images/programa-telesketch-guia-inicio.svg)

</div>
</div>

<!--
El ejemplo solo controla el eje X: completar el eje Y es el Mejóralo 1.
Empezar en el centro con la pizarra limpia es el Mejóralo 2 (condiciones
iniciales); borrar el dibujo y volver al centro con SR, el Mejóralo 3.
-->

---

## Cómo funciona

```
SI el eje x es mayor de 900 (derecha):
    --> Apunta en dirección 90 y avanza 20 pasos.
SI el eje x es menor de 100 (izquierda):
    --> Apunta en dirección -90 y avanza 20 pasos.
```

En **reposo** (unos 512) no se cumple ninguna condición: el lápiz no se mueve.

<!--
Antes de enseñar esta diapositiva, pide a la clase que diga con sus
palabras qué cree que hará el programa; después, pruébalo y compáralo con
la explicación.

Los valores 900 y 100 son los umbrales. El bloque `esperar 0.3
segundos` evita que el lápiz se mueva demasiado rápido.

Errores típicos:
- No añadir la extensión Lápiz: no aparecen sus bloques.
- Olvidar `bajar lápiz`: el objeto se mueve pero no dibuja.
- Confundir la dirección (90 a la derecha y -90 a la izquierda).
-->

---

<!-- _class: subseccion -->

## **2.2** Mejóralo

Cuatro retos, de menos a más difícil

---

## Mejóralo 1: Completa el eje Y

Completa el programa para que el lápiz también **suba y baje** con la palanca del joystick.

---

## Mejóralo 1: Pista

<div class="pista">

**Pista:** copia los dos `si` del eje X y cambia el eje a `y`. Hacia arriba, el lápiz apunta en dirección `0`, y hacia abajo, en dirección `180`.

</div>

<!--
Errores típicos: dejar el eje x en los `si` copiados o confundir las
direcciones (0 arriba y 180 abajo).
-->

---

## Mejóralo 2: Condiciones iniciales

Cada vez que pulsas la **bandera verde**, el lápiz empieza donde se quedó y el dibujo anterior sigue en el escenario.

Haz que, al empezar, el lápiz **vaya al centro** (`x: 0`, `y: 0`), se **borre el dibujo** y se fijen el **grosor** y el **color** del lápiz.

<!--
Son las condiciones iniciales del programa: lo que se prepara al
empezar para que funcione siempre igual, sin depender de cómo quedó la
vez anterior.
-->

---

## Mejóralo 2: Pista

<div class="pista">

**Pista:** antes de `bajar lápiz`, añade `ir a x: 0 y: 0`, `borrar todo`, `fijar tamaño de lápiz a` y `fijar color de lápiz a`. Pon `borrar todo` después de `ir a`: así se borra también la línea que dibuja el lápiz al volver al centro.

</div>

<!--
Si `borrar todo` va antes de `ir a`, queda una línea desde donde se quedó
el lápiz hasta el centro, porque el lápiz sigue bajado de la vez
anterior.
-->

---

## Mejóralo 3: Borra la pizarra

Haz que al **presionar el joystick** (pulsador **SR**) se **borre el dibujo** y el lápiz **vuelva al centro** del escenario.

---

## Mejóralo 3: Pista

<div class="pista">

**Pista:** dentro del `por siempre`, añade un `si ¿botón SR pulsado? entonces` con `ir a x: 0 y: 0` y `borrar todo`, como en el Mejóralo 2.

</div>

---

## Mejóralo 4: Levanta el lápiz

Haz que, mientras mantengas pulsado **SL**, el lápiz **se levante** y puedas moverte **sin dibujar**, para empezar otro trazo en otro sitio.

Al soltarlo, vuelve a bajar.

---

## Mejóralo 4: Pista

<div class="pista">

**Pista:** añade un `si ¿botón SL pulsado? entonces ... si no` con `subir lápiz` en el `si` y `bajar lápiz` en el `si no`, como en el timbre (2.4).

</div>

<!--
Para ir más allá: que una pulsación suba el lápiz y otra lo baje. Hace
falta una variable que recuerde si el lápiz está subido y
`esperar hasta que no ¿botón SL pulsado?`, como en el pulsador con
memoria (Mejóralo 4 de 2.3).
-->

---

<!-- _class: subseccion -->

## **2.3** Crea

Tu propio proyecto con lo que has aprendido

---

## Crea: el reto

Crea un proyecto propio en el que el **joystick** controle algo usando **umbrales**.

Algunas ideas, por si te sirven:

- **Sigue mejorando el Telesketch:** cambia el color del lápiz (y del LED RGB) o borra el dibujo al agitar la placa.
- **Laberinto:** mueve un objeto por un laberinto; si toca la pared, vuelve al inicio.

<!--
Reto abierto: lo propones tú cuando haya tiempo. En la guía
solo aparecen el reto y las ideas (plegadas); el plan y el muéstralo se
trabajan con estas diapositivas. Sin Pista ni Ayuda. Las ideas son un
punto de partida, no una obligación; vale cualquier proyecto en el que
el joystick controle algo con umbrales.

«Sigue mejorando el Telesketch»:
- Colores: SR y SL ya se usan en los Mejóralo 3 y 4, así que el
  alumnado elige con qué cambia el color (una tecla del teclado, por
  ejemplo). Con `fijar color de lápiz a` y el mismo color en
  `LED R G B`; para encontrar los valores, el selector de colores de
  2.8. Para alternar entre varios colores hace falta una variable que
  cuente las pulsaciones.
- Borrar agitando: usa el acelerómetro, que se presenta en 2.11. Con un
  movimiento brusco, `leer acelerómetro` eje `z` pasa de 1,5 (el mismo
  umbral que en 2.11); después, `ir a x: 0 y: 0` y `borrar todo`.

«Laberinto» necesita el bloque `¿tocando …?` (o `¿tocando el color …?`),
que aparece en el Mejóralo 3 de 2.11.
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

1. ¿Qué valores da el joystick en **reposo**?
2. ¿Qué valor da el eje **x** con la palanca a la **izquierda**?
3. ¿Por qué usamos los umbrales **900** y **100**, y no 512?
4. ¿Qué pasa si quitamos el bloque `bajar lápiz`?

<!--
Respuestas:
1. Alrededor de 512 en los dos ejes.
2. Un valor cercano a 0.
3. Porque en reposo el valor no es exactamente 512 y varía un poco: con
   margen, el lápiz solo se mueve cuando desplazamos la palanca.
4. El objeto se mueve, pero no dibuja.
-->

---

## He conseguido…

<div class="logros">

- Dibujar líneas horizontales moviendo el joystick.
- Dibujar en las cuatro direcciones con el eje Y (Mejóralo 1).
- Empezar siempre en el centro, con el dibujo borrado y el grosor y el color de lápiz que elijo (Mejóralo 2).
- Borrar el dibujo presionando el joystick (Mejóralo 3).
- Levantar el lápiz con SL para moverme sin dibujar (Mejóralo 4).
- Crear un proyecto propio que se controla con el joystick (Crea).

</div>

<!--
Rúbrica orientativa:
- En proceso: necesita ayuda para construir los condicionales o
  configurar el lápiz.
- Conseguido: el Telesketch funciona y resuelve los retos 1 y 2.
- Avanzado: además, resuelve los retos 3 y 4 y crea un proyecto propio.
-->

---

## Qué he aprendido

<div class="logros">

- Sé decir qué eje cambia al mover la palanca a izquierda y derecha, y cuál arriba y abajo.
- Sé decir qué valores da el joystick en reposo y en los extremos.
- Sé explicar qué hace el bloque `bajar lápiz` y qué pasa si lo quito.
- Sé explicar por qué usamos los umbrales 900 y 100, y no 512.
- Sé mover el objeto en las cuatro direcciones con la palanca.

</div>

<!--
Son los objetivos de «Qué vamos a aprender» redactados como algo que el
alumnado puede demostrar, no como una sensación. Va después de «Comprueba
lo que sabes» para que la autoevaluación se apoye en las preguntas. El
alumnado marca los que cree haber conseguido.
-->

---

## Comprueba lo que sabes: respuestas

1. Alrededor de 512 en los dos ejes.
2. Un valor cercano a 0.
3. Porque en reposo el valor no es exactamente 512 y varía un poco: con margen, el lápiz solo se mueve cuando desplazamos la palanca.
4. El objeto se mueve, pero no dibuja.

<!--
Las mismas respuestas que en la guía («Ver respuestas de 3.1»). Antes de
mostrarlas, que el alumnado las compruebe como indica «Compruébalo» en la
guía.
-->

---

<!-- _class: seccion -->

## ¡Enhorabuena!

Ya sabes dibujar en la pantalla con el joystick.

Siguiente proyecto: **2.11 Movemos el echidna**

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
