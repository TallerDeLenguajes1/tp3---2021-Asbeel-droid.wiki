Welcome to the tp3---2021-Asbeel-droid wiki!

# Trabajo practico N° 3

## Ejercicio 2

Una wiki en github es la parte de un proyecto de github donde se encuentra toda su documentación. Suele usarse para informar el uso correcto del proyecto, los cambios que puede ir sufriendo, etc.

## Ejercicio 3

La Memoria Dinámica se utiliza cuando no se conoce el tamaño de la variable a almacenar, por lo que es una memoria que se reserva en tiempo de ejecución. El tamaño puede variar durante la ejecución del programa.

La Memoria Estática es la memoria que se reserva durante el tiempo de compilación. Este tipo de memoria es fijo, no se modifica.
Conociendo este tamaño establecido, debemos tener encuenta en que se usará para tener suficiente espacio.

###### Características 

Dinámica:
Utiliza una parte de la memoria principal denominada heap. Apoya el uso eficiente de la memoria durante la ejecución. Requiere de punteros que almacenen direcciones de memoria real. Cada vez que se este reservando memoria esta debe ser liberada antes de salir del programa.

Estática:
Se define explícitamente al declarar una variable, ya sea global o local. El compilador genera automáticamente el espacio de memoria. Se mantiene fija durante toda la vida de la variable.

###### Uso

Se usa memoria estática cuando se tiene información sobre el tamaño de la variable a crear. Se usa memoria dinámica cuando no se tiene información sobre el tamaño de la variable a crear.