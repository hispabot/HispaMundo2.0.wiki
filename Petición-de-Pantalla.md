Mensaje para pedir el tablero del juego

Nombre |Tipo de Dato |Tamaño en bytes|Descripción
-------|--------------|----------------|------------
Tipo Mensaje|  ALFA|1|"P" Indica el tipo de mensaje.
Longitud Mensaje|Int16|2|Tamaño del mensaje
Posición Inicial|Int64|8| Posición de inicio del  tablero, si se envía 0 este buscara la posición default.
cantidad X|Int8|1|Cantidad de casillas en el eje X
cantidad Y|Int8|1|Cantidad de casillas en el eje Y