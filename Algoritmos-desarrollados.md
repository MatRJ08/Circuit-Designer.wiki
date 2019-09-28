1. Simulación
Este algoritmo se basa en calcular el valor que resultara de simular el circuito. El algoritmo busca quien se encuentra al final del circuito (el que dará la salida), esto lo hace buscando cual compuerta en su salida, no posee una referencia a otra compuerta. Cuando encuentra el final se le solicita su dato de salida, para dar la salida debe calcular su operación, este para calcularlo le pide a las entradas que le den su salida, esto sigue así hasta llegar a un objeto tipo "TRUE" o "FALSE", los cuales su operación es solo devolver true o false según corresponda. Al final cuando ya se tiene la salida final, esta se le muestra al usuario por mensaje emergente.

2. Calculo de la tabla de verdad
Este algorimo solicita cuantos "TRUE" o "FALSE" han sido creados