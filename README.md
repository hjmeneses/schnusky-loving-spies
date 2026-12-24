# Schnusky Loving Spies for OBS

*Gun-barrel intro, blood drip and silhouette titles for OBS.*

Shaders para **OBS Studio** inspirados en las intros clásicas de películas de espías: la toma a través del cañón de una pistola, la sangre que escurre desde arriba y los créditos con siluetas sobre tinta líquida.

*[English below](#english)*

<sub>Las animaciones de este README son simulaciones aproximadas de los shaders con una figura de ejemplo; en OBS algunos detalles varían. / The animations are approximate simulations of the shaders.</sub>

## Requisitos

- OBS Studio
- Plugin [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter)

## Shaders

| Archivo | Qué hace |
|---|---|
| `canon.shader` | La secuencia completa del cañón: un punto blanco cruza la pantalla dejando sombras, se abre y deja ver la fuente dentro del cañón estriado, que se desliza al centro, escurre sangre, la boca se cierra y al final se abre a pantalla completa. |
| `sangre.shader` | Solo la cortina de sangre: chorros que crecen cada uno a su ritmo con gota en la punta, orilla que ondula y gotas que caen. Sirve como transición sobre cualquier fuente; puede quedarse cubriendo o escurrir y salir por abajo. |
| `sangre-transicion.shader` | La misma sangre como **transición** de escena: cubre la escena actual, cambia a la nueva mientras todo está cubierto y escurre por abajo. |
| `titulos.shader` | Fondo de tinta líquida (negro, rojo y dorado) con la fuente convertida en silueta, resplandor en el contorno y caleidoscopio opcional. |

## Instalación

1. Descarga los archivos `.shader` (o clona el repo).
2. En OBS, clic derecho sobre la fuente o escena → **Filtros** → **+** → **User-defined shader**.
3. Activa **Load shader text from file** y elige el archivo `.shader`.
4. Ajusta los parámetros.

## Cañón (`canon.shader`)

![Puntos blancos, el cañón estriado sigue a la figura, escurre la sangre y la boca se abre a pantalla completa](images/canon.gif)

Aplícalo a la fuente que debe verse dentro del cañón (tu cámara o la escena completa). Si la fuente tiene transparencia, por ejemplo una cámara con quitado de fondo, dentro de la boca se ve sobre blanco como en el clásico; el color se cambia en **Fondo dentro de la boca**.

| Progreso | Qué pasa |
|---|---|
| 0–24 % | Un punto blanco, del tamaño de la boca cerrada, cruza la pantalla de izquierda a derecha. Va dejando sombras fijas iguales a él; cada una se apaga en 50 ms cuando deja la siguiente |
| 24–32 % | Al tocar la orilla derecha, la última sombra se apaga y el punto se ensancha hasta el Radio de la boca: adentro la fuente, afuera el cañón |
| 30–55 % | El cañón se desliza hasta el centro, como si siguiera a la fuente |
| 32–60 % | El cañón gira y se bambolea |
| 60–76 % | Escurre la sangre |
| 76–88 % | El cañón cae y tiembla; la boca se cierra |
| 88–97 % | El círculo se abre a pantalla completa (o funde a negro) |

| Parámetro | Efecto |
|---|---|
| Reproducir en bucle | Repite la secuencia sola. Apágalo para controlar el Progreso a mano o con el script |
| Duración | Segundos que dura la secuencia completa |
| Centro X/Y, Radio de la boca | A dónde llega la boca del cañón y qué tan grande es |
| Tamaño del punto y de la boca cerrada | Un solo control para los dos: el punto del inicio y el círculo al que se cierra la boca después de la sangre, en % del Radio de la boca (40 por defecto) |
| Punto blanco / Sombras del punto | El punto que cruza al inicio y cuántas sombras deja, repartidas a lo ancho (0 = ninguna) |
| Estrías / Torsión / Giro | Número de estrías, cuánto se tuercen en espiral y velocidad de giro |
| Profundidad | Contraste de los anillos de maquinado y oscurecimiento hacia la orilla |
| Acabado del metal | Pulido, cepillado a lo largo (las rayas siguen las estrías) o cepillado circular (anillos de torno). Con giros rápidos el circular se ve más firme |
| Fuerza del cepillado / Grosor de las rayas | Qué tan suave o marcado se ve el rayado (0 = pulido, 0.2 apenas se nota, 0.5 por defecto, 1 muy rayado) y el ancho de las rayas en px |
| Bamboleo | Cuánto se mueve el cañón como si siguiera a alguien |
| Sangre / Opacidad / Largo / Ancho de los chorros | La cortina roja de la mitad de la secuencia. Con opacidad menor a 1 la fuente se transparenta a través de la sangre. El ancho cambia el grosor de los chorros y las gotas (y qué tan separados están) |
| Movimiento de la sangre | Qué tanto ondula, se arrastra y gotea (0 = quieta) |
| Fusión de la sangre | Cómo se mezcla la sangre con lo que hay debajo, como en Photoshop (ver abajo) |

![El metal pulido, cepillado a lo largo con fuerza 0.2 y 0.5, y cepillado circular](images/acabados.jpg)

<sub>Pulido, cepillado a lo largo con fuerza 0.2 y 0.5, y cepillado circular. El cepillado cuesta el doble que el pulido: 1.0 ms por cuadro contra 0.5, a 1080p en una GTX 1650 Ti.</sub>

## Sangre (`sangre.shader`)

![La sangre cubre la escena y escurre hacia abajo dejándola limpia](images/sangre.gif)

<sub>Con <b>Escurrir al final</b> activado.</sub>

| Parámetro | Efecto |
|---|---|
| Duración / Progreso | Igual que en el cañón |
| Opacidad | 1 tapa la fuente por completo; con menos, se transparenta |
| Largo / Ancho de los chorros | Qué tanto se adelantan los chorros al resto y qué tan gruesos son |
| Variación (semilla) | Cambia el dibujo de los chorros |
| Movimiento | Qué tanto ondula la orilla, se arrastran las puntas y caen gotas sueltas (0 = quieta). Sigue vivo aunque detengas el Progreso |
| Escurrir al final | La sangre sigue bajando y sale por abajo, dejando la fuente limpia |
| Dirección | Hacia dónde corre el líquido, en grados: 0 = cae, 90 = a la derecha, 180 = sube, 270 = a la izquierda; cualquier valor intermedio va en diagonal. Los chorros, las gotas que se desprenden y el escurrido siguen esa dirección, así que sirve para cualquier líquido (o para terror: sangre que sube) |
| Fusión de la sangre | Cómo se mezcla la sangre con la fuente (ver abajo) |

### Fusión de la sangre

Todos los shaders con sangre tienen los mismos métodos de fusión, con las fórmulas de Photoshop:

| Modo | Cómo se ve |
|---|---|
| Normal | Sangre sólida que tapa lo de abajo |
| Multiplicar | Mancha translúcida: lo claro se tiñe de rojo, lo oscuro casi no cambia |
| Oscurecer | Parecido a Multiplicar, pero solo oscurece donde la sangre es más oscura |
| Subexponer color | Muy contrastado: lo claro queda rojo intenso, el resto casi negro |
| Superponer / Luz suave | Tinte rojizo suave que respeta luces y sombras |
| Luz fuerte | Como Normal en las sombras, pero las zonas claras quedan rojo vivo |
| Color | Pinta de rojo conservando la luz de la fuente |
| Trama (Screen) | Solo aclara: un brillo rojizo que se nota en lo oscuro y desaparece en lo claro. Con un color de sangre más claro se ve más |

### Como transición de escena (`sangre-transicion.shader`)

Es la misma sangre, pero como **transición**, no como filtro: se dispara sola al cambiar de escena. Baja sobre la escena actual hasta cubrirla, cambia a la escena nueva mientras todo está cubierto y escurre por abajo dejando ver la nueva.

1. En el panel **Transiciones de escena** → **+** → **User-defined shader**.
2. **Load shader text from file** y elige `sangre-transicion.shader`.
3. Pon una duración de 2–4 s.

Tiene los mismos parámetros que `sangre.shader`, menos Progreso, Duración y Escurrir al final (como transición siempre escurre). Agrega **Tiempo cubierta a la mitad**: qué parte de la transición se queda la pantalla cubierta antes de escurrir (10 % por defecto). Con una fusión distinta de Normal u Opacidad menor a 1 se nota el cambio de escena debajo de la sangre; ahí conviene subir ese tiempo, porque el cambio se funde dentro de él.

## Títulos con siluetas (`titulos.shader`)

![Tinta líquida roja y dorada con la figura y el texto convertidos en silueta](images/titulos.gif)

La silueta sale de la **transparencia** de la fuente: funciona mejor con una cámara con quitado de fondo, chroma key o un PNG. Si tu fuente no tiene transparencia, activa **Silueta por brillo** y ajusta el umbral.

| Parámetro | Efecto |
|---|---|
| Color del fondo / dorado / rojo | Paleta de la tinta líquida |
| Escala / Velocidad del fondo | Tamaño y velocidad de los remolinos |
| Caleidoscopio | Número de gajos espejados (0 = apagado) y su giro |
| Relleno de silueta | 0 = color sólido; 1 = el fondo en negativo dentro de la figura |
| Resplandor del contorno | Brillo dorado alrededor de la silueta |
| Mezcla con la fuente original | Deja ver la imagen real por encima del efecto |

## Disparar la intro con un hotkey (script)

Por sí solo, el shader solo puede correr en bucle porque no sabe cuándo "empieza" la intro. `intro-control.lua` apaga el bucle y mueve el Progreso de 0 a 100 en la duración del filtro.

1. **Herramientas → Scripts → +** y elige `intro-control.lua`.
2. En **Filtro de intro** elige tu filtro de cañón o sangre (si no aparece, **Actualizar lista**).
3. Presiona **Reproducir**, o asigna un atajo en **Configuración → Atajos de teclado → Reproducir intro (obs-loving-spies)**.

No está afiliado ni respaldado por ninguna franquicia de cine.

## macOS y Linux

En macOS y Linux, OBS dibuja con OpenGL en lugar de Direct3D, y obs-shaderfilter traduce cada shader a GLSL al cargarlo. Algunas cosas que Direct3D acepta fallan en esa traducción, por ejemplo conversiones al estilo de C como `(float)x` o `pow` de un vector con un exponente que no es vector.

Por eso cada shader de este repo se revisó sin abrir OBS por los dos caminos: con el mismo analizador de efectos de libobs y la misma traducción a GLSL que hace OBS, compilando el resultado con glslang (el compilador de referencia de OpenGL), y con el compilador de Direct3D de Microsoft. Todos compilan en los dos. Además se cargaron en OBS 33 real, sin abrir su ventana: un programa pequeño usa la misma libobs que OBS, carga obs-shaderfilter y crea el filtro con cada shader. Se probó en OpenGL y en Direct3D en Windows (tarjeta NVIDIA) y en OpenGL con Mesa en Ubuntu 26.04 (WSL). Todos cargan sin errores en los tres. Como control, versiones con los errores de arriba (`(float)x`, `pow` de vector) fallan en los tres, así que la revisión sin OBS da el mismo resultado que OBS.

Falta probarlos en una Mac; si algo se ve distinto ahí, abre un issue.

---

## English

Shaders for **OBS Studio** inspired by the classic spy-film intros: the shot through a gun barrel, the blood running down from the top, and the credits with silhouettes over liquid ink.

<sub>The animations in this README are approximate simulations of the shaders with a sample figure; in OBS some details vary.</sub>

### Requirements

- OBS Studio
- [obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) plugin

### Shaders

English versions, with English labels and comments, are in the [`en/`](en) folder; the Spanish originals are in the root, with the same code.

| File (English / Spanish) | What it does |
|---|---|
| `en/gun-barrel.shader` / `canon.shader` | The full gun-barrel sequence: a white dot crosses the screen leaving shadows, opens up to show the source inside the rifled barrel, which glides to the centre, blood runs down, the aperture closes and finally opens to full screen. |
| `en/blood.shader` / `sangre.shader` | Just the blood curtain: drips that grow each at its own pace with a drop at the tip, a rippling edge and falling drops. Works as a transition over any source; it can stay covering or drain out the bottom. |
| `en/blood-transition.shader` / `sangre-transicion.shader` | The same blood as a scene **transition**: it covers the current scene, switches to the new one while everything is covered and drains out the bottom. |
| `en/silhouette-titles.shader` / `titulos.shader` | Liquid-ink background (black, red and gold) with the source turned into a silhouette, a glow on the outline and an optional kaleidoscope. |

### Installation

1. Download the `.shader` files (or clone the repo).
2. In OBS, right-click the source or scene → **Filters** → **+** → **User-defined shader**.
3. Turn on **Load shader text from file** and pick the `.shader` file.
4. Adjust the parameters.

### Gun barrel (`en/gun-barrel.shader`)

![White dots, the rifled barrel follows the figure, the blood runs down and the aperture opens to full screen](images/canon.gif)

Apply it to the source that should show inside the barrel (your camera or the whole scene). If the source has transparency, for example a camera with background removal, inside the aperture it shows over white like in the classic; change the colour in **Background inside the aperture**.

| Progress | What happens |
|---|---|
| 0–24 % | A white dot, the size of the closed aperture, crosses the screen from left to right. It leaves still shadows identical to itself; each one fades in 50 ms as it leaves the next |
| 24–32 % | When it touches the right edge, the last shadow fades and the dot widens to the Aperture radius: the source inside, the barrel outside |
| 30–55 % | The barrel glides to the centre, as if following the source |
| 32–60 % | The barrel spins and sways |
| 60–76 % | The blood runs down |
| 76–88 % | The barrel drops and shakes; the aperture closes |
| 88–97 % | The circle opens to full screen (or fades to black) |

| Parameter | Effect |
|---|---|
| Loop playback | Repeats the sequence on its own. Turn it off to drive the Progress by hand or with the script |
| Sequence duration | Seconds the whole sequence lasts |
| Center X/Y, Aperture radius | Where the barrel's aperture ends up and how big it is |
| Dot and closed aperture size | One control for both: the dot at the start and the circle the aperture closes to after the blood, in % of the Aperture radius (40 by default) |
| White dot at the start / Dot shadows | The dot that crosses at the start and how many shadows it leaves, spread across the width (0 = none) |
| Barrel grooves / Groove twist / Barrel spin | Number of grooves, how much they twist in a spiral and spin speed |
| Depth | Contrast of the machining rings and darkening toward the edge |
| Metal finish | Polished, brushed lengthwise (the scratches follow the grooves) or brushed in circles (lathe rings). In fast spins the circular one looks steadier |
| Brushing strength / Scratch width | How soft or marked the scratches look (0 = polished, 0.2 barely shows, 0.5 by default, 1 heavily scratched) and their width in px |
| Sway | How much the barrel moves as if following someone |
| Blood / Blood opacity / Drip length / Drip width | The red curtain in the middle of the sequence. With opacity below 1 the source shows through the blood. The width changes the thickness of the drips and drops (and how far apart they are) |
| Blood motion | How much it ripples, crawls and drips (0 = still) |
| Blood blend mode | How the blood mixes with what is underneath, like in Photoshop (see below) |

![The metal polished, brushed lengthwise at strength 0.2 and 0.5, and brushed in circles](images/acabados.jpg)

<sub>Polished, brushed lengthwise at strength 0.2 and 0.5, and brushed in circles. Brushing costs twice as much as polished: 1.0 ms per frame against 0.5, at 1080p on a GTX 1650 Ti.</sub>

### Blood (`en/blood.shader`)

![The blood covers the scene and drains down, leaving it clean](images/sangre.gif)

<sub>With <b>Drain at the end</b> on.</sub>

| Parameter | Effect |
|---|---|
| Duration / Progress | Same as in the gun barrel |
| Opacity | 1 covers the source completely; lower, it shows through |
| Drip length / Drip width | How far the drips run ahead of the rest and how thick they are |
| Variation (seed) | Changes the pattern of the drips |
| Motion | How much the edge ripples, the tips crawl and loose drops fall (0 = still). It stays alive even if you stop the Progress |
| Drain at the end | The blood keeps running down and leaves through the bottom, leaving the source clean |
| Direction | Which way the liquid runs, in degrees: 0 = falls, 90 = to the right, 180 = rises, 270 = to the left; any value in between goes diagonally. The drips, the drops that break off and the draining follow that direction, so it works for any liquid (or for horror: blood that rises) |
| Blood blend mode | How the blood mixes with the source (see below) |

#### Blood blend mode

All the shaders with blood have the same blend modes, with Photoshop's formulas:

| Mode | How it looks |
|---|---|
| Normal | Solid blood that covers what is underneath |
| Multiply | Translucent stain: light areas turn red, dark ones barely change |
| Darken | Similar to Multiply, but it only darkens where the blood is darker |
| Color burn | Very contrasted: light areas turn deep red, the rest almost black |
| Overlay / Soft light | Soft reddish tint that respects highlights and shadows |
| Hard light | Like Normal in the shadows, but light areas turn bright red |
| Color | Paints red while keeping the source's light |
| Screen | Only lightens: a reddish glow that shows in the dark and disappears in the light. With a lighter blood colour it shows more |

#### As a scene transition (`en/blood-transition.shader`)

It is the same blood, but as a **transition**, not a filter: it fires by itself when you change scenes. It runs down over the current scene until it covers it, switches to the new scene while everything is covered and drains out the bottom, revealing the new one.

1. In the **Scene Transitions** panel → **+** → **User-defined shader**.
2. **Load shader text from file** and pick `en/blood-transition.shader`.
3. Set a duration of 2–4 s.

It has the same parameters as `en/blood.shader`, minus Progress, Duration and Drain at the end (as a transition it always drains). It adds **Covered time in the middle**: what part of the transition the screen stays covered before draining (10 % by default). With a blend mode other than Normal or Opacity below 1 the scene switch shows under the blood; then raise that time, because the switch is faded within it.

### Silhouette titles (`en/silhouette-titles.shader`)

![Red and gold liquid ink with the figure and the text turned into a silhouette](images/titulos.gif)

The silhouette comes from the source's **transparency**: it works best with a camera with background removal, chroma key or a PNG. If your source has no transparency, turn on **Silhouette by brightness** and adjust the threshold.

| Parameter | Effect |
|---|---|
| Background color / Gold color / Red color | Palette of the liquid ink |
| Background scale / Background speed | Size and speed of the swirls |
| Kaleidoscope / Kaleidoscope spin | Number of mirrored slices (0 = off) and their spin |
| Silhouette fill | 0 = solid colour; 1 = the background in negative inside the figure |
| Outline glow | Golden glow around the silhouette |
| Mix with the original source | Lets the real image show over the effect |

### Playing the intro with a hotkey (script)

On its own, the shader can only loop, because it does not know when the intro "starts". `en/intro-control.lua` turns the loop off and moves the Progress from 0 to 100 over the filter's duration.

1. **Tools → Scripts → +** and pick `en/intro-control.lua`.
2. In **Intro filter** pick your gun-barrel or blood filter (if it is not there, **Refresh list**).
3. Press **Play**, or bind a hotkey in **Settings → Hotkeys → Play intro (obs-loving-spies)**.

Not affiliated with or endorsed by any film franchise.

### macOS and Linux

On macOS and Linux, OBS draws with OpenGL instead of Direct3D, and obs-shaderfilter translates each shader to GLSL when it loads it. Some things Direct3D accepts fail in that translation, such as C-style casts like `(float)x` or `pow` of a vector with a non-vector exponent.

So every shader in this repo was checked without opening OBS, both ways: with the same libobs effect parser and the same GLSL translation OBS performs, compiling the result with glslang (the OpenGL reference compiler), and with Microsoft's Direct3D compiler. They all compile on both. They were also loaded in real OBS 33 without opening its window: a small program uses the same libobs as OBS, loads obs-shaderfilter and creates the filter with each shader. This ran on OpenGL and Direct3D on Windows (NVIDIA card) and on OpenGL with Mesa on Ubuntu 26.04 (WSL). All of them load without errors on all three. As a control, versions with the mistakes above (`(float)x`, vector `pow`) fail on all three, so the check without OBS gives the same result as OBS.

They still need a try on a Mac; if something looks different there, please open an issue.

## License

MIT
