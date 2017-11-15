En caso de la acción se aceptada, esta va a recibir un estatus cada cierto tiempo.


Nombre |Tipo de Dato |Tamaño en bytes|Descripción
-------|--------------|----------------|------------
Tipo Mensaje|  ALFA|1|"P" Indica el tipo de mensaje.
Longitud Mensaje|Int16|2|Tamaño del mensaje
ID acción|Int64|8|Identificador Único de la acción, único por cada sesión de usuario. 
Estado|Int32|4|Estado de la acción, ver catalogo de estado de acción.