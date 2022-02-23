# Practica 1: Decodificador de 7 segmentos
En esta practica vamos a realizar un sistema basado en un microcontrolador que nos permitirá decodificar un numero de 4 bits para después mostrarlo en un display de 7 segmentos , en este caso utilizaremos:
* Protoboard
* ATmega 328p
* 4 push buttoms / Dip switch de 4 entradas
* Display de 7 segmentos
* Resistencias de 1k
### Objetivo
El objetivo de esta practica es familiarizarse con el uso de operaciones básicas con los puertos E/S, además del uso de operaciones orientadas a bits y el uso de saltos condicionales en lenguaje ensamblador.
### Desarrollo
1. Elige un puerto del microcontrolador como puerto de entrada y otro puerto como salida (se recomienda
usar los puertos B y D)
2. Conecta un push buttom a cuatro de los pines del puerto de entrada y los demás los conecta a 5V
3. Conecta el puerto de salida elegido a los pines de los displays de 7 segmentos. Ayúdate del diagrama
eléctrico de cada componente, para identificar la correspondencia entre pines y segmentos del display.
Adicionalmente conecta el pin común del display a VCC, en caso de ser de ánodo común.
4. Al escribir el programa asegúrate de que los puertos de E/S estén configurados como puertos digitales.
5. El programa deberá permitir la entrada de dos números de 4 bits en hexadecimal (0-F) mediante los
push buttoms.
6. Se deberá realizar la suma de los números y mostrar el resultado en el display de 7 segmentos en
hexadecimal.
7. Deberás ajustar el valor máximo que se pueda mostrar. Te darás cuenta que la suma de estos dos
números en algún momento excede el valor de \F", por lo que deberás mostrar un símbolo elegido por ti,
que indique que el valor resultante esta fuera del rango.
### Preguntas y resultados
* ¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números? De ser
así, ¿cómo lo solucionaste?

* Menciona algún otro problema presentado y la forma de solucionarlo

### Video

