Ofrecemos una imagen de pendrive que dispone de un escritorio mínimo con balena etcher en el mismo, desde el cual podemos quemar una imagen guardada en una partición adicional en el mismo disco o incluso compartida por red a través de Windows (esto haría falta documentarlo futuramente). Nos vale con un **pendrive de al menos 32gb** para este cometido. Gracias a este método no necesitaremos sacar nuestro ssd/disco duro del pc a usar.

El proceso será el siguiente: 
1. [Grabaremos la imagen con balena etcher](https://github.com/resadent/rgbuntu-stuff/wiki/Grabando-la-imagen), de la misma forma en que grabaríamos la distro propiamente dicha.
2. Usaremos un software de particionado (en este caso Minitool Partition Wizard) para hacer una partición exfat en el espacio libre de nuestro pendrive, donde copiaremos la imagen.
3. Instalaremos esa imagen desde nuestro pendrive en el ssd o hdd objetivo.

# Preparando el pendrive

Para empezar, tenemos que grabar con balena etcher como ya hemos visto anteriormente en un pendrive la imagen minimal, y creará una partición de 2GB con todo el resto libre. En dicho espacio crearemos una partición exfat. Abrimos el software con nuestro pendrive dentro y veremos algo parecido a lo siguiente:

![](https://i.imgur.com/rf0xXrS.png)

Nótese que tenemos un amplio espacio libre en nuestro disco, podremos estar seguros de cuál es el mismo ya que contendrá una partición de 2GB al inicio, que incluirá nuestro Linux mínimo, y todo el resto estará vacío. Así pues, realizaremos click derecho sobre ese espacio y pulsaremos create:

![](https://i.imgur.com/7luNfhJ.png)

Nos aparecerá un cuadro de diálogo como el que sigue, en el cual tendremos que seleccionar exfat y pondremos la etiqueta que nos venga en gana:
Una vez todo correcto pulsaremos abajo en el panel izquierdo sobre aplicar y en el diálogo que muestra diremos que sí:

![](https://i.imgur.com/VFpXj8W.png)

![](https://i.imgur.com/txHjXTC.png)

Ahora tenemos en el explorador de windows un nuevo dispositivo en el cual podremos copiar con normalidad nuestra imagen de rgbuntu, en formato .img, .img.xz ó .img.gz:

![](https://i.imgur.com/8QgI7Xu.png)

# Iniciando el PC desde el pendrive

**Nota**: La bios de nuestro PC ha de tener habilitado el arranque por USB como primera opción. Para entrar a la BIOS, tenéis que conectar un monitor a vuestro PC, y ese monitor debe ser estándar, a una frecuencia de 31 khz. Si no arranca desde USB, este método no funciona. 

Una vez iniciado veremos este escritorio, y haciendo doble click izquierdo sobre la partición que hemos creado anteriormente la montaremos. Es posible que se nos pida la **contraseña** en este caso, que es **arcade**:

![](https://i.imgur.com/bUY6q0K.png)

Hecho eso hacemos doble click sobre balenaEtcher-.AppImage y veremos la interfaz de Balena (nota: en versiones posteriores el archivo se llama simplemente balena Etcher):

![](https://i.imgur.com/5SXgFMl.png)

Pulsamos flash from drive veremos una ventana como esta:

![](https://i.imgur.com/Pcm5pkq.png)

Nótese que abajo a la izquierda tenemos nuestra unidad montada, solo tendremos que clicarla y hacer doble click sobre la imagen objetivo:

![](https://i.imgur.com/aD6IJaB.png)

Después pulsaremos sobre “select target” en balena, la mayoría de las veces tendremos que pulsar show hidden targets para ver nuestro disco duro, ya que balena hace esto con las unidades que no están montadas sobre usb por seguridad:

![](https://i.imgur.com/C0fAuWN.png)

La unidad PERDERÁ todos sus datos. Por último le damos al botón de flash, y nuestra imagen se grabará. Para salir solo tenemos que pulsar el botón salir de la sesión, tras lo cual veremos un menú que nos permitirá apagar o reiniciar.

![](https://i.imgur.com/Qg9G9wd.png)

**Nota importante**: si se nos pide la **contraseña** en cualquier paso, es **arcade**.