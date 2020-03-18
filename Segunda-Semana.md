# 18/2/20

### Memory Layout

![](https://media.geeksforgeeks.org/wp-content/uploads/memoryLayoutC.jpg)

### Stack
* LIFO
* Stack frames
* Llama a una funcion, se inserta en el stack

Stack frames
* Espacios para variables, automaticas para la memoria
* Linea que debe retornar una vez llamado el metodo
* Argumentos, parametros de llamado

Autogestion de memoria, el mismo maneja la memoria.
Tamano conocido (variables).
Interaccion indirecta mediante las llamadas a funciones.

### Heap
* No se gestiona de forma automatica
* Programador actua directamente: Asignando memoria, cambiando el size del bloque (realocar), reasignando memoria(liberando)

Ejemplo C API:
Malloc,calloc,realloc,free.

Algunos lenguajes de programacion nos permiten interactuar con el heap.

Se libera la memoria hasta que termine el main.

Memory leak //free comentado

**Uso Heap**
* Asignar bloques de memoria (estructuras de datos)
* Variables globales
* Estructuras dinamicas (listas...)

**Uso Stack**
* int, double, bool... (variables no crecen dinamicamente)
* Solo si se ocupan en el scope del metodo

**Ventajas y desventajas**

Heap                                     //Stack
* +Lifetime: programmer controls it      //+Espacio memoria temporal, copias locales
* +Size: programmer controls it          //+Se libera automaticamente
* -More work                             //-Short lifetime (life span only specific scope)
* -More bugs                             //-Restricted communication


### Punteros, introduccion

Se interactua con el heap a traves de punteros.

`int *ptr;`

Una direccion de memoria equivale  un integer.
* Chequeo de errores
* Certificar bytes size.
* & operator: asignar el valor del puntero.
* * operator: obtiene el valor al cual apunta (dereferencia).

Utiliza bloque de memoria

Por default lo asigna en cualquier direccion de memoria
* Asignarlo a NULL(igual a cero)

Derefenciar un puntero a nulo, causa un runtime error.

# 20/2/20
### Continuacion punteros
**"&" operator**
Asigna valores (direcciones de memoria)
**"*" operator**
Nos permite obtener el valor del puntero, dereferencia.

**Propiedad: Sharing**

Mas de un puntero apuntando al mismo dato.
* Shallow copy : Dos punteros refereciando al mismo espacio de memoria
* Depp copy : Se crean dos punteros referenciando a diferentes espacios en memoria, con el mismo value se crea una copia en otro bloque.
* memcpy,strcpy

En algunos casos, la copia sera mas dificil de llevar a cabo, estructuras mas complejas.

**Arrays**

Arreglos, espacios contiguos en memoria, por defeault apunta a la posicion incial(0).

`int * vec[3];`

`for (int i = 0; i < vec.length-1; i++)`

`{ printf(*vec + i);}`

`free(vec);`

//Ejemplos ejercicios punteros

### Referencias(en c++ conocido como punteros)
Paso de parametros
* Por valor (copia)
* * caller no ve cambios del puntero
* * calle recibe copia independiente
* Por referencia (direccion de memoria)
* * calle recibe referencia del puntero 
* * caller ve los cambios hechos por el calle


