## Pathfinding A*
Pathfinding consiste en un metodo para encontrar el "camino" o direccion mas corto entre dos puntos, teniendo en cuenta el costo que conlleva el desplazamiento entre un espacio y otro dado un movimiento vertical/horizontal y diagonal.
Para la aplicacion de pathfinding A* es necesario establecer, en primera instancia, los constos anteriormente mencionados, asignando un costo al movimiento horizontal o vertical y otro al movimiento diagonal.
Ademas, el algoritmo de pathfinding se encarga de la evasion de obstaculos cuando se establece la ruta mas corta entre los puntos, dicho detalle resulto crucial a la hora de aplicarlo en la recomendacion de tiro en el juego del BP Game.

## Bactracking