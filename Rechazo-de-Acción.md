En caso de la acción no se puede hacer el servidor responderá un mensaje de rechazo.

Nombre |Tipo de Dato |Tamaño en bytes|Descripción
-------|--------------|----------------|------------
Tipo Mensaje|  ALFA|1|"P" Indica el tipo de mensaje.
Longitud Mensaje|Int16|2|Tamaño del mensaje
ID acción|Int64|8|Identificador Único de la acción, único por cada sesión de usuario. 
Motivo rechazo|Int32|4|Motivo del rechazo, ver catalogo de acción.
