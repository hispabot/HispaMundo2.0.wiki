Mensaje para pedir el tablero del juego, el bloque comprendido por `Tipo Casilla, Estado, Detalle a mostrar` se va a repetir tantas veces como `Cantidad de casillas `.

El cliente debe de saber como desplegar el resultado de este mensaje en función de su petición.


Nombre |Tipo de Dato |Tamaño en bytes|Descripción
-------|--------------|----------------|------------
Tipo Mensaje|  ALFA|1|"P" Indica el tipo de mensaje.
Longitud Mensaje|Int16|2|Tamaño del mensaje
Posición Inicial|Int64|8| Posición de inicio
Cantidad de casillas |Int16|2|Cantidad de casillas en el mensaje
Posición X|int8|1| Posición X relativa a la posición inicial.
Posición Y|int8|1| Posición Y relativa a la posición inicial.
Tipo Casilla|Int8|1| Tipo de casilla, ver catalogo de casilla
Estado|Int8|1|Estado de la casilla, ver catalogo de estados de casilla
Detalle a mostrar|Int8|1|Detalle a mostrar de la casilla, ver catalogo de Detalles a mostrar

