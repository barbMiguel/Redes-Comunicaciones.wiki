# Seguridad en Redes
Los problemas de seguridad de las redes se pueden dividir en términos generales en cuatro áreas interrelacionadas: **confidencialidad**, **autentificación**, **no repudio** y **control de integridad**.
 
La confidencialidad consiste en mantener la información fuera del alcance de usuarios no autorizados.
La autentificación se encarga de determinar con quién se está hablando antes de revelar información delicada o hacer un trato de negocios. 
El no repudio se encarga de las firmas. 
El control de integridad tiene que ver con la forma en que podemos estar seguros de que un mensaje recibido realmente fue el que se envió.

En la capa de red se pueden instalar firewalls para mantener los paquetes buenos e impedir que entren los paquetes malos. La seguridad de IP también funciona en esta capa.
En la capa de transporte se pueden encriptar conexiones enteras de un extremo a otro; es decir, de proceso a proceso. 
La autentificación de usuario y el no repudio solo se pueden manejar en la capa de aplicación.
El libro de Ross Anderson (2008a) documenta cientos de ejemplos de fallas de seguridad en numerosas industrias, casi todas ellas debidas a lo que cortésmente podríamos llamar prácticas de negocios descuidadas o falta de atención a la seguridad.

## Criptografía
Proviene del griego que traduce _escritura secreta_. 

Un *sistema de cifrado* es una transformación caracter por caracter o bit por bit, sin importar la estructura lingüística del mensaje. 
Un *sistema de código* reemplaza una palabra con otra palabra o símbolo. 
### Introducción a la criptografía
Los mensajes a encriptar, conocidos como *texto plano*, se transforman mediante una función parametrizada por una clave. El resultado del proceso de encriptación, conocido como *texto cifrado*, se transmite a continuación, muchas veces por mensajero o radio. Suponemos que el enemigo, o *intruso*, escucha y copia con exactitud todo el texto cifrado.
El arte de quebrantar los sistemas de cifrado, es conocido como **criptoanálisis**, y en conjunto con el arte de idearlos (**criptografía**) se conocen como **criptografía**.

_C = EK(P)_ = Indica  que la encriptación del texto plano P mediante el uso de la clave K produce el texto cifrado C.
_ P = DK(C)_ = Representa la desencriptación de C para obtener el texto plano una vez más.
Por lo tanto, DK(EK(P)) = P
Esta notación sugiere que E y D son solo funciones matemáticas, lo cual es cierto. 
Una regla fundamental de la criptografía es que se debe suponer que el criptoanalista conoce los métodos utilizados para encriptar y desencriptar.

_**Principio de Kerckhoff**: Todos los algoritmos deben ser públicos; solo las claves deben ser secretas._
El **factor de trabajo** para descifrar el sistema mediante una búsqueda exhaustiva del espacio de clave crece exponencialmente con la longitud de la clave.
**solo texto cifrado**: El criptoanalista cuenta con cierta cantidad de texto cifrado pero no tiene texto plano.
**texto plano conocido**: El criptoanalista cuenta con texto cifrado y el texto plano correspondiente.
**texto plano seleccionado**: El criptoanalista tiene la capacidad de encriptar piezas de texto plano de su propia elección. 
Los métodos de encriptación se han dividido históricamente en dos categorías: **sistema de cifrado por sustitución** y **sistema de cifrado por transposición**.

 