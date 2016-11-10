Aca van todos los descubrimientos :+1: 

* Package terasology.codecity.world.map contiene la clase ReduceViewBlockFactory(), factory de bloques de codigo
* Ese mismo package contiene la clase CodeMapFactory, factory del mapa de CodeCity. Además contiene la clase CodeMapHash que maneja los elementos(DrawableCode) del mapa y tiene los métodos insertContent y canPlaceContent, estos deberían ser útiles para separar los edificios.
* ReducedViewBlockFactory incluye la función "generate" que genera los bloques de los muros de los edificios.

* WorldCodeCity world.generator CodeCityProjectLoader-> Representacion binaria del codigo
* Manipulacion altura de edificios org.terasology.codecity.world.structure.scale
* CodeCityBuildingRasterizer incluye la función "generateChunk" la cual ubica los bloques de los edificios. Su última linea (en el código original) ubica el bloque. Si se repite esa linea cambiando el bloque por ubicar con otro se puede usar para generar el muro de vidrio.

* En el package org.terasology.rendering.nui.layers.ingame.coloring (en engine) se encuentran los menus dentro del juego para las distintas métricas que permiten colorear, escogiendo caras y colores.

* En engine -> src/main/resources se crean los botones y menús. Pueden ser editados, modificados o bien crearse nuevos a partir de esto. Los archivos de interés son aquellos que finalizan con la extensión *.ui