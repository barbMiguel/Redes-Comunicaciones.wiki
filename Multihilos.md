# Sistemas Operativos
En términos generales, el sistema operativo es el administrador de los recursos del sistema de cómputo y es el encargado de la ejecución de los servicios para los programas y de los comandos digitados por el usuario.

## Tipos de recursos
* **Físicos**: Dispositivos de entrada o salida
* **No Físicos**: Como datos, por ejemplo
* **Compartidos**
* **No compartidos**

## Administración de los recursos del sistema
### Gestión de procesos:
* **Nuevo**: El proceso existe y el sistema lo reconoce, pero aún no tine tiene los recursos para iniciar su ejecución.
* **Listo**: El proceso tiene todo lo que necesita para ejecutarse, excepto el procesador, es decir debe esperar que el sistema operativo le asigne un "turno de proceso".
* **En ejecución**: El proceso tiene todo lo necesario y se ejecuta.
* **En espera**: Durante su ejecuión, el proceso tiene necesidad de algo más de lo que le fue asignado. Ya sea un recurso, información o un permiso.
* **Terminado**: El proceso terminó su ejecución, y está en la tarea de devolver los recursos que le fueron asignados.
![Estados de un proceso](http://cidecame.uaeh.edu.mx/lcc/mapa/PROYECTO/libro26/Diagrama_de_procesos.png)

### Gestión de memoria
### Comunicación y sincronzación entre proceso
### Construcción y ejecución de los programas