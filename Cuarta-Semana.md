3/3/2020

class diagram realization
eje:choice block(popup o radiobutton)las dos clases terminan de hacer la implementacion de la interfaz(chioceblock) windows o linux

Diagrama de componentes

Relación entre módulos

Modulo:agrupamiento lógico de clases

Diagrama de producción(deployment diagram)

componentes o paquetes que se debe de instalar a la hora de producción(lanzamiento o mantenimiento)

Diagrama de secuencia

se utiliza para formalizar el comportamiento de ámbito de un sistema, visualización para cumplir las funcionalidades del sistema(historia de usuario)
eje: watch user relacion entre objetos para completar el funcionamiento del sistema.

patrones de diseño

Regularidad discernible (algo identificable)

solución re utilizable relacionado a software
Da una guía

*Name
*Context(problema)
*Solucion
*Consequencias

Design pattern books

Categoria

*Proposito: what pattern does en antes de ejecución,creational,structural,behevioral
*aLCANZE: para clases o para objetos,class, object en tiempo de ejecucion

Creational;proceso de creacion de objetos(prtroceso previo).abstraer el proceso de instacion, ayuda a q el sistema sea independiente de la creacion composicino o representacion de los objetos
*encapsular el conocimiento de las clases concretas(se pueden crear instancias)
*esconder el proceso de instanzacion
Builder: separar la producción de un objeto complejo mediante diferente procesos de construcción.
cuando aplica: objetos complejos, diferentes tipo deobjeto,diferentes representaciones deun mismo objeto
director
robots.
consecuencias
*encapsula el proceso de ensamblaje
*una nueva miplemtacion solo creo un nuevo builder para q se encarga de una
*multiples directores para reutilizar builders
*el director solo da el producto final,como se crearno no se sabe

Estructurales

composición de clases para lograr estructuras mas grandes
o para realizar(agregar) nuevas funcionalidades

Estructural(composición de clases y objetos)
Facade(solitud y como la manejo)-redireccionar 
simplificando interacción cnoun subsistema complejo
restringir a los subsistemas, solo solicitud al facade
propósito: proveer una interfaz identificada a un set de interfaces de un subsistema,para q este sea mas sencillo de utilizar

ejemplo: compiler-->compile()
cuando aplica:
*usuario simplifcarle la vista del programa
*subsistemas entrada
*desacoplando: la relacion de los clinets con los subsistemas

consequencias
*esconder al cliente los componentes del subsitema
*bajo acoplamiento entreclientes y sistemas
*complejo quitar

Adapter
PROPOSITO:clases o objetos incompatibles trabajar juntas(adptadores tomas de corriente)
ESTRUCTURA: 
colaboraciones crea un intermediario para realizar todas las funciones necesarias
cuando aplica:
*trabar clases incompatibles
*reutilizar codigo
consequencias class adapter
*no trabajhr cuando se quiera trabajr con subcalse
*nos permite sobreescribir
consquncias on abjtec
*add funcntionality to all adaptees
*hrader to override adptee behavior


Comportamiento(definir forma de interacción clases y objetos, o dividirse responsabilidades para cumplir ciertas o nuevas funcionalidades) 

Observer

propósito: definir una dependencia uno a muchos, objeto cambiar estado otros objetos notificados de forma automática

stucture:

colaboraciones:
en algunos casos, el observado nosabe cuantos observadoes el tiene, para eso se crea el observer(hubo en cambio en mi, me basta o necesito mas informacion,okayt todo el estado especificado.

cuando aplica:
*abrtascion dos aspectos(elemtos depende de otro)
*cambio de objeto en cambiar en otroas np se sabe cuantos son esos otros

consequencias:
*comunicacion massiva
*decopla subjetc and observer
*unexpected updates
*is hard to for observers know what changed

Chain of responsability

proposito: evitar el acoplamiento entre el emisor y el receptor, se manda un mensaje corre el ciclo hasta que el objeto que tenga esa resposabilidad pueda cumplir esa funcion. multiples receptores->atender problema(disponibilidad)

cuando aplica:

*mas de un objeto para atender solicitud-_ se la manda a varios y escoge el que tenga disponibilidad
*

conseuqences
*reduce el acoplamiento
*sender and receiver no have explicit knowledge
*adding flexibilidad funciones
*no se garantiza de q se gestione la solicitud (nadie pudo atenderla)

# 5/3/2020

Software Product Quality

*Calidad en el proceso
*Calidad en el producto especifico

Quality Assurance(proceso)

cum,pplir normas y estandares
development or maintenance process

producto cumple con los objetivos minimos.buemno pero no calidad

Quality Control(valida calidad en el producto)

Evaluar que cumple con las expectativa, rendimiento

Testing(aseguramiento de la calidad)

Actividad para calcular la calidad, ejecutar pruebas 

ISO calidad: el grado de completar los requerimientos:
*funcionales(carateriscas de funcionalidades del programa)(que quiero)
*Non-funcionales(como quiero)(relacionados a calidad(eje:que tarde 5 segundos))

ISO/IEC 9126-1 Software quality

Cuatro parte
*Modelo calidad: define atributos de calidad internos(staticos,codigo,arquitectura) y externos(comportamiento del software antes ciertas circunstancias
*metricas internas
*Metricas externas
*Calidad en el usao de metrics

Enfocado en qc(en el producto)

<Categorias(externos e internos de calidad)
funcionalidad: que tmabien esta en proporsion las herramientasa utliziadas
Confiablidad: mantener rendimiento despues de un tiempo, similar al inicio
Usanilidad: que tan facil sea de usar
efficienxcy: que tab bien sea el uso de los recursos
mantenibilidad: que tan facil odificil es hacerles cambios al software
portabilidad: facilidad de un sistema para ejecutars en otro ambiente

Para cumplir se establece métricas,para cada categoría

Aiming for maintenability

