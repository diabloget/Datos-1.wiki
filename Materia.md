### Tema: Programación orientada a objetos    
➝ **Breve introducción a Java.**  
   
* Java es un lenguaje de programación orientado a objetos.
* Se rije con la filosofía "write once, run anywhere" (es portable).
* Al compilar no se genera lenguaje máquina, si no que se genera un código intermedio conocido como ByteCode.
* La única máquina capaz de ejecutar el ByteCode es la "Java Virtual Machine" o JVM.
* La JVM es especificada por Oracle y es implementada por varias empresas, es decir, existen difrentes marcas de JVM: Oracle, IBM...
* En una computadora pueden correr varias instrucciones de JVM.
* Cada proceso de Java se ejecuta en una JVM aparte.
* Java + JVM + utilidades para programar conforman una plataforma de software para el desarrollo de aplicaciones de usuario final.
  
**Existen Varias Plataformas en Java:**  
 * SE (Estándar)  
 * ME (Móbiles)  
 * EE (Servers)  

**Java se distribuye en varias formas:**  
 * JRE ➝ Mínimo para ejecutar un programa en Java.  
 * JDK ➝ JRE + SE  
 * Servidores de aplicaciones ➝ Implementación de EE  

![Diagrama de Java ](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Diagrama%20Funcionamiento%20de%20Java.png)


*******


### Tema: Programación Orientada a Objetos.
➝ **Paradigmas de programación.**  

* En general es una forma de ver/entender/modelar el mundo.
* En el ámbito del software, es un estilo fundamental de programación.

** Determina cómo el programa ¨Ve¨ el mundo.**
* Determina cómo debe ser utilizado el lenguaje por el programador.
* Algunos lenguajes son multiparadigma.
   ➝ No se hace una selección explícita en el código.

** Hay cuatro paradigmas principales.**
➝ Funcional.  
➝ Lógico.  
➝ Imperativo.  
➝ Orientado a objetos.  

** ➝Paradigma Lógico.**
* El mundo se modela mediante predicados lógicos.
* Se aplica directamente principios de matemática discreta.
* Poco utilizado en aplicaciones comerciales.
* **Prolog** es el principal lenguaje.

**➝Paradigma Funcional.**
* El mundo se modela como funciones matemáticas.
* Lenguajes 100% funcionales:
  ➝ **Lisp**  
  ➝ **Scheme**  
* Permite declarar funciones por parámetro, retomar funciones, entre otras.
* Muchos lenguajes modernos han incorporado este paradigma por conveniencia.
* Expresiones Lambda.

**➝Paradigma Imperativo.**
* El mundo se modela como instrucciones, pasos, procedimientos.
* Ampliamente utilizados en aplicaciones comerciales.
* Tienden a ser muy eficientes (generalmente compilan en lenguaje máquina).
* Gramaticalmente simples.
* Se consideran como nivel de obstrucción bajo.
* Ejemplos:
  ➝ **C**  
  ➝ **C++**  

** ➝Paradigma Orientado a Objetos.**
* El mundo se modela como objetos del mundo real junto con su interacción.
* Muy naturales para el ser humano.
* Facilitan la re-utilización de código.
* Mayoritariamente, no generan lenguaje máquina.
* Posee muchas estructuras sintácticas.
* Ejemplos:
  ➝ **Java**
  ➝ **C++**
  ➝ **Python**
  ➝ **Javascript**


Diagrama de los tipos primitivos y de referencia (**Java**)

![Diagrama primitivo y referente](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Ejemplos%20Primitivos%20y%20referentes.png)


*******

**Conceptos básicos de la programación orientada a objetos.**  

**Objetos:**
Es abstracto. Se caracterizan por tener atributos y comportamiento. Todos los objetos son referencias. Todos los atributos deben ser por general privados.

**Abstracción:**
Modelar algo dependiendo de las características según del problema que tengo que solucionar, dejando de lado todo aquello innecesario o complejo.

**Encapsulamiento:**  
* Modificadores de Acceso: 
 ➝ Private  
 ➝ Public  
 ➝ Protected  
 ➝ Friendly (Default)  

public class Persona(){  
        private String nombre;  
        public int edad;  
        protected long ID;  
        String Apellidos;  
}  


**Herencia.** 
* Se dan Override y polimorfismo.

![Ejemplo herencia](https://img-19.ccm2.net/9rQdzJHTWjmV47InEf9bHsdEySA=/c7d86be8b54b441fa0142862d79be814/ccm-encyclopedia/java-images-arbo.gif)

**➝ Override:**
class Ave{
     ...
     public void volar(){
          sys.out("Estoy volando");
     }
*******
class Avestruz extends Ave{
     public int edad = 10;
     @Override
     public void volar(){
          sys.out("No puedo volar");
     }
**➝ Polimorfismo.**
   ➝ Es parte del concepto de herencia.    
   ➝ Es la habilidad de tratar a un hijo como un padre.  
   ➝ Reemplazar comportamientos del padre. 

*******

**Tema: Diagramas de clases y patrones de diseño**

SDLS (Software Development Life Cicle)
* Recopilación de requerimientos ➝ Análisis de requerimientos ➝ Diseño de software ➝ Implementación ➝ Pruebas ➝ Instalación y mantenimiento.

La ingeniería de software trata de crear código/software de calidad. El software de calidad puede ser determinado por varios aspectos como que sea funcionable, mantenible, reusable y que se ajuste al tiempo y presupuesto del proyecto.

**Modelo Cascada:**
Condujo a la crisis del software en los 80. Se duraba mucho tiempo para entregar el producto y cuando se hacía el software ya no era necesario. Además por su estructuctura se tornaba casi imposible realizar cambios al proyecto, pues se tendría que devolver a etapas más tempranas, significando más dinero y tiempo invertido. Por otro lado, no existía una comumicación con el cliente de manera constante.  

**Modelo en espiral:**

![Spiral ejemplo](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Spiral-Model-In-SDLC.png)

Se realizan entregables de manera constates lo que permite realizar cambios a lo largo del proyecto. Es iterativo incremental. Las formas más comunes de este modelo es el Rational Unified Process, sin embargo, fracasó. De este modelo sale el UML.  
* Agile: Scrum, XP

**Diseño Orientado a Objetos**
* Modelo para guiar el programador durante el proceso de diseño de software bajo el paradigma OO.
* Provee un conjunto de principio para calificar que tan bien está el diseño de software.

**Primera fase: Modelo Conceptual**
* Entender el dominio del problema y crear un modelo conceptual. Este modelo se puede hacer a criterio del diseñador.
* Debe ser fácil de entender.
* Story Board.
* ¿Cómo calza el software en el cuadro completo?

**Segunda fase: Análisis**
* Construir historias de usuario/requerimientos.
* User stories siguen un formato: " yo como _rol quiero ser capaz de __acción__con el fin de objetivos
* Se pueden crear prototipos para entender mejor el problema.

**Tercera fase: Arquitectura**
* Definir la estructura de la solución para cumplir los requerimientos funcionales y de calidad.
* Documentar las decisiones.

**Cuarta fase: Diseño detallado**
* Construir de forma iterativa un diseño detallado del sistema a construir.  
 ➝ Pase 1: Identifique las clases.    
    ➝ Busque los sustantivos en las historias de usuario.    
    ➝ Algunos sustantivos se convertirán en clases. Otros se eliminarán y otros se unen.  
    ➝ Las clases deben tener una sola responsabilidad.  
 ➝ Paso 2: Identifique asociaciones.  
    ➝ Identificar cómo interactuán las clases entre sí.  
    ➝ Una asociación tiende a convertirse en una atributo.  
 ➝ Paso 3: Identifique atributos y métodos.  

**Patrones de diseño**
* Un patrón de diseño es una regularidad.
* En el software hay regularidades o problemas recurrentes.
* Reutilizar buenas soluciones es una buena práctica convencida por los ingenieros software. Basar nuevas soluciones en experiencias previos.  

**Patrón de diseño:**
* Solución general para un problema común en un contexto dado.
* Es una buena práctica.
* Son conocidos por muchos profesionales a nivel mundial.  

**Existen tres tipos de patrones de diseño:**
* Creacionales: Determinan cómo crear objetos.
* Estructurales: Cómo usar objetos entre sí mediante composición.
* De comportamiento: Cómo comunicar objetos sin componerlos directamente.  

**Patrones Factory:**
Crea una clase factory que crea objetos concretos mediante un selector. El caller no conoce las clases concretas.
 
interface Dog {   
     void bark();  
}  
class Rottweiller implements Dog {  
     public void bark() {  
    }  
}  
class Poodle implements Dog {  
     public void bark() {  
    }  
}  
class Dog_Factory {  
     public static Dog getDog(DogTyped d) {  
         if (d==DogTyped.BIG){  
             return new Rottweiller();  
         } else if (d==DogTyped.SMALL) {  
             return new Poddle();  
         } else {  
             throw new Exception("Unknown Dog typed");  
     }  
}  
enum DogType {  
    SMALL,  
    BIG;  
}  

**Facade:**
Crea una clase que funcione como fachada para un subsistema complejo. El caller interactúa con el facade y no como con el subsistema directamente.  

**Singleton:**
Patrón que permite restringir la instancanciación de una clase. Únicamente se puede instanciar una sola clase.  

public class Singleton(){
        private static Singleton instance = null;
        private Singleton(){}
       public static synchronized Singleton getInstance(){
           if(instance == null){
                    instance = new Singleton();
           }
           return instance;
       }
}



*******

### Estructuras de datos lineales.
**➝ TDA:Tipos de datos abstractos**
* Fundamento matemático.

**Tipos de estructuras de datos**
* Listas enlazadas
 ➝ Soporta operaciones como add, addFirst, addLast, remove, removeFirst.
* Árboles.
* Grafos.
* Colas/pilas. 
* Set/Conjuntos  
* Maps/Diccionarios.  
* Array.  
 ➝ Colección finita y bien definida de elementos de x tipo.    
 ➝ Cada elemento esta contiguo uno al otro en memoria.    
 ➝ int[] = new int[x]    
  
 ➝ Pros: Rápida lectura y escritura  
  
 ➝ Contras:  
    ➝ Inserción/Eliminación si no hay especies.   
    ➝ No puede crecer/decrecer en demanda. 
* Matrices.  
 ➝ Es un array multidimensional.    
 ➝ Tiene filas y columnas.     
  
**Listas Enlazadas**
* Estructura de datos dinámica
* Crece o decrece por demanda
* No está contigua en memoria 
* Lista secuencial de los elementos 
* Cada elemento es un nodo 
* Un nodo es un objeto compuesto por dos elementos:  
 ➝ EL valor que guarda un dato.  
 ➝ Referencia al siguiente elemento de la lista.  
 ➝ La lista tiene una referencia al primer elemento.   
 ➝ La referencia al primer elemento debe protegerse.  
 ➝ El último nodo apunta a null.    

class Nodo {   
    private int dato;  
    private Nodo siguiente;  
    public Nodo(int dato){  
         this.dato = data;  
         this.siguiente = null;  
    }  

public class list {  
     private nodo first;   
     public list(){  
         this.first = null;   
     }  
    public void addLast(int e){  
         if(this.first==nulll){  
               this.first = new Nodo(e);  
         }else{  
           Nodo current = this.first;  
           while(current.next != null){  
                current = current.next;  
          }
         current = current.next;  
    }  
     
}  
  

**Listas Circulares**
* Es una lista en la que cada nodo tiene un sucesor y un predecesor.
  ➝ El sucesor del ¨último¨ es el ¨primero¨.
  ➝ el predecesor del ¨primero¨ es el ¨último¨.
* Iniciando en cualquier nodo, se puede recorrer la lista completa.
Dibujo.  
* El ¨first apunta al último elemento¨.
* Son útiles cuando se necesita acceder rápidamente al inicio/fin de la lista.
* El recorrido se detiene cuando el current es igual a first.

**Pilas**
* Conjunto de elementos colocados sobre el otro.
* Únicamente se puede acceder al último elemento insertado.
* Siempre se inseta al final (El final se llama tope).
* Naturaleza LIFO (Last input, first output).
* tiene 3 operaciones:
  ➝ Push: insertar n elemento en el tope.
  ➝ Pop: Eliminar el elemento en el tope.
  ➝ Peek: Ver el elemento en el tope.
* Se puede implementar con listas o con Arrays.

`
 Class Stack {
     private int maxsize;
     private Object[] Stackarray;
     private int topPosition = -1;

     void push(Object newObject) {
         if(topPosition < maxsize) {
             stackarray[++topPosition] = newObject;
         }
     }
 Object pop() {
     return stackarray[topPosition--];
 }
`
**Algorímos de Ordenamiendo**
 ➝ Mantener listas de elementos ordenados es importante para facilitar las búsquedas.
 ➝ Una lista de elementos desordenados no permite realizar búsquedas de manera eficiente.
 ➝ Hay muchos algoritmos de ordenamiento.
 ➝ La meta es encontrar algoritmos cada vez más eficientes.

**Selection Sort**
* Consiste en buscar el menor elemento, sacarlo de la lista, ponerlo en otra y repetir hasta que la lista original esté vacía.
* Este enfoque es costoso en términos de espacio.
* Se puede mejorar.

![Selection Sort fotito](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Selection%20Sort.jpeg)

static void selectSort() {
    int end ? size-1;
    far(int current=0; current < end; current ++) {
        swap(current, minimo(current,end));
    }
}

**Buble Sort**
* Consiste en "empujar" el mayor hacia el final de la lista.
* Únicamente se compara el elemento adyacente.

![Bubble Sort fotito](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Bubble.jpeg)

**Insertion Sort**
* La lista se divide en dos partes.
 ➝ Elementos Ordenados.
 ➝ Elementos Desordenados.
* El algoritmo saca el primer elemento de la lista desordenada y lo inserta en la lista ordenada.
* No existe dos listas apartes, la división es "lógica".
* Al insertar en la lista ordenada, se van corriendo los elementos hasta encontrar la posición que le corresponde al elemento por insertar.

void insertionSort(int[])A {
    intin=0
    intout=0
    for(out=1; out < Alenght; out++) {
        int temp = A[out];
        in=out,
        while(in > 0 && A[in-1]>=temp) {
            A[in]=A[in-1];
            --in;
        }
        A[in]=temp
    }
}

**Merge Sort**
 ➝ Parte el array en dos.
 ➝ Llama recursivamente en cada mitad.
 ➝ Cuando la recursión llega a array de un elemento, se devuelve y empieza a unir un orden cada subarray.


*******

**Quick Sort**   
* El más popular de los algoritmos de ordenamiento.   
 ➝ El más rápido en la mayoría de clases.   
 ➝ Particiona el arreglo en dos y se llaman recursivamente en cada mitad.     
* El paso inicial es calcular el pivote. El pivote es el elemento central del arreglo.  
* Internamente compara los elementos previos y posteriores al pivote contra el valor del pivote.  
* Hace swap a los elementos para colocarlos en la mitad que le corresponde.  
* Cuando los indeces se cruzan, se recorre en cada mitad.  
    

*******

**Radix Sort**
* Utiliza un enfoque distinto al resto de algoritmos de ordenamiento vistos hasta el momento.
* Los algoritmos vistos consideran la llave (el elemento de la lista) como una unidad indivisible.
 ➝ Por ejemplo 100 se considera como el número 100.
* Sin embargo, Radix Sort divide la llave en cada uno de sus dígitos y ordena por cada uno de estos.
* Radix = base/raiz del sistema numérico.  
 ➝ Si se ordenan números en base 10, radix = 10  
 ➝ Si se ordenan números en base 2, radix =2  

**Binary Search**
* Busca un elemento en una lista/array ordenado.
* Compara el elemento central del array contra el elemento buscado.
* Si el central == buscado, termina.
  sino: 
  - Central > buscado, se busca en la mitad inferior
  - Central > buscado, se busca en la mitad superior

***

### Tema: Árboles Binarios.
* Un árbol es una estructa de datos jerárquica, es decir, la forma en la que se conectan los elementos permite identificar niveles de importancia.  
* Los árboles se componene de nodos. Cada nodo contiene un dato y una o más referencias a otros nodos.  
* En un árbol binario, cada nodo tiene a lo sumo dos nodos.  
* Existen árboles binarios N-arios, en los que los nodos pueden tener más de dos nodos.
* Estructura básica de un árbol binario:

![Árbol binario](https://hhmosquera.files.wordpress.com/2014/05/arbol1.png)

**¿Cómo se define un nodo en Java?**
class Nodo {  
    int element;  
    Nodo right;   
    Nodo left;   
}  

**¿Cómo se define el árbol?**
class BST {  
    Nodo root = null;  
    boolean isEmpty(){  
      return root == null;  
    }  
}  

**¿Cómo se busca en el árbol?**
boolean contains(int e){  
     return this.contains(e, root);  
}  
private boolean contains(int element; Nodo current){  
    if(current == null){  
         return false;  
    } else if (element < current.element){  
         return contains(e, current.left);  
    }else if(element > current.right){  
         return constains(e, current.right);  
    }else{  
       return true;  
    }  
}  

**¿Cómo se elimina un elemento en el árbol?**
* Hay tres posibles escenarios:
 ➝ Si el nodo que se elimina es un hijo:  
   ➝ En este caso simplemente se "rota" la referencia. * Si el nodo por eliminar tiene un solo hijo.  
   ➝ En este caso, se salta el nodo por eliminar y su hijo lo remplaza.  
 ➝ Si el nodo por eliminar tiene dos hijos. En este caso:  
   ➝ Se busca el elemento menor en el subárbol derecho o el mayor en el subárbol izquierdo.  
   ➝ Se copia el elemento encontrado en 1 el nodo por eliminar.  
   ➝ Se ejecuta el proceso de eliminación a partir de la posición en la que se copió el elemento encontrado en 1. 

private Nodo remove(int e; Nodo c){  
    if(nodo == null){  
          return null;  
    }  
    if (e < c.value){  
         c. left = remove(e, c.left);  
    }  
    else if(e > c.value){  
        c.right = remove(e, c.right);  
    }  
    else if(c.left != null && c.right != null){  
        c.value = findmin(c.right).value;  
        c = c.right = remove(c.value. c.right);  
    }else{  
        c. left != null ? c.left : c.right;  
    }  
    return c;  
}  

**¿Cómo encontrar el mayor/menor?**
public Nodo findMin(){  
    return this.findmin(this.root);  
}  
private Nodo findMin(Nodo current){  
    if(current==null){  
        return null;  
    }else if(current.left==null){  
        return current;  
    }else {  
        return findMin(current.left);  
    }  
}  
  
**¿Cómo se incerta...?**

** Árboles AVL **
* Uno de los supuestos de los árboles es que proveen búsquedas rápidas.  
* Dependiendo del orden de inserción se puede obtener un árbol binario degenerado:
* ¿Qué sucede en este caso?
 ➝ Se pierde la rapidez para buscar y se reduce a una búsqueda secuencial.  
* AVL significa Adelson-Velskii-Landis.
* Es un árbol binario de búsqueda con una combinación de balance para asegurar que la búsqueda sea óptima.  
* La altura a la izquierda no puede diferir en más de 1 con respecto a a la derecha. 
* Niveles de un árbol. 
* La altura de un árbol es el nivel máximo + 1.
* Cada nodo tiene el factor de balance como atributo.
** ¿Cómo se inserta en un AVL? **
* Igual que en un BTS.
* Puede resultar en una violación de balance.
* En caso de violación. se aplica una rotación. 
* Hay varios casos. 
* El balance en cada nodo no puede difererir en -1,0,1.

***

**Árboles B**
* Sean árboles n-arios (de más de 2 hijos).
* Optimizados para estar almacenados en el disco. Los árbolesvitos hasta el momento asumen están en memoria completamente.  
 ➝ No es factible hacer 
* El problema de tener una estructura en disco es la latencia asociada a ésta.
* Los discos son sumamente lentos en comparación a la memoria principal.
* Los B-Trees están optimizados para no tener tantas operaciones en el disco.
* Los B-Tree reducen la profundidad del árbol.
* Siempre está balanceado.
* Los nodos se llaman páginas.
* A excepción de la raíz, los nodos siempre están edio llenos.
* Un B-Tree de orden m tiene lassiguientes características.  
 ➝ Todos las hojas están en el mismo nivel.  
 ➝ Todos los nodos tienen a lo sumo m ramas (y m-1 llaves)  
 ➝ Como mínimo cada nodo (excepto la raíz) tiene al menos m/z ramas.  
* Un B-Tree gráficamente:

![B-TreePicture](https://static.javatpoint.com/ds/images/b-plus-tree.png)

Árboles de expresión.
* Una expresión es una secuencia de "tokens" (Componentes léxicos que siguen una estructura específica)
 ➝ Operadores/palabras clave...
* Un árbol de expresión es un árbol binario con las siguientes propiedades:
 ➝ Cada hoja es un operando.    
 ➝ Cada raíz son operadores.  
 ➝ Cada subárbol es una subexpresión.  
* Los compiladores usan árboles de expresión extensamente:
 a*(b+c)+d
![Arbol expresivo 1](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Untitled%20Diagram.png)

* Para convertir el árbol o expresión, simplemente se debe recorrer el árbol con alguna de las siguientes formas:
 ➝ Infijo (hijo izq, raiz, hijo derecha)
 ➝ Postfijo (izquierda, derecha, raíz)
 ➝ Pre-fijo (raíz, izquierda, derecha)  
    infijo(nodo) {  
        if(nodo!=null) {  
            if(nodo == operador) {  
                print '('  
            }   
            infijo(nodo.izq)  
            print nodo.valor  
            infijo(nodo.derecho)  
            if(nodo ==operador) {  
                print '('  
            }  
        }  
...    

((x+y) * (a-b)) es equivalente al siguiente árbol:  
![Diagrama árbol expresivo 2](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/arbol%20expresivo%202.png)

***
**Estructuras de datos generales**
* Los grafos son estructuras de datos generales aplicables en muchas áreas como
 ➝ Sociología.
 ➝ Química.
 ➝ Geografía.
 ➝ Criminología.
* Un grafo g agrupa entidades que representan conceptos.
* Se compone de vértices/nodos que representan cada entidad y de aristas/arcos que representan relaciones entre los nodos.
![Graph 1](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Diagrama%20de%20datos%20generales1.png)
G={V,A}
v={1,2,6}
A={(1,2), (2,1), (2,6), (6,2), (1,6), (6,1)}
* Un grupo puede ser dirigido o no dirigido. El ejemplo anterior es un grafo no dirigido. El siguiente es un grafo dirigido.
![Graph 2](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Estruct%20Gen%20Grp2.png)
G={V,A}
v={1,2,6}
A={(1,2), (1,6), (2,6), (6,2)}
* Los arcos pueden traer magnitud creando un grafo con peso.
![Graph 3](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Estruct%20Gen%20Graph3.png)

* El grado de un nodo es la cantidad de conexiones en los que participa. 
 ➝ Por ejemplo:  
   Cartago = 5  
* En un grafo dirigido hay grado saliente y entrante.
![Graph 4](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Estruct%20Gen%20Graph4.png)
 Entrante(x) = 3
 Saliente(x) = 2
* Un camino P={V1, V2, V3,...,Vn}, es el conjunto de vértices que conectan V0 ➝ Vn
* Un ciclo es un camino que empieza y termina en el mismo nodo.
* Un grafo es un acíclico si no tiene ciclos.
* Un DAG (directed acyclic graph) es un nodo dirigido sin ciclos.
**¿Cómo se implementa un grafo?**
* Hay dos formas:
 ➝ Matriz de adyacencia.
 ➝ Listas de adyacencia.
*Matriz de adyacencia:
Dado un grafo de n vértices, se construye una matriz nxn dónde cada elemento aij tiene uno de los siguientes valores.
aij = 1 si hay arco de vi-vj, 0 si no.
![Graph 5](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Estruct%20Gen%20Graph5.png)

Si el grafo tuviera pesos, en vez de 1 se pondría el peso y en vez de 0, se pondría infinito.
* Una lista de adyacencia es una lista enlazada donde cada elemento es un nodo de grafo. Cada elemento tiene una lista con las conexiones.

* Elegir entre una y otra forma depende de:
 ➝ Algoritmos por aplicar.
 ➝ Densidad del grafo.
    ➝ Alta ➝ Matriz.
    ➝ Baja ➝ Lista.
**¿Cómo se recorre un grafo?**
* Se recorre dese un nodo específico y hasta recorrer todos los nodos alcanzables.
* Recorrida por anchura. (Fifo)
![Graph 6](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Estruct%20Gen%20Graph6.png)
* Recorrida por profundidad (Lifo).
![Graph 7](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/Estruct%20Gen%20Graph7.png)

******

**Algoritmo de Warshall (Cierre transitivo)
* Permite determinar si hay camino entre cualquier par de nodos del grafo.
* Calcula la matriz de caminos de un grafo G de n vértices representado por la matriz de adyacencia A.
* Define una secuencia de matrices, Pa, P1...,Pn. Los elementos de cada matriz Pn[i,j] tienen un cero si no hay camino, o 1 si hay camino de Vi a Vj a través de Vx. 

![Warshall grafo ](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/diagrama%20Warshall%20grafo%201.png)
![](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/fc2.png)
* ... Así sucesivamente hasa llegar a P5.

** Algoritmo de camino más corto para todos los vértices.
* Se podría aplicar dijkstra para todos los vértices, pero sería ineficiente.
* El algoritmo de floyd-Warshall es más directo para calcular las rutas óptimas para todos los ´vertices.
* El grafo se representa con la matriz de pesos. Si no hay arco/arista se considera infinito.
* La vigonal es infinita.
* Al igual que warshall, genera matrices de nxn. En cada paso, se incorpora un nuevo vértice y se evalúa sus rutas.
* De igual forma, se generan n matrices de predecesores.
![](https://github.com/diabloget/Datos-1/blob/master/Diagramas%20de%20la%20materia/fc1.png)
