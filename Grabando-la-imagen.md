Para este cometido usaremos [Balena Etcher](https://www.balena.io/etcher/). Descargaremos el software y lo instalaremos, una vez abierto veremos una ventana como esta:

![](https://i.imgur.com/ZQcg0BZ.png)

Para introducir nuestro disco ssd ó hdd a nuestro pc y grabar la imagen, necesitaremos un adaptador sata a usb, al estilo de este:

![](https://i.imgur.com/oABB04t.png)

En Etcher debemos utilizar las siguientes opciones: **Select Image** -> seleccionaremos nuestra imagen en formato .img, .img.gz ó .img.xz; **Select target** -> disco de sistema a grabar y por último pinchar en **Flash**.
La imagen no es compatible con las arranque UEFI, [debes desactivar secure boot en tu bios si está activado](https://www.gigabyte.com/us/Support/FAQ/3001).