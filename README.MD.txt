Brandon Ortiz

Explicacion del programa original y las modificaciones pedidas
El programa ejecuta un juego de piedra papel y tijeras. El primer programa que nos dieron como base es un mejor de tres el que gane por puntos en las tres rondas que pasan gana. Ha eso nos pidieron agregar las siguientes modificaciones: Una que en vez de ser el mejor de tres sea el mejor de cinco ademas que el programa se corte antes si un jugador ya no puede alcanzar al otro (ejemplo si llegamos a la ronda tres y la computadora va 3 puntos, el usuario ya no le puede ganar y se termina el juego) y la otra es validar o no las entradas y en caso que alguna no sea valida, no se cuenta la ronda y se pide otra vez la jugada al usuario

Explicacion de como implemente las modificaciones

Para las modificacion sobre la validacion de entradas agregue un if en el que si la jugada del usuario no esta entre las opciones (piedra, papel o tijera), imprime "Entrada no válida. Debe ser piedra, papel o tijera." y se ejecuta el continue el cual deja que se siga ejecutando el programa sin pasar de ronda y volviendole a pedir al usuario su jugada.

Y para la otra modificacion de que el programa se corte si algun jugador ya no puede alcanzar al otro agregue lo siguiente:
Dos nuevas variables, una es rondas_totales que sea igual a 5 (que modifica la cantidad total de rondas que en vez de ser 3 es 5) y rondas_restantes (que su valor es igual al numero de la ronda mas las rondas restantes).
Con eso agregue un if y un break, el if lo utilice para representar los dos posibles caminos uno si va ganando el usuario o si gana la maquina, si los puntos del usuario son mas grandes que los de la computadora mas las rondas restantes entonces se ejecuta el break que hace que se corte el programa y luego imprime "Ganaste el mejor de 5 rondas" y en caso contrario si los puntos de la computadora son mayores que los del usuario mas las rondas restantes entonces se ejecuta el break y imprime "La computadora gano, F en el chat".

Si el juego termina antes o no, siempre mostrara el marcador final con los puntajes de ambos jugadores


