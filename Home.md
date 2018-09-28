**Breve descripción del problema**

El proyecto consiste en crear el juego Dots implementado en java, utilizando el paradigma orientado a objetos. El juego consiste en unir puntos para crear figuras, dependiendo de la cantidad de figuras y su longitud, se le dan puntos a uno de los dos jugadores.

**Planificación y administración del proyecto**
* Lista de features:

      1. Unir puntos mediante lineas.

      2. Formar figuras geométricas.

      3. Obtener puntos por figuras.

      4. Cuando una figura se cierra, el área cambia de color.

      5. Se bloquea el área de la figura encerrada.

      6. Que pueda jugar más de una persona.

      7. Crear un Stand by en la pantalla.

      8. Mostrar en pantalla el tablero.

      9. Dibujar en pantalla.

      10. Enviar estado de la malla.

      11. Crear una pantalla de game over.

      12. Crear new game a los jugadores en cola.

* Historias de usuario:

      Como usuario yo quiero que...

      * Unir puntos entre lineas en el tablero.

      * Formar figuras geométricas en el tablero.

      * Obtener puntos por figuras dibujadas en el tablero.

      * La figura cambie de color cuando se encierre.

      * Se bloquee el área de la figura encerrada.

      * Pueda jugar mas de una persona.

      * Tenga una pantalla Stand by.

      * Muestre el tablero en la pantalla.

      * Se pueda dibujar en pantalla.

      * Se actualice la pantalla.

      * Tenga una pantalla de game over.

      * Inicie juego cuando termine otro.

* Distribución de historias de usuario por criticalidad:

[El diagrama de distribucion de historias se encuentra en este vinculo](https://www.dropbox.com/s/f6hcj71i4ealm3n/Diagrama%20de%20secuencia%20de%20uso%20%282%29.png?dl=0)
* Plan de iteraciones:

      1. Primer Span: 
            * Mostrar el tablero.
            * Dibujar en pantalla.
            * Enviar estado de malla.
            * Que pueda jugar mas de una persona.
      2. Segundo Span:
            * Pantalla Game Over.
            * Unir puntos.
            * Formar figuras geométricas.
            * Crear new game a jugadores en cola.
      3.Tercer Span: 
            * Área cambia de color al cerrar una figura.
            * Obtener puntos por figuras.
            *  Bloquear área de figura encerrada.
            * Crear Stand By en pantalla.

* Descomposición de cada user story en tareas:

      * Unir puntos entre lineas en el tablero: Crear una interfaz donde se puedan unir dos puntos del tablero.

      * Formar figuras geométricas en el tablero: Crear una interfaz donde se formen figuras con las lineas.

      * Obtener puntos por figuras dibujadas en el tablero: Crear un contador de figuras en el juego.

      * La figura cambie de color cuando se encierre: En la interfaz cambia de color las figuras encerradas.

      * Se bloquee el área de la figura encerrada: En el grid del juego se bloquean las figuras encerradas.

      * Pueda jugar mas de una persona: Se debe crear un servidor para que juegue mas de una persona.

      * Tenga una pantalla Stand by: Crear una interfaz donde este el stand by mientras el segundo jugador entra.

      * Muestre el tablero en la pantalla: Crear interfaz que muestre en pantalla el tablero del juego.

      * Se pueda dibujar en pantalla: Que se pueda dibujar lineas entre dos puntos del tablero.

      * Se actualice la pantalla: Que el servidor mande información para actualizar la pantalla.

      * Tenga una pantalla de game over: Crear interfaz para cuando termine el juego.

      * Inicie juego cuando termine otro: Cuando termine el juego crear un juego nuevo para los jugadores en cola.      

* Asignación de tareas a cada miembro del equipo.

      * Daniel Brenes Martínez: Crear las estructuras de datos del juego. 
      * Aaron Retana Salazar: Control de server y sockets.
      * Yenson Umaña Solano: Crear la interfaz del juego.
      * Gerom Watson Araya: Crear estructuras de datos del servidor y control de server.

**Diagrama de clases**

[El diagrama de clases se encuentra en este vinculo](https://www.dropbox.com/s/ty33fdeu6ce3ghl/diagrama%20de%20clases.png?dl=0)

**Descripción de las estructuras de datos desarrolladas**

En el juego se hace uso de una lista principal con listas adentro, de esta manera se hace una matriz en donde se trabajará la lógica del juego, a su vez esta matriz tiene dentro de ella las coordenadas con orden de números y letras, estas coordenadas son objetos tipo lista doblemente enlazada circular, esto con el fin de recorrerla mas fácilmente.
En las coordenadas se tienen listas con ocho nodos, todos llenos de ceros, estos representan puntos cardinales que funcionan para manejar con que otro punto conectan, al conectarse con otro punto se cambia el dato por un uno.
Se hace uso de colas para manejar la llegada de clientes al servidor por sockets. Se hace uso de pilas para comparar las listas y revisar cuando una figura se cierra.

**Descripción detallada de los algoritmos desarrollados**

Buscar figura: Este algoritmo añade el primer punto de la ultima conexión realizada a una pila y el otro elemento es igual a una variable llegada.Empieza analizando el ultimo elemento de la pila donde se añadió con los elementos de una lista de todas las conexiones, cuando encuentra un elemento lo añade a la pila y elimina la conexión encontrada de la lista.Luego sigue analizando la lista de conexiones hasta que encuentre un elemento igual a llegada o que la lista de conexiones se acabe 


Bloquear figura:Analiza una lista de una figura cerrada y dentro de la lista de direcciones de los puntos verifica que después de una conexión bloquee todas las siguientes direcciones hasta encontrar la dirección donde estaba la figura


Suma de cuatro:Este algoritmo recibe una lista donde esta marcada la dirección donde el punto recibe una linea y al otro punto de la figura le suma cuatro al indice del punto anterior para tener las dos listas con dirección


Bloquear conexiones:Este algoritmo detecta cuales son las conexiones en las figuras cerradas que ya no pueden ser utilizadas para formar otras figuras en el tablero 

