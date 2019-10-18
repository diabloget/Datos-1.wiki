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

**Determina cómo el programa ¨Ve¨ el mundo.**
* Determina cómo debe ser utilizado el lenguaje por el programador.
* Algunos lenguajes son multiparadigma.
   ➝ No se hace una selección explícita en el código.

**Hay cuatro paradigmas principales.**
➝ Funcional.
➝ Lógico.
➝ Imperativo.
➝ Orientado a objetos.

**➝Paradigma Lógico.**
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

**➝Paradigma Orientado a Objetos.**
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
Posible Faltante: Temas vistos en clases opcionales.

*******
Clase de Herencia y Override

*******

21/8/19
Mucha Materia faltante.

*******

**Listas Circulares
* Es una lista en la que cada nodo tiene un sucesor y un predecesor.
  ➝ El sucesor del ¨último¨ es el ¨primero¨.
  ➝ el predecesor del ¨primero¨ es el ¨último¨.
* Iniciando en cualquier nodo, se puede recorrer la lista completa.
Dibujo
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

**MergeSort**
 ➝ Parte el array en dos.
 ➝ Llama recursivamente en cada mitad.
 ➝ Cuando la recursión llega a array de un elemento, se devuelve y empieza a unir un orden cada subarray.


*******

Materia del viernes 20/9/19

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

Falta materia de árboles 9/10/11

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



 
