# Introducción  
En esta página se explicará la filosofía seguida al implementar las pruebas de cada problemas, así como un resumen de la selección de casos de prueba y la definición de los valores prueba.

## Problema 1  

## Problema 2  

## Problema 3  
Para realizar la implementación del problema 3 hemos seguido los casos de prueba que se realizaron anteriormente y están subidos en la carpeta doc del repositorio. 
Se han tenido en cuenta para verificar el usuario que para que sea incorrecto las variables Sano, Covid superdado, Cartilla de vacunación tienen que estar a false y para que sea correcto esas variables deberán estar a true. De la misma forma hemos hecho las demás pruebas siguiendo el documento.

Haciendo las pruebas hemos comprobado algunas particularidades que hacen que el código sea poco mantenible:
1. Todas las decisiones del método recomendacionActividad en la clase RecomendadorActividades se resuelven todas con un return, eso hace que tengamos muy poca cobertura en ese método.  
2. La mayoría de los métodos en este código eran private en vez de public, hemos tenido que solucionar eso porque si no era imposible hacer pruebas sobre esos métodos auxiliares.