# DIRECCIONES IP
La dirección IP consiste en un número que permite identificar de forma única a cada equipo dentro de la red y suministra la información necesaria para la localización correcta del equipo dentro de la misma.

El "proceso de enrutamiento" define la ruta o camino que seguirán los mensajes enviados entre dos o más equipos. Este proceso está definido en el **protocolo de red**.

## Direccionamiento en Internet
Cada dirección IP define la identificación de la red y la identificación del host dentro de la misma:
Dirección IP = f(Red,Host)

### Clases de Direcciones IP
* **Direcciones Classful**:
Dirección IP = f(Red,Host)
Para identificar a los equipos que se encuentran en una misma red, se utiliza la **máscara de red**, que consiste en un número IP en donde todos los bits que corresponden a la red se colocan en uno (1).
     * **Direcciones Clase A (Prefijo /8)**
 Se utiliza para redes con un número muy grande de hosts. Permite definir un máximo de 16.777.214(2^24-2) 
 equipos.
 En binario= El primer bit es cero, los siguientes siete identifican la red y los 24 restantes 
 identifican al host.
     * **Direcciones de clase B (Prefijo /16)**
 Se utilizan para redes medianas, pues en cada red/16 se puede direccionar un máximo de 65.534(2^16 -2) 
 equipos. Permite definir 16.384 redes (2^14).
         * En **binario**, los dos primeros bits siempre son uno y cero, los siguientes 14 bits identifican la red y 
 los 16 restantes identifican al host. 
         * En **decimal**: Números IP: 128.xxx.xxx.xxx a 191.xxx.xxx.xxx  |  Máscara: 255.255.0.0
