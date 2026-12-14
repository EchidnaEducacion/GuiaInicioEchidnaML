# AGENTS.md

Instrucciones para agentes de IA (Claude Code y similares) que trabajen en este repositorio.

## Qué es este proyecto

**Proyectos de inicio con EchidnaML**: proyectos sencillos con **EchidnaML** y
la placa **EchidnaBlack2**, publicados con [Zensical](https://zensical.org/) como
sitio estático y como PDF. Siguen la misma estrategia (configuración,
scripts y estilos) que el manual de Echidna
(<https://github.com/EchidnaEducacion/manual>); si cambias algo de la
maquetación, comprueba si conviene hacer lo mismo allí.

No es un proyecto de software: es contenido editorial dirigido a docentes y
alumnado que empiezan con la placa.

## Convenciones editoriales

- **Idioma**: español, registro cercano (tuteo al alumnado), términos clave
  en **negrita**.
- **Estructura fija de cada proyecto**: `# N.M Título`, imagen de cabecera,
  `## 1. Qué vamos a hacer`, `### 1.1 Qué vamos a aprender`,
  `### 1.2 Qué vamos a usar` (con `#### Componentes` y
  `#### Programación`) y `## 2. Programamos`, que sigue el ciclo
  Use-Modify-Create: `### 2.1 Replica el ejemplo` (con **Cómo funciona**
  cuando aplica), `### 2.2 Mejóralo` (tres propuestas numeradas, de menos
  a más difícil; el 2.3, el 2.8, el 2.10 y el 2.11 tienen cuatro, como excepción) y `### 2.3 Crea` (ver «Mejóralo y Crea»), y
  `## 3. Reflexionamos` (ver «Reflexionamos»). Mantén este patrón al añadir un
  proyecto.
- **Progresión entre proyectos**: cada proyecto se apoya en los anteriores
  y añade poco cada vez. Al añadir, reordenar o cambiar un proyecto,
  comprueba las dos reglas:
    - **Un componente nuevo por proyecto.** El resto ya se ha usado antes:
      el 2.3 presenta los pulsadores con el LED, que ya se conoce, y el 2.4
      el zumbador con un pulsador. Por eso no se puede adelantar el Timbre
      al Interruptor de luz: presentaría pulsador y zumbador a la vez.
    - **Un concepto computacional nuevo cada vez**, de lo simple a lo
      complejo, y sin que un concepto aparezca antes que lo que necesita.
      Orden actual: secuencia y bucle `por siempre` (2.1), secuencia
      temporizada (2.2), condicional `si` con una entrada (2.3), `si ... si
      no` (2.4), valor de un sensor analógico, evento de tecla y `unir`
      textos (2.5), operador de comparación y umbral (2.6), modo MkMk y
      sonido desde el ordenador (2.7), `repetir`, una variable y dos hilos,
      uno que calcula y otro que muestra (2.8), `si ... si no` dentro de
      otro (2.9), varios `si` con umbrales y coordenadas (2.10). Los dos
      hilos vuelven en el Mejóralo 3 del 2.11. Las variables aparecen antes
      en el Mejóralo 4 del 2.3 y vuelven en los Mejóralo del 2.9 y el 2.11.
      En IA: clasificar textos, imágenes y números (3.1 a 3.3).
    - **Lo que se adelanta, en un Mejóralo avanzado.** El ejemplo del 2.3
      usa dos `si` independientes; al pulsar SR y SL a la vez, el LED se
      enciende y se apaga en cada vuelta. Ese error se usa en la
      predicción («Explícalo tú») y el Mejóralo 3 («¿Quién manda?») lo
      resuelve con un `si` dentro del `si no`, antes de que el `si ... si
      no` se presente en el 2.4. Por eso el 2.3 tiene cuatro Mejóralo: el
      pulsador con memoria pasa a ser el 4.
- **Mejóralo y Crea**: el criterio para repartir los retos es
    - **Mejóralo**: hace mejor **lo mismo** que se ha construido (el mismo
      timbre, el mismo Telesketch); no es otra idea. El reto 3 es para el
      alumnado más avanzado y puede usar componentes o bloques que aún no
      se han visto.
    - **Crea**: amplía lo construido o es una idea nueva. Una frase con el
      reto abierto («Ahora te toca a ti: crea un proyecto propio …», con
      lo que debe usar, por ejemplo el **LED RGB**) y las ideas plegadas
      en `??? ideas "Ver ideas"`, en lista con `*` y sangradas 4 espacios,
      de más fácil a más difícil. Sin Pista ni Ayuda, salvo una pista
      breve dentro de la idea si hace falta. Las ideas no usan lo que aún
      no se ha visto, salvo excepciones decididas por el autor (y
      anotadas en las notas del docente de las diapositivas). Una idea
      «Sigue mejorando …» recoge mejoras que no caben en Mejóralo.
    - **El ejemplo puede quedarse en una parte** para que el Mejóralo 1
      la complete: en 2.10 y 2.11 el ejemplo solo controla el eje X y el
      reto 1 es «Completa el eje Y».
- **Qué vamos a usar (1.2)**: dos subapartados. `#### Componentes`: lista
  de componentes (o frase con lo que se usa en los proyectos con IA),
  imagen de la lupa y avisos de montaje (por ejemplo, el selector MkMk o
  la alimentación de los servos). `#### Programación`: el bloque del
  componente (ver «Bloque del componente»).
- **Pista y Ayuda en «Mejóralo»**: la Pista da información sobre cómo
  hacerlo (un bloque, un valor, una idea) y la Ayuda da la solución
  (captura del programa o ejemplo de EchidnaML). Van plegadas dentro de su
  reto, sangradas 4 espacios bajo el punto de la lista y con el texto 8
  espacios: `??? pista "Ver pista"` y, si la hay, `??? ayuda "Ver ayuda"`
  debajo, para que se intente el reto antes de leerlas. En el PDF se ven,
  en un recuadro «Pista» o «Ayuda».
- **«Explícalo tú» y «Cómo funciona» en «Replica el ejemplo»**: antes de
  probar el programa, el alumnado predice con sus palabras qué hará
  (autoexplicación); después lo prueba y lo compara con la explicación,
  y la ayuda se retira poco a poco:
    - **2.1 Hola Mundo**: «Cómo funciona» visible, sin pregunta (todo es
      nuevo).
    - **2.2, 2.3 y 3.1** (rutina nueva, condicional, paradigma de IA):
      visible, con `**Explícalo tú:** antes de probarlo, di con tus
      palabras qué crees que hará el programa. Después pruébalo, lee cómo
      funciona y compara.` delante. Excepción en el 2.3: tras «qué hará el
      programa» se añade «: al pulsar SR, al pulsar SL y al pulsar **los dos
      a la vez**», para que se prediga el error, y «Cómo funciona» termina
      explicando ese caso.
    - **Desde 2.4, y en 3.2 y 3.3** (la estructura ya se ha visto): bajo
      el título, una frase corta con lo que hay que construir
      («Construye este programa, que …»); la captura; visible, **solo lo
      que no se deduce del programa** (un dato del sensor, un umbral, un
      límite de un bloque, algo que se ve al probarlo); `**Explícalo tú:**
      antes de probarlo, di con tus palabras qué crees que hará el
      programa. Después pruébalo, abre la explicación y compara.`; y la explicación plegada,
      `??? explicacion "Ver cómo funciona"`, con el texto sangrado 4
      espacios (sin el título «**Cómo funciona**:»). Si la frase que había
      bajo el título explicaba el programa, va tal cual dentro del
      plegable. En el PDF se ve, en un recuadro «Cómo funciona».
    - En las diapositivas, el contenido no cambia; las notas de «Cómo
      funciona» empiezan con «Antes de enseñar esta diapositiva, pide a la
      clase que diga con sus palabras qué cree que hará el programa;
      después, pruébalo y compáralo con la explicación.» (desde 2.2).
- **Estructura fija de cada proyecto con IA** (sección 3, LearningML): la
  misma, con un apartado nuevo tras el 1, que sigue las fases del manual:
  `## 1. Qué vamos a hacer` (con 1.1 y 1.2), `## 2. Entrenamos el modelo`
  (`### 2.1 Entrenar: clases y ejemplos`, `### 2.2 Aprender`,
  `### 2.3 Probar`, que incluye volver a entrenar si no clasifica bien),
  y `## 3. Programamos`, con `### 3.1 Replica el ejemplo` (con
  **Cómo funciona**, incluida la comprobación de confianza) y
  `### 3.2 Mejóralo` y `### 3.3 Crea` (un modelo propio del mismo tipo de
  datos: texto, imágenes o números), y `## 4. Reflexionamos`.
  En el 1.2, el bloque que se
  presenta es el de LearningML que introduce el proyecto. Cómo abrir
  LearningML y su entorno se explica una sola vez en `docs/03-ia/index.md`.
- **Reflexionamos** (`## 3.` o `## 4.` en IA; aquí, `N`; hasta el
  08/12/2026 se llamaba «Evaluación»): sale de la fase Reflexionamos de
  las diapositivas (pantalla naranja con el subtítulo «Comprueba lo que
  has conseguido»). `### N.1 Comprueba lo que sabes`: las
  cuatro preguntas y un recuadro `!!! comprueba "Compruébalo"` que dice
  cómo comprobar las respuestas sin mirarlas (haciendo el cambio en
  EchidnaML o buscándolas en el proyecto). `### N.2 He conseguido` y
  `### N.3 Qué he aprendido`, dentro de `<div class="logros" markdown="1">`
  (casillas). «Qué he aprendido» son los objetivos del 1.1, uno por
  objetivo y en el mismo orden, redactados como algo **demostrable**
  («Sé explicar qué pasa si quito el bloque `por siempre`»), no como
  sensación; va después de las preguntas para que la autoevaluación se
  apoye en ellas. Al final, las respuestas plegadas,
  `??? respuestas "Ver respuestas de N.1"`, con el mismo texto que las
  notas del docente; en el PDF se ocultan. La rúbrica y los errores
  típicos no pasan a la guía.
- **Bloque del componente**: en `#### Programación`, al final del 1.2, se
  presenta **un único bloque**, el del componente que introduce el proyecto
  (en Timbre, el zumbador y no los pulsadores): una frase con el nombre
  del bloque entre comillas invertidas, su imagen
  `![Bloque ...](../assets/images/bloque-*.svg "Bloque ..."){ .img-bloque }`
  y sus opciones o valores. La explicación sale del apartado «BLOQUE DE
  PROGRAMACIÓN» del manual y la imagen, de Rgraficos (ver «Programas y
  bloques de EchidnaML»).
- **Estructura por secciones**: `1. Introducción` (`docs/01-introduccion.md`),
  `2. Proyectos con EchidnaBlocks` (`docs/02-echidnablocks/`),
  `3. Proyectos con IA` (`docs/03-ia/`, proyectos con LearningML) y
  `4. Licencia` (`docs/04-licencia.md`). Cada sección con proyectos tiene un
  `index.md` (presentación y lista de proyectos) y los proyectos se numeran
  por sección (2.1, 2.2…, 3.1…). El número va en el `nav` y también en el
  `# Título` de la página (`# 2.1 Hola Mundo`, `# 3. Proyectos con IA`), para
  que el índice del PDF salga numerado; si reordenas, renumera ambos.
- **Navegación**: `nav` en `zensical.toml` es la fuente de verdad del orden.
  Si añades, eliminas o reordenas un proyecto, actualiza a la vez `nav`, la
  lista del `index.md` de su sección, la de `docs/index.md` y la del
  `README.md`. Los ficheros de proyecto se nombran `NN-nombre.md` dentro de
  la carpeta de su sección.
- **Enlaces**: los externos a la guía (incluidos el manual de Echidna y la
  guía de Arduino, que son otros sitios) se abren en otra pestaña:
  `[texto](https://...){ target="_blank" rel="noopener" }`. Los internos
  (rutas relativas a otros `.md` de la guía, y el PDF de la propia guía) no
  llevan atributos y se abren en la misma pestaña.
- **Sin emojis**: WeasyPrint no los coloca bien en el PDF (aparecen como un
  punto suelto en el margen superior). No los reintroduzcas.
- **Markdown estricto (Python-Markdown)**: las listas necesitan una línea en
  blanco antes y las listas anidadas 4 espacios de sangría; con 2 o 3
  espacios, o sin línea en blanco, GitHub las muestra bien pero la web y el
  PDF no.
- **Imágenes**: viven en `docs/assets/images/` (sin subcarpetas), siempre en
  local (no enlaces a GitHub), referenciadas con ruta relativa y el `title`
  repitiendo el `alt`:
  `![Descripción](../assets/images/Nombre.png "Descripción")` desde las
  carpetas de sección (`assets/images/...` sin `../` solo en las páginas de
  `docs/`). Ancho explícito
  opcional con `{ width="N" }`. En el PDF, `print.css` limita la altura de
  las imágenes a 95 mm. Están disponibles las clases `.img-row` e
  `.img-text-row` (ver `extra.css`/`print.css`) para poner imágenes en fila.
  Las imágenes de detalle con lupa (`Lupa_*.png`) llevan `{ .img-lupa }`
  para que todas tengan el mismo tamaño reducido (26rem en la web, 100 mm en
  el PDF), y la imagen de cabecera de cada proyecto lleva `{ .img-cabecera }`
  (18rem en la web, 80 mm en el PDF). En el PDF `{ width="N" }` no tiene
  efecto porque `print.css` fija `width: auto`. Los GIF del proceso de
  programación llevan `{ .solo-web }`: se ven en la web y se ocultan en el
  PDF (allí solo saldría el primer fotograma y ya está la captura del
  programa). Captura y GIF van en pestañas (`pymdownx.tabbed`):
  `=== "Programa"` con la captura y `=== "Paso a paso"` con el GIF, con el
  contenido sangrado 4 espacios; en el PDF las pestañas no se ven y solo
  sale la captura.
- **Programas y bloques de EchidnaML**: no son capturas de pantalla. Son
  SVG generados en el repositorio Rgraficos
  (<https://github.com/EchidnaEducacion/Rgraficos>, en local
  `../Rgraficos`) a partir de los `.sb3`: `programa-*.svg` (un programa) y
  `bloque-*.svg` (un bloque suelto), todos a escala 1:1 con EchidnaML, con
  el texto convertido en trazos y fondo transparente. No se editan ni se
  recortan aquí: si falta uno o está mal, se corrige en Rgraficos y se
  vuelve a copiar con su script (`scripts/sustituir-imagenes.mjs`, con la
  correspondencia en `sustituciones/guia-inicio.tsv`).
    - **Variantes**: 2.10 Telesketch y 2.11 Movemos el echidna usan la
      variante de la guía (`programa-*-guia-inicio.svg`, el ejemplo solo con
      el eje X), distinta del ejemplo de EchidnaML.
    - **Programas con dos hilos**: una sola imagen con los dos.
    - **Tamaño**: como están todos a la misma escala, el texto de los
      bloques mide igual en todas las imágenes. No les pongas
      `{ width="N" }` en la guía ni `w:`/`height:` en las diapositivas
      salvo que haga falta (por ejemplo, un programa muy ancho). En la web
      se ven a su tamaño (`.img-bloque` sin reducir); en el PDF,
      `scripts/build_pdf.py` los dibuja a 0,211 mm por unidad y solo
      reduce los que no caben en 170 mm de ancho y 130 mm (programas) o
      95 mm (bloques) de alto; en las diapositivas, `tema-echidna.css`
      amplía los bloques y hace que los programas ocupen el hueco
      disponible.
    - **Solo lo compartido**: Rgraficos guarda los recursos que usan
      varios repositorios. Lo que solo usa esta guía (por ejemplo, los
      bloques sueltos de las Ayudas de las diapositivas, `AyudaHolaMundo.png`
      y `AyudaTimbre.png`) se queda aquí. Los programas que solo usa la
      guía se generan a partir del `.sb3` con
      <https://echidna.es/sb3-a-imagenes/> y se guardan directamente en
      `docs/assets/images/`, sin pasar por Rgraficos (por ejemplo,
      `programa-encender-apagar-led-si.svg`, el ejemplo del 2.3).
- **Pseudocódigo** (`SI ... / SI NO ...` y `-->`): siempre en bloque de
  código con ``` ``` ```, 4 espacios por nivel.
- Los marcadores provisionales en mayúsculas (`IMAGEN LUPA ...`,
  `--> GIF ...`, `VIDEO ...`) son contenido pendiente del autor: no los
  elimines ni los inventes.
- **Diapositivas para el docente** (`slides/`, Marp, tema `echidna`): una
  presentación por proyecto, `slides/<sección>/NN-nombre.md` con el mismo
  nombre que el proyecto y `footer` «N.M Título · Proyectos de inicio con
  EchidnaML». Se publican en HTML (versión principal: los GIF se mueven y
  tiene modo presentador con las notas, tecla P) y en PDF (sin GIF ni «Paso
  a paso»): el CI los genera en `diapositivas/<sección>/NN-nombre.html` y
  `.pdf` de GitHub Pages, con las imágenes y fuentes en
  `diapositivas/assets/`, y la web de Echidna los enlaza con una miniatura
  de la portada en
  <https://echidnaeducacion.github.io/docentes/proyectos-inicio-echidnaml/diapositivas/>
  (repo `EchidnaEducacion.github.io`). Al añadir una presentación, añade
  también allí su tarjeta y su miniatura. Estructura
  fija, tomando el piloto `slides/02-echidnablocks/01-hola-mundo.md` como
  plantilla:
    - **Portada** (`_class: portada`, `_footer: "Echidna Educación"`):
      «Proyectos de inicio con EchidnaML», `# N.M Título` e imagen de
      cabecera; el tema pone el logo de EchidnaML y la franja naranja de la
      autoría. Debajo de la imagen, el botón de descarga del PDF de la misma
      presentación:
      `<div class="descarga"><a href="NN-nombre.pdf">Descargar en PDF</a></div>`
      (se ve en el HTML y se oculta en el PDF).
    - **Pantallas naranjas** (`_class: seccion`) para cada fase, con el
      número en negrita y sin punto (`## **1** Qué vamos a hacer`): el tema
      lo pone grande en naranja dentro de una banda blanca. Fases: `1 Qué vamos a hacer`, `2 Programamos`
      (subtítulo «Replica, mejora y crea») y `3 Reflexionamos`.
    - **Pantallas blancas** (`_class: subseccion`) para los subapartados
      de Programamos, como en la guía: `## **2.1** Replica el ejemplo`,
      `## **2.2** Mejóralo` y `## **2.3** Crea`. El tema pone el número y el título en blanco
      en una banda naranja sobre fondo blanco.
    - **1**: El reto, Qué vamos a aprender, Componentes y Programación (el
      único bloque del 1.2, con `.img-bloque`). **2.1**: El programa y Cómo
      funciona. **2.2**: dos diapositivas por reto, la propuesta (solo el
      enunciado) y otra con la ayuda. En los retos 1 y 2 es «Mejóralo N:
      Pista», solo con el recuadro `.pista` («**Pista:** …»). En el 3 la
      Ayuda no es obligatoria: puede ser «Mejóralo 3: Pista», como los
      otros, o «Mejóralo 3: Ayuda», con el recuadro `.pista` encabezado
      «**Ayuda:** …» y debajo la captura de la solución, centrada. Si la
      captura aún no existe, no se pone marcador: se deja como Pista hasta
      tenerla.
      Las Pistas pueden ampliar las de la guía sin llevarlas a ella.
      **2.3**: «Crea: el reto» (el reto y las ideas, una línea cada una;
      en las notas, cómo hacer cada idea y las excepciones), «Crea: tu
      plan» (recuadro `.pista` con «**Mi proyecto** hará … y usará …») y
      «Crea: muéstralo» (cómo funciona y qué decisiones ha tomado).
      **3**: Comprueba lo que sabes (respuestas en las notas), He
      conseguido…, Qué he aprendido (con la misma redacción demostrable que
      la guía) y Comprueba lo que sabes: respuestas, para corregir en
      clase; He conseguido y Qué he aprendido con casillas (`.logros`).
      En las diapositivas, He conseguido termina con la línea del Crea
      («Crear un proyecto propio … (Crea)», que la guía no lleva) y la
      rúbrica Avanzado, con «y crea un proyecto propio».
    - **Proyectos con IA** (`slides/03-ia/`, plantilla
      `slides/03-ia/01-asistente-virtual.md`): cuatro fases, con una nueva
      tras la 1 que sigue el apartado 2 de la guía: `1 Qué vamos a hacer`,
      `2 Entrenamos el modelo` (una diapositiva por fase de LearningML:
      Entrenar: clases y ejemplos, Aprender y Probar, que incluye volver a
      entrenar), `3 Programamos` (con las pantallas blancas `3.1 Replica el
      ejemplo`, `3.2 Mejóralo` y `3.3 Crea`) y `4 Reflexionamos`. En
      Programación va el bloque de LearningML del 1.2 y en Cómo funciona,
      la comprobación de confianza. En el Crea, «tu plan» pide también
      las clases («**Mi proyecto** hará … y mi modelo tendrá las clases
      …») y «muéstralo», las clases, los ejemplos y qué hace el programa
      con la confianza baja.
    - **Introducciones** (`00-introduccion.md`, la primera de cada
      sección): `2. Introducción a EchidnaBlocks` (con EchidnaML y
      EchidnaBlack2, de `docs/01-introduccion.md` y
      `docs/02-echidnablocks/index.md`) y `3. Introducción a LearningML`
      (de `docs/03-ia/index.md`). Misma portada, pantallas naranjas,
      cierre y licencia que los proyectos, pero sin Mejóralo: fases de
      contenido y un `Reflexionamos` corto (subtítulo «Comprueba lo que
      has aprendido», con Comprueba lo que sabes y Qué he aprendido). El cierre lleva al primer proyecto de la sección.
    - **Cierre** (`_class: seccion`): ¡Enhorabuena! y el siguiente proyecto.
    - **Licencia**: la última diapositiva, tras el cierre y sin pantalla
      naranja (`.licencia` con la autoría y el resumen de la CC BY-SA).
    - **Notas** (`<!-- -->`): respuestas, rúbrica y avisos para el docente.
      No salen en el PDF; en el HTML se ven en el modo presentador (y en el
      código). Serán la fuente del documento para el docente.
    - **Clases del tema**: `portada`, `seccion` y `subseccion` (pantallas),
      `dos-columnas` (y `arriba`), `centro`,
      `img-bloque`, `pista`, `logros`, `licencia` y `pendiente` para los
      marcadores `IMAGEN ...` (las mismas reglas que en la guía).
    - **Bloques en el texto**: un bloque escrito entre comillas
      invertidas (`si ¿botón SL pulsado? entonces`) no se corta entre dos
      líneas; el tema lo pasa entero a la siguiente. Si así queda mal,
      reescribe la frase en lugar de partir el bloque.

## Estructura del repositorio

- `zensical.toml`: configuración del sitio y navegación (`nav`).
- `docs/`: contenido Markdown (`index.md` es la página de inicio web y no
  entra en el PDF).
- `docs/assets/images/`, `docs/assets/fonts/` (Exo y Open Sans para el PDF),
  `docs/assets/stylesheets/extra.css` (identidad visual de la web).
- `scripts/guia_nav.py`: recorrido común del `nav`.
- `slides/` (diapositivas Marp, tema `slides/tema-echidna.css`) y
  `package.json` (marp-cli para exportarlas).
- `scripts/build_pdf.py` + `scripts/print.css`: generan
  `site/proyectos-inicio-echidnaml.pdf` uniendo todas las páginas ya construidas
  en un único documento (portada maquetada en HTML, índice con página real
  de secciones y proyectos, un salto de página por sección y por proyecto).
  Requiere `zensical build --clean` previo.
- `.github/workflows/docs.yml`: publicación en GitHub Pages (web, PDF y
  diapositivas en HTML y PDF en `diapositivas/`) al hacer push a `main`.
  `.gitlab-ci.yml`: GitLab Pages (sin PDF ni diapositivas).

## Al empezar a trabajar

Antes de tocar nada, comprueba si alguien del equipo ha subido cambios:

1. `git status`: si hay cambios locales sin confirmar, avisa antes de
   seguir (no hagas `stash` ni descartes nada por tu cuenta).
2. `git fetch --prune` y `git log --oneline HEAD..@{u}` para ver qué hay
   nuevo en `main`.
3. Si hay commits nuevos, `git pull --rebase`; si da conflictos, detente y
   consúltalo.
4. Resume en pocas líneas qué ha llegado a `main` (commits y ficheros).
   Las demás ramas no hace falta revisarlas.

Antes de hacer `push`, repite `git pull --rebase` por si ha llegado algo
durante la sesión.

## Cómo comprobar los cambios

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
zensical build --clean
python scripts/build_pdf.py
```

Revisa la web (`zensical serve`) y el PDF: imágenes visibles, listas bien
formadas y posición correcta en la navegación.

Las diapositivas para el docente (`slides/`, Marp) se ven en VS Code con la
extensión Marp for VS Code (recomendada en `.vscode/`). Para exportarlas hace
falta Node.js (LTS); para el PDF, además, un Chrome o Chromium (`CHROME_PATH`
indica cuál usar; el Chromium de snap falla si está abierto, mejor un
`chrome-headless-shell` instalado con
`npx @puppeteer/browsers install chrome-headless-shell@stable`):

```bash
npm ci
npm run slides:html  # site-slides/<sección>/<proyecto>.html y site-slides/assets/
npm run slides:pdf   # site-slides/<sección>/<proyecto>.pdf
npm run slides       # las dos cosas (es lo que hace el CI)
```

## Licencia

Contenido bajo
[Creative Commons Reconocimiento-CompartirIgual 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
Cualquier contenido nuevo debe ser compatible con esta licencia.
