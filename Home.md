Welcome to the ProyectoInvRD_B76271 wiki!

Lógica en común entre Cliente y servidor:

La comunicación se realiza de la siguiente manera, el cliente recibe una imagen que el usuario selecciona a su gusto,
después procede a dividir esa imagen, en base a cierto numero aleatorio de división, con las imágenes separadas, se procede
a enviar una por una de las imágenes al servidor, indicando cual es su orden original y cual es el orden actual (aleatorio) que llevan.
El servidor lee las imágenes que recibe del cliente y los datos necesarios, para despues poder ordenar esas imágenes, y una vez ordenadas,
une todas las imágenes en una sola.
El cliente posteriormente a enviar una imagen puede pulsar el botón mostrar para que el servidor le envíe las imágenes.

Explicación de los métodos cliente.

Procesar: llama a otras funciones en el orden necesario para que cumplan su trabajo.

RandomNum: crea un numero aleatorio que definirá las divisiones de la imagen que se cargue.

ordenEnvio:  crea una lista con el orden (aleatorio) que deberán seguir las imágenes.

splitImage: divide la imagen en secciones.

enviarImg: envía imágenes al servidor según el orden indicado.

defineChunks: establece un nuevo orden para unir imágenes según un valor indicado.

recibirImagen: lee las imágenes que llegan.

mergeImage: une las imágenes pequeñas en una sola.

cambiarNombre: se usa para reordenar las imágenes según corresponda.

Material de apoyo para realizar el trabajo: https://www.programmersought.com/article/53033242744/

