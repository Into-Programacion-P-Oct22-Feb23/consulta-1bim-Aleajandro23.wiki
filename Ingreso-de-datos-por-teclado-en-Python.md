# Ingreso-de-datos-por-teclado-en-Python

Para pedir al usuario que introduzca algún dato a través del teclado, usaremos el método input().
Este método, recibe como parámetro un _str _con el mensaje a mostrar al usuario:

![image](https://user-images.githubusercontent.com/115765047/204186177-035e4c73-af6d-4ced-ac81-db31e393743b.png)

En este momento, la consola queda a la espera de la entrada de datos por parte del usuario.
Al introducir cualquier texto, será asignado a la variable edad:

![image](https://user-images.githubusercontent.com/115765047/204186301-4db66ff6-c5e0-44db-b56a-9f67d513eb24.png)

**❗️Ten en cuenta que❗️** la entrada es convertida SIEMPRE a un objeto de tipo _str_ UTF-8. Por tanto, si lo que necesitamos es cualquier otro tipo, por ejemplo, un int, habrá que hacer la conversión correspondiente:

![image](https://user-images.githubusercontent.com/115765047/204186513-95219cb7-cde8-4e40-9279-8b9e6366c35b.png)

Como ves, ahora edad es un int (ya no se muestra con las comillas simples).
# Cómo solicitar datos por consola en Python 2: **input()** y **raw_input()**

En Python 2 las cosas eran un poco diferentes.
El método **raw_input()** es el equivalente al método input() de Python 3: Lee una línea de la entrada estándar y la devuelve como un objeto str, esta vez en ASCII.
Por el contrario, el método input() espera una expresión Python válida. ¿Esto que quiere decir? Pues que le puedes pasar un número pero también una expresión del tipo 2 + 3 * 5. input() se encarga de evaluar la entrada y procesarla correctamente. A continuación te muestro un ejemplo:

![image](https://user-images.githubusercontent.com/115765047/204186964-9bd96f2a-cb0e-4c3a-9104-b151411e02e8.png)
# Conclusión

Como ves, solicitar al usuario datos por consola en Python es muy simple. Ten en cuenta las diferencias entre Python 2.x y Python 3.x, especialmente si realizas una migración de versión. En este último caso, si necesitas que los datos no sean de tipo str asegúrate de llevar a cabo las conversiones y comprobaciones necesarias. 👌😎


