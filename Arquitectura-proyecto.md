#Arquitectura

El proyecto esta construido sobre diferentes módulos, los cuales son administrados desde el módulo Engine.
Por otra parte para la contreuccion de la cidad se utilizó el modulo WorldCodeCity que originalmente no estaba presente en Terasology.
De la msima manera el analisis de metricas y comandos de coloreo se encuentran en otros modulos. En el caso del analisis de metricas para FindBugs y GithHub se utilizo en packete dentro de Engine, mientras que PMD utiliza un modulo separado.
Finalmente el Módulo FlyMode contiene comoando de busqueda, vuelo y coloreo (gran parte de los cuales fueron heredados de versiones anteriores)