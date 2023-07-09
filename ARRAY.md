# ARRAY
Los arrays se debe oensar en ellos como una estructura de datos la cual permite almacenar datos de un mismo tipo. El tamaño que uno le asigna al array es fijo, no hay manera de modificarlo mas adelante. Aqui el indice es comenzando desde el "0" y se finaliza con "n-1".

### Inicializar un Array.
~~~
tipo_dato nombre_array[];
nombre_array = new tipo_dato[tamanio];
~~~
Existe otra forma de inicializar un Array en Java optando por definir directamente su contenido y amoldando su tamaño en base al número de elementos que definimos. Para ello debemos seguir el siguiente ejemplo:
~~~
tipo_dato nombre_array[] = {elemento1, 
elemento2, ... , elementoN};
~~~
Por ejemplo, podemos inicializar un array o una matriz Java en una única línea de la siguiente forma:
~~~
// Tenemos un array de 5 elementos.
char array[] = {'a','b','c','d','e'};
~~~
~~~
// Tenemos un array de 4x4 elementos.
int array[][] = { {1,2,3,4}, {5,6,7,8}};
~~~

### Declarar un Array.
~~~
char arrayCaracteres[];
arrayCaracteres = new char[10];
~~~
### ¿Como accesar a un elemento de un Array?
Para acceder a un elemento específico utilizaremos los corchetes de la siguiente forma. Entendemos por acceso, tanto el intentar leer el elemento, como asignarle un valor:
~~~
// Lectura de su valor.
arrayCaracteres[numero_elemento];
~~~
Por ejemplo, para acceder al tercer elemento lo haríamos de la siguiente forma:
~~~
// Lectura de su valor.
char x = arrayCaracteres[2];

// Asignación de un valor. Como se puede comprobar se pone el número dos, que coincide con eltercer elemento. Ya que comodijimos anteriormente elprimer elemento es el cero.

arrayCaracteres[2] = 'b';

### Declar y mostrar contenido de un Array:
// Declaramos un array y mostramos su
contenido mediante un bucle for String[] 
nombres={"Juan", "José", "Miguel",
"Antonio"};

for(int i=0; i < nombres.length; i=++){
         System.out.println(nombres[i]);
    }
~~~
### ¿Como ver el tamaño de un Array?
La solución estándar para encontrar la longitud de una array en Java es usar su variable de instancia final length. Tenga en cuenta que la longitud no es un método. Por lo tanto, se invoca como .length y no .length().
~~~
public class Main {
    public static void main(String[] args) {
        int[] arr = new int[5];
 
        int length = arr.length;
        System.out.println(length);        // 5
    }
}
~~~
### Fuentes.
* https://ifgeekthen.nttdata.com/es/que-es-un-array-en-java
* https://www.techiedelight.com/es/find-array-length-java/