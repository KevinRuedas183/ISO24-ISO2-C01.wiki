# Introducción  
En esta página se explicará la filosofía seguida al implementar las pruebas de cada problemas, así como un resumen de la selección de casos de prueba y la definición de los valores prueba.

## Problema 1  
Para la implementación de los casos de prueba de este problema nos basamos en el diseño que realizaron nuestros compañeros anteriormente. El diseño constaba de casos de prueba para los 3 métodos más importantes de la clase, no obstante, para poder llegar a la cobertura solicitada tuvimos que agregar unos cuantos casos de prueba extra para comprobar a fondo algunos métodos. Estos métodos son:
1. set_nivel: Este método salta una excepción cuándo el nivel no existe, para ello hemos utilizado como atributo al set "ESO", ya que es una titulación que no está agregada y debería saltar la excepción.
2. compruebaString: Este método al igual que el anterior, nos falta comprobar si funcionaba con una cadena vacía, por ello hemos utilizado el atributo "".

## Problema 2  
La implementación de los casos de prueba del problema 2 la hemos realizado fijándonos, esencialmente, en lo establecido previamente en el archivo de diseño de pruebas generado por la pareja correspondiente.

## Problema 3  
Para realizar la implementación del problema 3 hemos seguido los casos de prueba que se realizaron anteriormente y están subidos en la carpeta doc del repositorio. 
Se han tenido en cuenta para verificar el usuario que para que sea incorrecto las variables Sano, Covid superdado, Cartilla de vacunación tienen que estar a false y para que sea correcto esas variables deberán estar a true. De la misma forma hemos hecho las demás pruebas siguiendo el documento.

Haciendo las pruebas hemos comprobado algunas particularidades que hacen que el código sea poco mantenible:
1. Todas las decisiones del método recomendacionActividad en la clase RecomendadorActividades se resuelven todas con un return, eso hace que tengamos muy poca cobertura en ese método.  
2. La mayoría de los métodos en este código eran private en vez de public, hemos tenido que solucionar eso porque si no era imposible hacer pruebas sobre esos métodos auxiliares.
3. Se tuvo que cambiar el package, por algún motivo tenia uno diferente a todos los proyectos creados previamente con maven.
4. El código, en parte por los elevados números de return, complico mucho la implementación, también repercutiendo en la calidad y mantenibilidad. Además hay modularización con poco sentido, por ejemplo se se han puesto muchas condiciones, fuera de un método, cuando perfectamente se podría haber puesto en el mismo, esto de nuevo con los return complico innecesariamente las pruebas.

En definitiva, código innecesariamente largo y mal estructurado, lo que dificulta y hace muy tedioso la implementación de pruebas.