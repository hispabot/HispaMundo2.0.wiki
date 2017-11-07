Los datos usados en la aplicación son los siguientes:

Tipo de Dato | Longitud en Bytes| Rango inicial| Rango Final| Descripción |
-------------|-------------------|--------------|------------|-------------|
Int8|1|0|256|Entero de 8 bits sin signo|
Int16|2|0|65536|Entero de 16 bits sin signo|
Int32|4|0|4294967296|Entero de 32 bits sin signo|
Int64|8|0|1.8446744e+19|Entero de 64 bits sin signo|
Timestamp|8|0|9223372036854775807|8 bytes para representar la fecha y hora, con una precisión de milisegundos.|
ALFA|Variable| | | Esos campos usan bytes de caracteres estándar ISO 8859-1. Justificados a la izquierda y llenos a la derecha por espacios.|
Float4|4|-214748**3648**|214748**3647**|32 bit enteros con signo en donde las últimas 4 posiciones denotan la parte decimal. La parte decimal es la que está marcado con negritas|
