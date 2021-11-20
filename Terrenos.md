En el presente se definen los terrenos y la generación de los mismos.

## Mapa de alturas

Los terrenos se representan en la aplicación utilizando mapas de alturas, implementados en la clase `Heightmap` en el archivo `heightmap.py`. Son matrices bidimensionales de valores en el intervalo [0, 1], donde los valores representan las alturas del terreno.

### Generación de mapas de alturas

Los mapas de alturas pueden ser generados por la aplicación. El usuario final debe definir el porciento de elevaciones sobre el nivel del mar que desea que tenga el terreno. Para la generación de los terrenos se implementó un algoritmo genético.