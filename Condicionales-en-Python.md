# Condicionales-en-Python
 Las sentencias condicionales en Python son: if, elif y else.

# Sentencia if
La sentencia condicional más básica en Python es la sentencia if, la cual se expresa de la siguiente forma: 

![image](https://user-images.githubusercontent.com/115765047/204183865-17a07a6f-9fa6-421a-8ff9-9260fa9a47ef.png)

En la expresión previa:
La condición es una expresión booleana que se evalúa como verdadera (True) o falsa (False).
Se requiere el uso de dos puntos (:) al final de la condición.
Todas las líneas de código a ejecutar si se cumple la condición tienen que estar indentadas respecto la sentencia if.
La indentación es una característica que diferencia Python de otros lenguajes de programación, dónde el código a ejecutar de cumplirse la condición se encierra entre llaves. Esta característica tiene el propósito de mejorar la legibilidad de los programas.

# Sentencia else
A la sentencia if se le puede añadir opcionalmente una sentencia else. Esta sentencia contiene el código a ejecutar en caso de que no se cumpla la condición de la sentencia if. Esta estructura se expresa del siguiente modo: 

![image](https://user-images.githubusercontent.com/115765047/204184053-bed7bcfe-8006-4daf-8ab6-c9d4b13aaaa8.png)

# Sentencia elif
A una sentencia if else se pueden añadir un número indefinido de condiciones adicionales a verificar. Estas condiciones se definen mediante la sentencia elif , la cual es un abreviación de else if. Ésta se define así:

![image](https://user-images.githubusercontent.com/115765047/204184140-5c1b1dcd-ea3f-42f2-8b38-031e0cfaa736.png)

# Sentencia pass
En ciertas ocasiones necesitamos añadir código auxiliar a nuestros programas. Por ejemplo, añadimos una sentencia if que completamos posteriormente con su código a ejecutar. Como en Python se usa la indentación para delimitar las sentencias condicionales, si el intérprete no encuentra código indentado después de una sentencia if, lanza un error de tipo IndentationError. Este tipo de errores los puede detectar automáticamente un IDE para Python o una aplicación como [Atom con el paquete linter-flake8](https://www.programaenpython.com/miscelanea/configurar-atom-para-programar-en-python/). En cualquier caso, como se ilustra en el siguiente bloque de código, siempre podemos hacer uso de una sentencia pass la cual actúa como un marcador que hace que el interprete no nos lance un error.

![image](https://user-images.githubusercontent.com/115765047/204184278-835f9d9f-40a2-43b0-90a0-4f273ac9dad9.png)


