## Lista Enlazada
Se utilizo una lista simple con el fin de generar una matriz que se utilizara posteriormente para la generacion del campo de juego.
Ademas se necesito de una lista simple para la generacion de distintos aspectos visuales del programa, tales como los jugadores (obstaculos), recorrido del balon, etc. Se utilizó la lista enlazada para convertir los Json provenientes del servidor a lista de Boxes para poder mover la bola o para sacar las diferentes casillas de la matriz donde se generó un obstáculo desde el servidor. Para aplicarlo se creó la clase Nodo.

![ Nodo](https://cdn.discordapp.com/attachments/772625100896862209/848074011052867624/unknown.png)

![Lista](https://cdn.discordapp.com/attachments/772625100896862209/848074150446759966/unknown.png)

![Método](https://cdn.discordapp.com/attachments/772625100896862209/848074245048369183/unknown.png)



## Matriz
Se opto por utilizar una matriz para la genaracion del campo de juego, de modo que se pudiera fragmentar el campo en "casillas", de este modo se facilito la generacion de los jugadores y el balon, asi como un mejor funcionamiento a la hora de llevar a cabo el recorrido del balon y de aplicar el algoritmo de pathfinfing A*. Entre los métodos aplicados para esta estructura de datos, dentro del cliente tenemos _void add(int row, int column, Box *element)_ , _string getBoxType(Box *c)_ , _Box *get(int row, int column)_.

![](https://cdn.discordapp.com/attachments/772625100896862209/848072492832129044/unknown.png)

