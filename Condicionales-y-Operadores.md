Básicamente es la característica de los lenguajes de programación de darle ordenes a la computadora que realice ciertas acciones, siempre y cuando cumpla ciertas condiciones.
Hay que aclarar que las declaraciones condicionales son ejecutadas como tipo de dato booleano, es decir, verdadero o falso.

**Ejemplo if:**  
SI la condición “if” se cumple, retorna como resultado esta decisión.  
![1](https://github.com/Kairosexe/Learning_java/assets/107740360/15e22fbc-e086-4ce2-bd6f-c08dec4462ca)


**Ejemplo else:**  
SI la condición “if” no se cumple, retorna como resultado lo de la condición “else”.  
![2](https://github.com/Kairosexe/Learning_java/assets/107740360/314c45e5-629e-46e7-8c5d-e19031af7a19)


**Ejemplo else if:**  
Las condiciones se verifican de arriba hacia abajo, si la primera condición es acertada, el segundo y el tercer bloque no se ejecutaran, pero si el primer ”if”  no es acertado, se usara el segundo bloque. Esta verificación continúa hasta que alguna condición sea acertada.  
![3](https://github.com/Kairosexe/Learning_java/assets/107740360/4981c402-26b0-4935-9629-3e16ea359d99)


**Ejemplo switch:**  
Esta es otra versión de las estructuras de control condicional. Hace que los códigos sean más limpios y legibles que las convencionales declaraciones condicionales “if”, “else”, “else if”.
En la expresión switch, cada bloque se termina con la palabra clave “break”. Las declaraciones en switch se expresan con casos.
Si en todos los casos no aciertan, se ejecuta el bloque predeterminado. Por lo tanto, a partir del ejemplo de código anterior, el valor predeterminado se ejecutará ya que ninguno de los casos de la prueba 1, 2 y 3 es acertado.
(El resultado predeterminado en esta expresión es “myDay = 4;”).  
![3 1](https://github.com/Kairosexe/Learning_java/assets/107740360/fea5d506-9842-4ba5-9e3f-bc98b0592a9f)

**Ejemplo Operador ternario " ?,: ":**
![2023-05-22 (11)](https://github.com/Kairosexe/Learning_java/assets/107740360/dbd2f165-51f7-4cb5-be7c-6f0d6c75e371)  
Ejemplo en codigo:  
![2023-05-22 (16)](https://github.com/Kairosexe/Learning_java/assets/107740360/764cc585-d32f-4190-bdf7-4c93da97700f)

***

## Operadores

Java tiene varios tipos de operadores que se utilizan para realizar operaciones matemáticas, lógicas y de comparación en expresiones.  

Algunos de los operadores más comunes en Java incluyen:  

* Aritméticos
* Asignación
* Comparación
* Lógicos

Es importante tener en cuenta el orden de precedencia de los operadores, ya que esto determina en qué orden se evalúan las expresiones. Por ejemplo, la multiplicación se evalúa antes que la adición en una expresión aritmética.

### Operadores aritméticos  
Los operadores aritméticos en Java se utilizan para realizar operaciones matemáticas básicas como suma, resta, multiplicación, división y módulo. A continuación los operadores aritméticos más comunes en Java:

![Screenshot 2023-05-25 at 12-54-55 ▷ Operadores en Java → 【 Tutorial de Java - 2023 】](https://github.com/Kairosexe/Learning_java/assets/107740360/42106f7b-1ddf-4dc9-a818-e7107b9ca2a8)

NOTA: Es importante tener en cuenta que cuando se usan operaciones con números con punto decimal, el resultado puede ser un número con punto decimal, eso dependerá de si se utiliza un tipo de dato double o float.

Aquí te muestro algunos ejemplos de operadores aritméticos en código Java:

* Suma (+): Se utiliza para sumar dos números. Por ejemplo: int a = 2 + 3;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/5e8e71ff-1df5-49b1-9c2a-dca9aed216bb)

* Resta (-): Se utiliza para restar dos números. Por ejemplo: int a = 5 - 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/97db4583-5511-403c-a79a-298f716abae9)

* Multiplicación (*): Se utiliza para multiplicar dos números. Por ejemplo: int a = 4 * 3;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/833d3ee4-6f55-43b4-a998-ac36859905eb)

* División (/): Se utiliza para dividir dos números. Por ejemplo: int a = 6 / 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/748fac0d-26d1-4b3d-82b7-f049167644e7)

* Módulo (%): Se utiliza para obtener el resto de una división. Por ejemplo: int a = 7 % 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/84e1fa97-5401-47d7-8068-87f8bf93d33f)

Cada uno de estos ejemplos utilizan operadores aritméticos básicos para realizar operaciones matemáticas y almacenar el resultado en una variable.

### Operadores de asignación    
Los operadores de asignación en Java se usan para asignar un valor a una variable. A continuación los operadores de asignación más comunes en Java:
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/b9283a09-317e-4311-b28e-7b3880dd75c7)  
NOTA: Los operadores de asignación pueden ser utilizados con diferentes tipos de datos como int, float, double, etc.

Aquí te muestro algunos ejemplos de operadores de asignación en código Java:

* Asignación (=): Se utiliza para asignar un valor a una variable. Por ejemplo: int a = 5;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/6953295c-49d6-4939-af4f-acf3b3210d4a)

* Asignación por suma (+=): Se utiliza para sumar un valor a una variable y asignar el resultado a la misma variable. Por ejemplo: int a = 5; a += 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/5e02a423-00ea-40d9-85ad-7418624d8b64)

* Asignación por resta (-=): Se utiliza para restar un valor a una variable y asignar el resultado a la misma variable. Por ejemplo: int a = 5; a -= 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/44edbf2d-7a8f-4592-9e58-e45fdc838479)

* Asignación por multiplicación (*=): Se utiliza para multiplicar un valor a una variable y asignar el resultado a la misma variable. Por ejemplo: int a = 5; a *= 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/bd07ea4c-3b07-4c0a-b99a-9482140282f8)

* Asignación por división (/=): Se utiliza para dividir un valor a una variable y asignar el resultado a la misma variable. Por ejemplo: int a = 5; a /= 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/a55c03c4-243e-49a2-8aca-1e361ebda468)

* Asignación por módulo (%=): Se utiliza para obtener el resto de una división y asignar el resultado a la misma variable. Por ejemplo: int a = 5; a %= 2;
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/2b815086-9e1f-41e5-9042-0ce8942c782b)

En cada uno de estos ejemplos se utilizan operadores de asignación para modificar el valor de una variable y asignar un nuevo valor.

### Operadores de comparación  

Los operadores de comparación en Java se utilizan para comparar dos valores y determinar si son iguales o diferentes. A continuación los operadores de comparación más comunes en Java:
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/d4cf6265-85fa-47f7-b3ff-eca79a4708c1)

NOTA: Es importante mencionar que estos operadores devuelven un valor booleano (true o false), y son utilizados en conjunto con estructuras de control como if, while, for para tomar decisiones en el flujo de ejecución del programa.

Aquí te muestro algunos ejemplos de operadores de comparación o relacionales en código Java:

* Igualdad (==): Se utiliza para comparar si dos valores son iguales. Por ejemplo: int a = 5, b = 3; if(a == b) { /* código */ }
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/d6fa6fac-82c5-4411-8bc0-0dca346c93ec)

* Desigualdad (!=): Se utiliza para comparar si dos valores son diferentes. Por ejemplo: int a = 5, b = 3; if(a != b) { /* código */ }
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/66e04c20-256f-4706-b3f5-ce51abbab29f)

* Mayor que (>): Se utiliza para comparar si un valor es mayor que otro. Por ejemplo: int a = 5, b = 3; if(a > b) { /* código */ }
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/3a2f7bb2-a157-4e67-b21d-1f8270d0ba9b)

* Menor que (<): Se utiliza para comparar si un valor es menor que otro. Por ejemplo: int a = 5, b = 3; if(a < b) { /* código */ }
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/36b86aa7-9ec1-495b-bf56-38207136dede)

* Mayor o igual que (>=): Se utiliza para comparar si un valor es mayor o igual que otro. Por ejemplo: int a = 5, b = 3; if(a >= b) { /* código */ }
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/ca50be20-a0bc-494e-b6f1-d55e0083cdaf)

* Menor o igual que (<=): Se utiliza para comparar si un valor es menor o igual que otro. Por ejemplo: int a = 5, b = 3; if(a <= b) { /* código */ }
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/7af11cf0-867a-48b0-8834-5cd0ea4c84b9)

En cada uno de estos ejemplos se utilizan operadores de comparación para comparar dos valores y determinar si son iguales o diferentes. 

### Operadores lógicos  
Los operadores lógicos en Java se utilizan para combinar expresiones booleanas (verdaderas o falsas) y producir un resultado final booleano. Los operadores lógicos comunes en Java son:  
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/4b8718fc-11db-482b-b95b-39c71af52fee)

Aquí te muestro algunos ejemplos de operadores lógicos en código Java:  

* Operador AND (&&): Este operador se utiliza para combinar dos expresiones booleanas y producir un resultado verdadero solo si ambas expresiones son verdaderas. Por ejemplo:  
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/4392e1b0-f4c4-4b44-8366-106b85cba75a)

* Operador OR (||): Este operador se utiliza para combinar dos expresiones booleanas y producir un resultado verdadero si al menos una de las expresiones es verdadera. Por ejemplo:  
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/068a67d0-39cf-4d32-9baf-103cac1eaa55)

* Operador NOT (!): Este operador se usa para negar una expresión booleana. Si la expresión original es verdadera, el resultado de la negación será falso, y viceversa. Por ejemplo:  
![image](https://github.com/Kairosexe/Learning_java/assets/107740360/a91260f4-4f92-48e9-9295-1ba42d3b4ff7)

Estos son solo algunos ejemplos simples de cómo se utilizan los operadores lógicos en Java. En la programación real, estos operadores se utilizan en combinación con otras instrucciones y estructuras de control para lograr un propósito específico.  

Es importante mencionar que estos operadores son cortocircuitos, esto quiere decir que si el primero es falso en un AND o verdadero en un OR, el resultado ya está determinado, y no se evalúa el segundo valor.

