En el presente se definen los terrenos y la generación de los mismos.

## Mapa de alturas

Los terrenos se representan en la aplicación utilizando mapas de alturas, implementados en la clase `Heightmap` en el archivo `heightmap.py`. Son matrices bidimensionales de valores en el intervalo [0, 1], donde los valores representan las alturas del terreno.

### Generación de mapas de alturas

Los mapas de alturas pueden ser gene1rados por la aplicación. El usuario final debe definir el porciento de elevaciones `percentage` sobre el nivel del mar que desea que tenga el terreno. Para la generación de los terrenos se implementó un algoritmo genético en el archivo `genetic.py`.

#### Creación de la población

Los algoritmos genéticos comienzan a partir de una población inicial. En este caso se generan los mapas de alturas utilizando el [Algoritmo de Ruido de Perlin](https://es.m.wikipedia.org/wiki/Ruido_Perlin). El Ruido de Perlin es utilizando en la bibliografía para generar mapas de alturas con apariencia natural. 

Entonces se genera una población de tamaño `poblation_size`, ejecutando `poblation_size` veces el algoritmo de Perlin.

#### Función fitness

A cada miembro de la población se le asocia una puntuación denominada `fitness`, que representa qué tan bueno es el miembro de la población, o sea, cuán cerca del porciento de elevaciones está el miembro de la población.

La función fitness en este caso se define como sigue:

