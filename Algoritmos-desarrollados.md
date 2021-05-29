## Bactracking
Backtracking constituye una estrategia que tiene como objetivo principal resolver un problema desde un punto de vista recursivo y con un procedimiento incremental, de modo que se aprecie un avance que se logre a partir de diversos intentos, donde se descartan aquellos que no consideren un avance a la solucion y se conservan y reutilizan aquellos que conllevan a la solucion del problema. Backtracking no constituye un algoritmo como tal, sino que consiste en la aplicacion de diversos algoritmos de forma recursiva, de modo que a partir de su aplicacion se logre dicha solucion incremental.
Este fue utilizado a la hora de encontrar una solucion y establecer el procedimiento que utilizo la IA a la hora de utilizar la modalidad PvAI del BP Game y a la hora de resolver el Puzzle planteado durante el Genetic Puzzle Game.

## Pathfinding A*
Pathfinding consiste en un metodo para encontrar el "camino" o direccion mas corto entre dos puntos, teniendo en cuenta el costo que conlleva el desplazamiento entre un espacio y otro dado un movimiento vertical/horizontal y diagonal.
Para la aplicacion de pathfinding A* es necesario establecer, en primera instancia, los constos anteriormente mencionados, asignando un costo al movimiento horizontal o vertical y otro al movimiento diagonal.
Ademas, el algoritmo de pathfinding se encarga de la evasion de obstaculos cuando se establece la ruta mas corta entre los puntos, dicho detalle resulto crucial a la hora de aplicarlo en la recomendacion de tiro en el juego del BP Game.

![PathfindingA](https://user-images.githubusercontent.com/49073376/120059070-471aa080-c00c-11eb-81b9-10f3c43bf1ff.png)