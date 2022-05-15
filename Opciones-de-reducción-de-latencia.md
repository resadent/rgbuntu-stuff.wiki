Las técnicas usadas para reducir la latencia en los sistemas que utililizan retroarch son las que siguen: frame delay, runahead y hard gpu sync. Conceptos previos: un videojuego es computado como una serie de imágenes (**cuadros**) que juntos dan la sensación de movimiento. Además, los videojuegos responden a las **entradas** (pulsaciones) que les enviamos. La idea de estas opciones es reducir el tiempo de respuesta entre la pulsación y la imagen en pantalla.

# Frame Delay (retraso de cuadro). Por defecto: 1. Impacto: moderado.
**Por defecto: 1. Impacto: moderado.**
Esta característica retrasa el inicio del cómputo de cada cuadro de nuestro videojuego, de forma que la entrada del mando o teclado es más próxima al momento en que es computado el cuadro en pantalla. Dependiendo del sistema y del PC de dispongamos, podremos asignar un valor de entre 0 y 15. El valor óptimo en este sentido es el máximo que nos permita jugar sin ralentizaciones. Cada número adicional impactará en el rendimiento del procesador (CPU).

# Runahead (cómputo adelantado). Por defecto: 2 (sistemas 2D), 0 (sistemas 3D). Impacto: alto.
**Por defecto: 2 (sistemas 2D), 0 (sistemas 3D). Impacto: alto.**
Esta técnica consiste en computar varios cuadros a la vez, de forma que cuando pulsamos un botón, el juego se saltará el número de cuadros especificado. Gracias a ella podremos saltarnos varios cuadros del videojuego, si éste por diseño tiene varios cuadros de retraso para cada entrada de mando. Cada valor adicional **duplica el uso de recursos** (especialmente procesador) de nuestro sistema (**1 = 2x, 2 = 4x, 3 = 6x**...). El valor óptimo será aquel que nos permita jugar sin ralentizaciones y que no rompa la lógica del juego.

# Hard GPU Sync (sincronía estricta de GPU). Por defecto: OFF (apagado). Impacto: moderado.
**Por defecto: OFF (apagado). Impacto: moderado.**
Esta opción fuerza una sincronización más estricta entre la CPU y la GPU, especialmente cuando se usa sincronía vertical (activada por defecto). Puede reducir la latencia notablemente. Activarla aumenta el consumo de procesador (CPU).

Estas opciones se pueden modificar en el menú de Retroarch (F1 cuando se ejecuta algún núcleo del mismo) bajo el menú Settings -> Latency. Para salvar los cambios, se ha de guardar con la opción "Save Core Override".

(en construcción, falta añadir imágenes)