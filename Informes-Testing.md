# Introducción  
En esta página se explicará la filosofía seguida al implementar las pruebas de cada problemas, así como un resumen de la selección de casos de prueba y la definición de los valores prueba.

## Problema 1  
[Enlace a Informe Surefire y Jacoco](https://github.com/KevinRuedas183/ISO2-2024-C01-Testing-P1/tree/Pruebas/Informes%20Testing)  
Para la implementación de los casos de prueba de este problema nos basamos en el diseño que realizaron nuestros compañeros anteriormente. El diseño constaba de casos de prueba para los 3 métodos más importantes de la clase, no obstante, para poder llegar a la cobertura solicitada tuvimos que agregar unos cuantos casos de prueba extra para comprobar a fondo algunos métodos. Estos métodos son:
1. set_nivel: Este método salta una excepción cuándo el nivel no existe, para ello hemos utilizado como atributo al set "ESO", ya que es una titulación que no está agregada y debería saltar la excepción.
2. compruebaString: Este método al igual que el anterior, nos falta comprobar si funcionaba con una cadena vacía, por ello hemos utilizado el atributo "" y el "\n" en pruebas distintas ya que saltan excepciones distintas.
3. set_numeroTelf: Este método también lanza varias excepciones que no habíamos probado si se lanzaban bien, es por ello que lo hemos probado en dos tests, uno con un atributo negativo como es "-123456789" y otro con un número que no cumple la longitud mínima como "0"
4. set_Fecha_nacimiento: Este método lanza dos excepciones, de las dos solo hemos podido comprobar una que es la de que la fecha sea mayor que la actual que para probarla hemos utilizado la fecha "4-5-2028". Pero para la otra excepción que es la DateTimeException, como el atributo ya es del tipo LocalDate nunca se va a lanzar dentro del método por lo que se puede considerar código muerto.

Teniendo todo esto en cuenta a parte del código muerto del método set_Fecha_nacimiento, el código ha pasado todas las pruebas y no ha sido necesario realizar cualquier modificación. Debido a esto y a la clase Main, no hemos alcanzado en total más del 76,7% de cobertura, no obstante, en la clase dónde se realizan todos lo métodos que testeamos alcanzamos el 96,6% de cobertura.

## Problema 2  
[Enlace a Informe Surefire y Jacoco](https://github.com/KevinRuedas183/ISO2-2024-C01-Testing-P2/tree/pruebas/Informes_Surefire_Jacoco)  
La implementación de los casos de prueba del problema 2 la hemos realizado fijándonos, esencialmente, en lo establecido previamente en el archivo de diseño de pruebas generado por la pareja correspondiente. En concreto, hemos seleccionado las pruebas respectivas al MC/DC. Algunas partes del código se quedaban sin pruebas debido a lo que presuponemos que fueron errores en el diseño, así que decidimos realizar algunas modificaciones ligeras para abarcar todo el código posible, sin desviarnos mucho del diseño original.  
En cuanto a la calidad del código, es altamente testeable, facilitándonos así mucho la implementación de las pruebas. No había ningún error y todo seguía una lógica sencilla de entender, así que no tuvimos que "arreglar" ninguna sección del código.  
El único test con fallos es el de "testEdadNegativa", que lanza una excepción desconocida.  
Alcanzamos un porcentaje de cobertura del 100%, por lo que podemos afirmar que el diseño de pruebas con respecto al código fue muy sólido.

## Problema 3  
[Enlace a Informe Surefire y Jacoco](https://github.com/KevinRuedas183/ISO2-2024-C01-Testing-P3/tree/pruebas/Informes_Testing)  
Para realizar la implementación del problema 3 hemos seguido los casos de prueba que se realizaron anteriormente y están subidos en la carpeta doc del repositorio. 
Se han tenido en cuenta para verificar el usuario que para que sea incorrecto las variables Sano, Covid superdado, Cartilla de vacunación tienen que estar a false y para que sea correcto esas variables deberán estar a true. De la misma forma hemos hecho las demás pruebas siguiendo el documento.

Haciendo las pruebas hemos comprobado algunas particularidades que hacen que el código sea poco mantenible:
1. Todas las decisiones del método recomendacionActividad en la clase RecomendadorActividades se resuelven todas con un return, eso hace que tengamos muy poca cobertura en ese método.  
2. La mayoría de los métodos en este código eran private en vez de public, hemos tenido que solucionar eso porque si no era imposible hacer pruebas sobre esos métodos auxiliares.
3. Se tuvo que cambiar el package, por algún motivo tenia uno diferente a todos los proyectos creados previamente con maven.
4. El código, en parte por los elevados números de return, complico mucho la implementación, también repercutiendo en la calidad y mantenibilidad. Además hay modularización con poco sentido, por ejemplo se han puesto muchas condiciones, fuera de un método, cuando perfectamente se podría haber puesto en el mismo, esto de nuevo con los return complicó innecesariamente las pruebas.

En definitiva, código innecesariamente largo y mal estructurado, lo que dificulta y hace muy tedioso la implementación de pruebas, aun así hemos conseguido tener un 80% de cobertura en el código.