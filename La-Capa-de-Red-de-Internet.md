### Los 10 mejores principios
Que ayudaron a que la Capa de Red tuviera éxito:
* **1. Asegurarse de que funciona**
* **2. Mantener la simplicidad**
* **3. Elegir opciones claras**
* **4. Explotar la modularidad**
* **5. Prevenir la heterogeneidad**
* **6. Evitar las opciones y parámetros estáticos**
* **7. Buscar un buen diseño no es necesario que sea perfecto**
* **8. Ser estricto cuando envíe y tolerante cuando reciba**
* **9. Pensar en la escalabilidad**
* **10. Considerar el desempeño y el costo**


***

**Backbones**: Son las redes troncales que se construyen a partir de líneas de alto ancho de banda y enrutadores rápidos. 
Las más grandes de estas redes troncales, a la que se conectan todos los demás para llegar al resto de Internet, se llaman **redes de Nivel 1**. 

## El protocolo IP versión 4.
Un datagrama IPv4 consiste en dos partes principales: _el encabezado_ y _el cuerpo o carga útil_. 
![El encabezado de IPv4](https://community.cisco.com/legacyfs/online/media/ipv4_header_0.png)
### Direcciones IP
Una característica principal de IPv4 es que sus direcciones consisten en 32 bits. Se refiere a una interfaz de red y no un host. 
* **Prefijos**:
Cada dirección de 32 bits est+a compuesta por una porción de red de longitud variable en los _bits superiores_, y de una porción de host en los _bits inferiores_. Una red corresponde a un bloque contiguo de direcciones IP, llamado **_prefijo_** (**máscara de subred**). 

* **Subredes**: 
Para evitar conflictos, los números de red se administran a través de una corporación sin fines de lucro llamada ICANN (Corporación de Internet para la Asignación de Nombres y Números). Dividir el bloque de direcciones en varias partes para uso interno en forma de múltiples redes, pero actuar como una sola red para el mundo exterior. A estas partes de la red se les llama **subredes**.

* **CIDR: Enrutamiento Interdominio sin Clases**:
En vez de dividir un bloque de direcciones en subredes, aquí combinamos varios prefijos pequeños en un solo prefijo más grande. A este proceso se le conoce como **agregación de rutas**. Algunas veces al prefijo más grande resultante se le denomina **superred** para contrastar con las subredes como la división de bloques de direcciones.

* **Direccionamiento con clases y especial**:
Formatos de direcciones IP:
![Formatos de direcciones IP](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9e/Clase_direcciones_IP.png/300px-Clase_direcciones_IP.png)

Direcciones IP especiales:
![Direcciones IP especiales](http://www.angelfire.com/sk3/tucu/IMAGES/direcc3.jpg)

* **NAT: Traducción de Dirección de Red**:
La idea básica detrás de NAT es que el ISP asigne a cada hogar o negocio una sola dirección IP (o a lo más, una pequeña cantidad de éstas) para el tráfico de Internet. Dentro de la red del cliente, cada computadora obtiene una dirección IP única, la cual se utiliza para enrutar el tráfico interno.
Cuando un proceso desea establecer una conexión TCP con un proceso remoto, se conecta a un puerto TCP sin usar en su propia máquina. Éste se conoce como **puerto de origen** y le indica al código TCP dónde enviar los paquetes entrantes que pertenecen a esta conexión. El proceso también proporciona un puerto de destino para indicar a quién se deben dar los paquetes en el lado remoto.

### IP versión 6 (SIPP - _Simple Internet Protocol Plus)
Puesto que utiliza direcciones de 128 bits, es muy poco probable que se vayan a agotar en un futuro previsible. 
Principales características: 
     * Direcciones más largas (128 bits)
     * Simplificación del encabezado
     * Soporte mejorado para las opciones
     * Seguridad
* Encabezado principal de IPv6:
![El encabezado fijo de IPv6](https://community.cisco.com/legacyfs/online/media/ipv6_header.png)
El campo _Servicios diferenciados_ (originalmente conocido como Clase de tráfico) se utiliza para distinguir la clase de servicio para los paquetes con distintos requerimientos de entrega en tiempo real.
El campo _Etiqueta de flujo_ proporciona el medio para que un origen y un destino marquen grupos de paquetes que tengan los mismos requerimientos y que la red deba tratar de la misma forma, para formar una seudoconexión.
El campo _Longitud de carga útil_ indica cuántos bytes van después del encabezado de 40 bytes.
El campo _Siguiente encabezado_ revela el secreto. La razón por la que pudo simplificarse el encabezado es que puede haber encabezados adicionales (opcionales) de extensión. Este campo indica cuál de los seis encabezados de extensión (en la actualidad), siguen de éste, en caso de que los haya. 
