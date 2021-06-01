Welcome to the ProyectoInvRD_B76271 wiki!

Logica en comun entre Cliente y servidor:

La comunicacion se realiza de la siguiente manera, el cliente recibe una imagen que el usuario selecciona a su gusto, 
despues procede a dividir esa imagen, en base a cierto numero aleatorio de division, con las imagenes separadas, se procede
a enviar una por una de las imagenes al servidor, indicando cual es su orden original y cual es el orden actual (aleatorio) que llevan.
El servidor lee las imagenes que recibe del cliente y los datos necesarios, para despues poder ordenar esas imagenes, y una vez ordenadas,
une todas las imagenes en una sola.