# Practica 1: Decodificador de 7 segmentos
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En esta practica vamos a realizar un sistema basado en un microcontrolador que nos permitirá decodificar un numero de 4 bits para después mostrarlo en un display de 7 segmentos , en este caso utilizaremos:
* Protoboard
* ATmega 328p
* Dip switch de 8 entradas
* Display de 7 segmentos Ánodo común
* Resistencias de 330 Ohms
### Objetivo
El objetivo de esta practica es familiarizarse con el uso de operaciones básicas con los puertos E/S, además del uso de operaciones orientadas a bits y el uso de saltos condicionales en lenguaje ensamblador.
### Desarrollo
1. Elegimos como puertos de entrada los puertos B y C y como puerto de salida el  puerto D.
2. Conectamos al puerto B y C que son de entrada un dip switch para enviar los datos.
3. En el puerto D que escogimos como puerto de salida conectamos los pines del display de 7 segmentos
4. Cargamos el valor de "0b00000000" en los puertos B y C para definirlos como entradas y el valor de "0b11111111" en el puerto D para indicar que es la salida.
5. El programa permite la entrada de dos números de 4 bits en hexadecimal (0-F) mediante el dip switch recibidos en las entradas B y C respectivamente.
6. Realizamos la suma de los números recibidos y mostramos el resultado en el display de 7 segmentos en
hexadecimal por medio del puerto D.
7. Ajustamos el valor máximo que se puede mostrar en el programa y definimos un símbolo para cuando se sobrepase dicho valor.
## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/155586695-a47be783-c3dd-45a1-82a0-439ecc0c0e7e.png)

## Esquemático de conexiones de la practica
![image](https://user-images.githubusercontent.com/99905630/155586308-5e54836c-ffc5-4c96-aab1-520860ef97bb.png)

## Esquemático de conexiones en físico
![20220224_125010](https://user-images.githubusercontent.com/99905630/155628934-0259db38-595b-4282-b6b2-26b6977745d1.jpg)

![20220224_125029](https://user-images.githubusercontent.com/99905630/155628948-2ae3c63b-3f37-46e9-9c75-8da6c3b624e1.jpg)

### Preguntas y resultados
* ¿Se presentó algún problema al usar sólo 4 pines del puerto para leer cada uno de los números? De ser
así, ¿Cómo lo solucionaste?

No, ya que al ser el puerto D el único que es capaz de dar salida a 8 bits y el puerto B y C pueden recibir máximo 6 bits, se tuvo que utilizar ambos puertos como entrada, lo que facilito la tarea. Ya que si solo hubiéramos ocupado 1 solo puerto de entrada de 8 bits se tendrían que haber hecho mascaras y recorrimientos para obtener los resultados esperados, pero en este caso solo ocupamos mascaras.

* Menciona algún otro problema presentado y la forma de solucionarlo

Las limitaciones en los puertos para obtener datos de 8 bits fueron el reto mayor, pero al combinarlos obtuvimos una solución sencilla a este problema. 

### Video
https://www.youtube.com/watch?v=HUusJ2vE8_c 
