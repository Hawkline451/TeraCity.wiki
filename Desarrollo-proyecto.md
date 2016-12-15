Las primeras semanas las pasamos inspeccionando el código. Los primeros descubrimientos importantes tuvieron que ver con la ubicación de bloques en el mapa. En esta fase hicimos cambios en el código que no quedaron en el código final con el objetivo de probar su funcionalidad.

Uno de los primeros logros del desarrollo fue separar a los edificios entre si. La separación es suficiente para poder ubicar los muros transparentes frente a las caras de los edificios y que el jugador pueda pasar entre los edificios.

Con los edificios separados, se implementaron los muros de bloques semi-transparentes. Inicialmente estos no podían ser pintados.

Para poder pintar los muros, se implementaron bloques semi-transparentes de distintos colores.
El pintado usa funcionalidades viejas, como PDM y FindBugs, y funcionalidades nuevas, como la mayoría de funciones en SearchCommands.