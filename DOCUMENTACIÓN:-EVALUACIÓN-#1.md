# Lógica a implementar:
En un principio, se hace una inicialización de variables.

**En lenguaje ensamblador seria:**

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Bloque%20de%20Codigo%20Begin.jpg?raw=true)

**Traduciendo las instrucciones a un lenguaje de alto nivel como C#, tenemos que:**

1. _Instanciación de variable "keyboard" con el valor 24576 (posición de memoria que registra el input de teclado) almacenado._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%201.png?raw=true)

2. _Instanciación de variable "keycodeF" con el valor 70 (decodificación de la letra "F") almacenado._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%202.png?raw=true)

3. _Instanciación de variable "keycodeC" con el valor 67 (decodificación de la letra "C") almacenado._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%203.png?raw=true)

---------------------------------------------------------------------------------------------------------------------------------------------

Se plantea revisar el registro del teclado para validar si se presiona la tecla F.

**En lenguaje ensamblador seria:**

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Bloque%20de%20Codigo%20CheckKeyboard.jpg?raw=true)

**Traduciendo las instrucciones a un lenguaje de alto nivel como C#, tenemos que:**

Ciclo de llamado de la función para revisar inputs de teclado:

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Ciclo%201.jpg?raw=true)

Función para revisar inputs de teclado: 

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Funcion%201.jpg?raw=true)

Con un ciclo while expresamos la iteración constante antes de que cambie el valor de "fillValue" y con la función "CheckKeyboard" revisamos el valor actual de "fillValue" y lo cambiamos en caso de que cumpla con los requisitos de cambio.

1. _Condicional para revisar si el valor de llenado "fillValue" es diferente de 0 y en caso tal, hacer un salto a la función o bloque de código "Black_Screen", indicándole al sistema que ya la pantalla esta en negro._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%204.png?raw=true)

2. _Actualizamos el valor del "current" (el pixel en cuestión) para reiniciarlo en 24575 cada vez que se cumpla el ciclo de iteración._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%205.png?raw=true)

3. _Revisamos el valor almacenado en el espacio de RAM 24576 (espacio dedicado a leer los inputs de teclado) y comparamos el valor con el código de la F, en caso de coincidir cambiamos el valor de "fillValue" a -1 y llamamos el bloque de código o función "Draw"._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%206.png?raw=true)

4. _Complementando la revisión anterior, en caso de no cumplir con la condición, se mantiene el valor del "fillValue" en 0 para mantener la pantalla en blanco._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%207.png?raw=true)

---------------------------------------------------------------------------------------------------------------------------------------------

Se plantea el coloreado de cada pixel con el valor almacenado en "fillValue".

**En lenguaje ensamblador seria:**

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Bloque%20de%20Codigo%20Draw.jpg?raw=true)

**Traduciendo las instrucciones a un lenguaje de alto nivel como C#, tenemos que:**

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Funcion%202.jpg?raw=true)

Como es evidente, esta porción de código pasada a lenguaje de alto nivel es sumamente simplificable. Con una sola instrucción for se pueden suplir cada una de las líneas del bloque de código "Draw" en Assembly.
Desde establecer el limite de iteración en 16384, hasta rellenar cada espacio requerido de la RAM con el valor solicitado.

---------------------------------------------------------------------------------------------------------------------------------------------

Se plantea revisar el registro del teclado para validar si se presiona la tecla C.

**En lenguaje ensamblador seria:**

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Bloque%20de%20Codigo%20BlackScr.jpg?raw=true)

**Traduciendo las instrucciones a un lenguaje de alto nivel como C#, tenemos que:**

Ciclo de llamado de la función para revisar inputs de teclado mientras la pantalla este en negro:

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Ciclo%202.jpg?raw=true)

Función para revisar inputs de teclado: 

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Funcion%203.jpg?raw=true)

Con un ciclo while expresamos la iteración constante antes de que cambie el valor de "fillValue" y con la función "BlackScreen" cambiamos "fillValue" dependiendo de si el input de teclado cumpla con los requisitos de cambio.

1. _Actualizamos el valor del "current" (el pixel en cuestión) para reiniciarlo en 24575 cada vez que se cumpla el ciclo de iteración._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%208.png?raw=true)

2. _Revisamos el valor almacenado en el espacio de RAM 24576 (espacio dedicado a leer los inputs de teclado) y comparamos el valor con el código de la C, en caso de coincidir cambiamos el valor de "fillValue" a 0 y llamamos el bloque de código o función "Draw"._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%209.png?raw=true)

3. _Complementando la revisión anterior, en caso de no cumplir con la condición, se mantiene el valor del "fillValue" en el valor reportado en el espacio de memoria 24575 para mantener la pantalla en negro o en su defecto el color actual. Lo representamos en lenguaje ensamblador como la permanencia en el ciclo sin pasar por el coloreado de pixeles._

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%2011.png?raw=true)

4. _El ciclo iterativo en el que se mantendrá infinitamente hasta recibir una C_

![](https://github.com/jfUPB/sc202210u1e1-Menguiza/blob/master/resources/Comparacion%2010.png?raw=true)