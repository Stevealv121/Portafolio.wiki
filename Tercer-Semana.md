# 25/2/20

Main functions malloc,free c
        
Main functions free,new c++

### Memory management in java

Main features
* less bugs, mas productivo
* slower, gasta tiempo liberando bloques de memoria

Garbage collector
* Lista/Grafo referenciando al heap
* Making phase: Lista de referenciados y lista de los que no. 
* Relocating phase: Variables sin referencia sin marcas, procede al proceso de desfragmentacion.

### Endianness

Little endian & big endian

Big-endian is an order in which the "big end" (most significant value in the sequence) is stored first (at the lowest storage address). Little-endian is an order in which the "little end" (least significant value in the sequence) is stored first.


# 27/2/20

### UML
* Lenguaje de modelado(standard)
* Planos de software
* SDLC(ciclo de vida)
* Notacion formal para ing.computadores (architects blueprints)


Modelamos (simplificacion de la vida real, abstraccion)
* Comunicar la estructura y el comportamiento del sistema
* Ver y controlar la arquitectura
* Entender el sistema

Asi podremos modelar el manejo de riesgo de nuestro software.

* Modelo funcional
* Dynamic model
* Object model

### Diagrama casos de usos(modelo funcional)

* Transacciones entre los actores del sistema.
* Comportamiento entre el sistema y los actores, manejo de mensajes
* include(dependencia, obligacion de ejecutar el caso de uso)
* extend una posibilidad de ejecutarlo
* association
* generalizacion(herencia)

* flujo basico
* flujos alternativos
* especificacion de casos de usos

### Object model (diagrama de clases)
* metodos atributos, y su relacion
* asociasion,dependencia y generalizacionentre dos clases.
* el role name si se utiliza aso. o gene. y la multiplicidad

**Balance, planning & code**
Be professional
* Project manangment
* Metodologias de software
* Standars frmaeworks
* Best practices*
* Tools
 
Muy relacionado con el paradigma programacion orientada a objetos.

[agregacion vs composition](https://www.seas.es/blog/informatica/agregacion-vs-composicion-en-diagramas-de-clases-uml/)


### Objetos
* Metodos
* Atributos
* Comunicacion mediante mensajes

* Encapsular el estado interno del objeto
* Firma method name,parameters and return value
* el conjunto de metodos es la interfaz del objeto, los metodos encapsulados no forman parte de la interfaz

Clase me permite crear objetos apartir de la instanzacion mediante la instancia de la clase.

Una instancia representa el espacio en memoria.

**Herencia**
* Sub clase heredea de una clase padre
* Hereda todos los metodos excepto los privados

**Clase abstracta** una clase que no se le crea instancias, la clase padre se vuelve una abstracta, se vuelve una interfaz para las clases hijas, concrete class(clases hijas).

* Metodos no definidos, metodos asbtractros
* Las clases hijas van a definir el detalle de la implementacion
* Sobreescribir metodo heredado de un padre, comportamiento
* Sobre carga mas de un metodo con el mismo nombre pero diferenciado los valores del parametro.

**Polimorfismo:** Aplicarle sobreescritura al metodo de la clase padre, aplica dynamic binding, relacion en tiempo de ejecucion. La sustitucion es llamada poliformismo.

**Composition:** dos objetos trabajando juntos para obtener un resultado.

Best software: Sistema alta cohesion y bajo acoplamiento.

* Acoplamiento: el grado de indepencia entre modulos y clases.
* Cohesion: grado de relacion de los elementos de cada clase. 

Un sistema deberia tener relacion entre todos los modulos, depender de mucho de otro modulo es mejor fusionarlos.

BC: Reducir el impacto de los cambios.
