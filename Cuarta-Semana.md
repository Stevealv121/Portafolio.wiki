# 3/3/2020

Class diagram realization

Eje: choice block(popup o radiobutton). Las dos clases terminan de hacer la implementacion de la interfaz(chioceblock) windows o linux.

Diagrama de componentes

* Relación entre módulos
* Modulo: agrupamiento lógico de clases

Diagrama de producción (deployment diagram)

* Componentes o paquetes que se debe de instalar a la hora de producción(lanzamiento o mantenimiento)

Diagrama de secuencia

* Se utiliza para formalizar el comportamiento de ámbito de un sistema
* Visualización para cumplir las funcionalidades del sistema(historia de usuario)
* Eje: watch user relacion entre objetos para completar el funcionamiento del sistema.

### Patrones de diseño

Regularidad discernible (algo identificable). Solución re utilizable, relacionado a software. Da una guía.

* Name
* Context(problema)
* Solucion
* Consequencias

**Design pattern books** Design Patterns: Elements of Reusable Object-Oriented Software

**Categoria**

* Proposito: what pattern does, antes de ejecución,creational,structural,behevioral
* Alcanze: para clases o para objetos,class, object en tiempo de ejecucion

### Creacional

**Creational:** Proceso de creacion de objetos (proceso previo).
* Abstraer el proceso de instacion, ayuda a que el sistema sea independiente de la creacion composicion o representacion de los objetos.
* Encapsular el conocimiento de las clases concretas(se pueden crear instancias)
* Esconder el proceso de instanzacion

Ejemplo
 
**Builder:** separar la producción de un objeto complejo mediante diferente procesos de construcción.

Cuando aplica:
* objetos complejos
* diferentes tipos de objetos
* diferentes representaciones de un mismo objeto
Eg: director robots.

Consecuencias
* Encapsula el proceso de ensamblaje
* Una nueva implementacion, solo crea un nuevo builder que se encargue
* Multiples directores para reutilizar builders
* El director solo da el producto final, como se crearon no se sabe

### Estructurales

Composición de clases para lograr estructuras mas grandes
o para realizar(agregar) nuevas funcionalidades.

Estructural(composición de clases y objetos)

**Facade**(solitud y como la manejo)-redireccionar
 
* Simplificando interacción con un subsistema complejo
* Restringir a los subsistemas, solo solicitud al facade


Propósito: proveer una interfaz identificada a un set de interfaces de un subsistema, para que este sea mas sencillo de utilizar. Ejemplo: compiler-->compile()

Cuando aplica:
* Usuario simplifcarle la vista del programa
* Subsistemas entrada
* Desacoplando: la relacion de los clientes con los subsistemas

Consequencias
* Esconder al cliente los componentes del subsistema
* Bajo acoplamiento entre clientes y sistemas
* Complejo quitar

**Adapter**

PROPOSITO: clases o objetos incompatibles trabajar juntas (adptadores tomas de corriente).

ESTRUCTURA: colaboraciones, crea un intermediario para realizar todas las funciones necesarias.

Cuando aplica:
* Trabar clases incompatibles
* Reutilizar codigo

Consecuencias( class adapter )
* No trabajar cuando se quiera trabajar con subclase
* Nos permite sobreescribir

Consecuencias( on object )
* Add functionality to all adaptees
* hrader to override adaptee behavior

### Comportamiento

Definir forma de interacción clases y objetos, o dividirse responsabilidades para cumplir ciertas o nuevas funcionalidades. 

**Observer**

Propósito: definir una dependencia uno a muchos, objeto cambiar estado otros objetos notificados de forma automática.

Structure: /..

Colaboraciones:

En algunos casos, el observado no sabe cuantos observadoes el tiene, para eso se crea el observer (hubo en cambio en mi, me basta o necesito mas informacion,okay, todo el estado especificado).

Cuando aplica:
* Abstraccion dos aspectos (elementos depende de otro)
* Cambio de objeto, en cambiar en otros no se sabe cuantos son esos otros

Consequencias:
* Comunicacion masiva
* Decopla subject and observer
* Unexpected updates
* Is hard to, for observers know what changed

**Chain of responsability**

Proposito: evitar el acoplamiento entre el emisor y el receptor, se manda un mensaje corre el ciclo hasta que el objeto que tenga esa resposabilidad pueda cumplir esa funcion.

Multiples receptores->atender problema(disponibilidad).

Cuando aplica:
* Mas de un objeto para atender solicitud-> se la manda a varios y escoge el que tenga disponibilidad

Consecuencias:
* Reduce el acoplamiento
* Sender and receiver, dont have explicit knowledge
* Adding flexibilidad, funciones
* No se garantiza de que se gestione la solicitud (nadie pudo atenderla)

# 5/3/2020

### Software Product Quality

* Calidad en el proceso
* Calidad en el producto especifico

**Quality Assurance (proceso)**

* Cumplir normas y estandares
* Development or maintenance process

Producto cumple con los objetivos minimos/bueno, pero no calidad.

**Quality Control (valida calidad en el producto)**

Evaluar que cumple con las expectativa, rendimiento.

**Testing (aseguramiento de la calidad)**

Actividad para calcular la calidad, ejecutar pruebas. 

ISO calidad: el grado de completar los requerimientos:
* Funcionales (carateriscas de funcionalidades del programa)(**que quiero**)
* Non-funcionales (**como quiero**)(relacionados a calidad(eje:que tarde 5 segundos))

**ISO/IEC 9126-1 Software quality**

Cuatro partes
* Modelo calidad: define atributos de calidad **internos** (estaticos, codigo, arquitectura) y **externos** (comportamiento del software antes ciertas circunstancias).
* Metricas internas
* Metricas externas
* Calidad en el uso de metricas

Enfocado en QC (en el producto).

**Categorias (externos e internos de calidad)**

* Funcionalidad: que tambien esta en proporcion las herramientas utlizadas.
* Confiablidad: mantener rendimiento despues de un tiempo, similar al inicio
* Usabilidad: que tan facil sea de usar
* Eficiencia: que tan bien sea el uso de los recursos
* Mantenibilidad: que tan facil o dificil es hacerles cambios al software
* Portabilidad: facilidad de un sistema para ejecutarse en otro ambiente

Para cumplir se establece métricas, para cada categoría.

Aiming for maintenability.

