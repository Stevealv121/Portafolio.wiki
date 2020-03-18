# 11/2/20

Primer clase, introduccion

# 13/2/20

### Administracion de Memoria 
Como el OS administra la memoria.

Jerarquia de la memoria

1. Memoria cache: pequeña(Mb), muy rapida, costosa y volatil.
2. Memoria RAM: mediana(Gb), velocidad media, a precio mediano y volatil.
3. Memoria de almacenamiento: grande(Tb), lenta, economica y no volatil.

El trabajo del OS es abstraer esta jerarquia en un modelo util y despues administrarla.

Operative system main functions
* Process management
* Memory management
* File & Disk management
* I/O management

El OS se encuentra encima del hardware, provee un API para manejar la computadora y administra los recursos.

### Memoria sin abstraccion

Problema OS en la RAM: No existia seguridad para que otro programa sobreescribiera la memoria donde se alocaba el OS.

**Multiprogramacion**

* Intercambio: Guardar programa en disco, su estado actual, para despues cargar el otro programa.
* Static relocation: Reacomodar el orden de los programos sumandole a todas la direccion de memoria.
* Hilos: Los programas utilizaban el mismo espacio en memoria. En esa epoca solo pocos equipos soportaban esta opcion.

### Bloques de Direcciones

Registro base y limite.
* Base: inicio del progroma en dirrecion de memoria
* Limite: tamaño del programa

Dynamic realocation- reasignacion de memoria por demanda.

### Memoria Virtual

Paginas con memoria fija.
* Se reparten en cada programa
* No importa el orden, ya que el MMU se encarga de administrarlas
 

### Actividad

Se formaron grupos, 6 en total. Cada dos grupos se les asignaba uno de los siguientes temas:
* Sin abstraccion
* Espacios de direcciones
* Memoria virtual

Los grupos que comparten el mismo tema deben escoger quien actua primero. Una vez elegido el orden deberan cumplir las siguientes funciones respectivamente:

**Primer grupo:**
Escribir palabras claves o conceptos indispensables para el entendimiento del tema asignado por el profesor.

**Segundo grupo:**
Explicar el tema asignado usando las palabras propuestas por el primer grupo.

Se aplica la misma dinamica para los grupos restantes.







