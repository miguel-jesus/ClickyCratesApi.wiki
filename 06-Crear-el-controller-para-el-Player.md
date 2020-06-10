Ahora que ya tenemos el modelo y la obtención del player con el endPoint con bearer vamos a crear este nuevo controller con cuatro nuevos EndPoints.

Primero creamos nuestro nuevo controller en el apartado de contrllers,click derecho encima y asi como vemos a continuación

![](https://cdn.discordapp.com/attachments/616004065545158686/711329333788278884/49ab2ce9e6e0b83b64885833ef37c7e8.gif)

Ahora le asignamos un nombre al controller

![](https://cdn.discordapp.com/attachments/616004065545158686/711329622041821194/addController.png)

Nuestro primer EndPoint será un GET para obtener la información de nuestro Player

![](https://cdn.discordapp.com/attachments/616004065545158686/720258001239539802/getPlayerInfo.png)

El segundo EndPoint es un insert , por lo tanto si insertamos será un POST

![](https://cdn.discordapp.com/attachments/616004065545158686/720258053995364393/insertNewPlayer.png)

El tercer EndPoint es un GET para obtener información de los jugadores Online ,pero a diferencia del primer GET este nos devolverá una lista.

![](https://cdn.discordapp.com/attachments/616004065545158686/715966337742274650/playersInfo.png)

El cuarto EndPoint es un GET para obtener información de los jugadores ,pero a diferencia del anterior nos devolverá una lista con todos los usuarios de la base de datos.

![](https://cdn.discordapp.com/attachments/616004065545158686/720266139372093440/getPlayerList.png)

Y el último EndPoint será para actualizar la información del usuario ,para poder controlar la hora que se conecta y si esta Online o no.Para ello usaremos un POST.

![](https://cdn.discordapp.com/attachments/616004065545158686/720264391949418636/updatePlayer.png)