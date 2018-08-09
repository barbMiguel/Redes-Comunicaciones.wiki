Modelo de referencia para la **Interconexión de Sistemas Abiertos OSI** (Open System Interconection) de ISO (International Standars Organization) 1984.

El modelo OSI identifica las capas involucradas en el sistema, las funciones y responsabilidades de cada capa y las relaciones existentes entre ellas.

![](https://i1.wp.com/www.elingesor.com/wp-content/uploads/2016/05/modelo_osi.jpg)

Cada nivel proporciona algún servicio o acción que prepara los datos para entregarlos a otro equipo a través de la red. Los niveles están separados entre sí por límites llamados interfaces y las peticiones ocurren a través de estas. 

## Relación entre los niveles del Modelo OSI
![](https://sites.google.com/site/misredeslocales/_/rsrc/1453751812915/transmision-de-datos/modelo-osi-niveles-del-modelo-comunicacion-entre-niveles/modelo_osi.png?height=325&width=400)

Cada capa actúa como si interactuara directamente con su par en el equipo asociado. La red pasa el mensaje desde una unidad de software a otra, en el orden de los niveles.
En el extremo receptor, el mensaje pasa a través de los niveles en el orden inverso. 

### Nivel Físico (1)
El nivel físico es el nivel inferior del Modelo OSI. Se encarga de establecer el circuito físico para que la información pueda moverse a través de él. 
La _unidad de información_ que manipula son los *bits* y se encarga de que sean transmitidos correcta y ordenadamente.
Las características físicas, eléctricas, funcionales y procedimentales para estableces, mantener y desconectar el enlace físico se encargan de:
* La descripción de los cables y conectores.
* El número y uso de los pines de cada conector.
* Cómo se conecta el cable a la tarjeta adaptadora de red.
La técnica de transmisión que se utilizará para enviar los datos a través del cable de red.

### Nivel de Enlace de Datos (2)
Se encarga de propiciar una transmisión libre de errores y de realizar el acceso al medio de comunicaciones.
La _unidad de información_ que maneja son las **tramas**, que son estructuras lógicas organizadas en las que se pueden colocar datos. El nivel de enlace incluye medios para distinguir entre los datos y la información de control.

Tiene dos extremos:
* Extremo origen: Envía las tramas de de datos desde el nivel de red al nivel físico.
* Extremo receptor: Empaqueta los bits en bruto desde el nivel físico a tramas de datos.

Una trama de datos simple contiene los siguientes componentes:
* Identificación de destino: representa la dirección del equipo al que se dirige la información.
* Control: la información de control se usa para la información del tipo de trama, enrutamiento y segmentación.
* Comprobación de Redundancia Cíclica (CRC): representa la información de corrección de errores y de comprobación para asegurar que la trama de datos se recibe correctamente.

Las **funciones** adicionales del nivel de enlace son:
* Retransmisión y otras formas de corrección de errores de transmisión.
* Supervisión de la conexión física.

### Nivel de Red (3)
Es el responsable del direccionamiento de los mensajes y la conversión de las direcciones y nombres lógicos a direcciones físicas. Determina también el enrutamiento desde el equipo origen al destino.
La _unidad de información_ que maneja son los *datagramas*.
Administra los problemas de tráfico de la red, tales como la conmutación de paquetes, el enrutamiento y el control de tráfico de datos.
Cada equipo en la red se identifica por direcciones lógicas.

### Nivel de Transporte (4)
Su principal responsabilidad es establecer, controlar y liberar las conexiones de transporte, las cuales son conexiones de extremo a extremo entre los sistemas de comunicaciones.
La _unidad de información_ que utiliza son los *paquetes* o *segmentos*.
Se encarga de proporcionar un canal de comunicaciones libre de errores. 

* En el extremo transmisor: re-empaqueta los mensajes, dividiendo los mensajes grandes en varios paquetes y colocando los paquetes pequeños juntos en un paquete grande.
* En el extremo receptor: desempaqueta los mensajes, vuelve a montar los mensajes originales y normalmente envía una señal como confirmación de recepción.

### Nivel de Sesión (5)
Establece y termina la relación de comunicación de una forma adecuada, denominado _**Servicio de administración de la sesión**_.
Una sesión se establece cada vez que un equipo de la red requiere utilizar los recursos informáticos de otro. Esta capa actúa como interfaz entre el usuario y la red.
Este nivel proporciona la sincronización entre tareas de usuarios, colocando puntos de control en el flujo de datos.

### Nivel de Presentación (6)
Se encarga de gestionar los formatos de los datos intercambiados entre los procesos que dialogan. También llamado _traductor de la red_. Realiza _compresión de datos_ para reducir el número de bits necesarios para la transmisión.

* En el extremo emisor: Convierte los datos desde un formato enviado por el nivel de aplicación a otro formato intermedio reconocido.
* En el extremo receptor: Convierte el formato intermedio en un formato útil para el nivel de aplicación de ese equipo.

Entre los equipos que se comunican, esta capa lidia con:
* Diferente longitud de palabras
* Distintos códigos de caracteres en el computador fuente
* Distintas formas de representación de la información.

### Nivel de Aplicación (7)
Es el único que no es completamente transparente al usuario, pues el usuario o utiliza para interactuar con el software y el hardware.

***

# Pila de Protocolos TCP/IP
TCP/IP es un grupo de protocolos que trabajan en niveles, que ha sido especificado para permitir la interconexión de redes informáticas y proporcionar comunicaciones en un entorno heterogéneo.
A medida que una unidad de datos pasa de la aplicación hacia la tarjeta de red, pasa a través de sucesivos módulos de TCP/IP. En cada uno de estos módulos se les adiciona información requerida por el nivel TCP/IP equivalente en el otro extremo de la conexión. Asumiendo que la red sea de tipo Ethernet, cuando los datos llegan a la tarjeta de red, se han convertido en una trama Ethernet normalizada. Lo mismo ocurre inversamente en el equipo receptor.

![Comparación de los niveles OSI y los niveles TCP/IP](https://www.textoscientificos.com/imagenes/redes/tcp-ip-osi.gif)