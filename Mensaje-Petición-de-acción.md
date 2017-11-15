Mensaje para pedir una acción. 



Nombre |Tipo de Dato |Tamaño en bytes|Descripción
-------|--------------|----------------|------------
Tipo Mensaje|  ALFA|1|"P" Indica el tipo de mensaje.
Longitud Mensaje|Int16|2|Tamaño del mensaje
Posición Inicial|Int64|8| Posición de inicio
Acción|Int64|8|Acción a realizar, ver catalogo de acción 
ID acción|Int64|8|Identificador Único de la acción, único por cada sesión de usuario. 
Casilla origen|Int64|8|Casilla Origen que esta solicitando la acción.
ID Ítem Origen|Int64|8|Identificador del Ítem que participa en la acción. 
Casilla Destino|Int64|8|Casilla Origen que esta solicitando la acción.
ID Ítem Destino|Int64|8|Identificador del Ítem que participa en la acción. 
Número de detalles|Int8|1|Numero de detalles que participan en la acción.
Detalle|Int64|8|Detalle
