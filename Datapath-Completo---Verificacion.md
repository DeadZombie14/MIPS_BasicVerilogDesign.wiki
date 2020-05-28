Dado a que la explicación dentro de la exposición no fue clara, usaremos este modulo como medio para comprobar que nuestro datapath funciona a la perfección. Esto se hará por medio de una simulación en donde se correrán todas las instrucciones implementadas dentro de nuestro datapath las cuales son instrucciones de tipo I, J y R.

Este en un listado de todas las instrucciones que están implementadas en nuestro datapath de los tres tipos de instrucciones:
* ADD    
* NOP    
* LW
* SUB    
* SRL    
* SW
* MUL    
* SLT    
* BEQ
* DIV    
* XNOR   
* SLTI
* AND    
* SLT    
* J   
* OR     
* ORI
* NOR    
* ANDI

Estas instrucciones se pusieron dentro de un archivo en lenguaje ensamblador, este archivo contiene en total  instrucciones las cuales por medio del decodificador se convirtieron en lenguaje binario y se precargaron dentro de la memoria de instrucciones de nuestro datapath las instrucciones son las siguientes:
```asm
# Instrucciones
 NOP $0, $0, $0
 NOP $0, $0, $0
main:
 NOP $0, $0, $0
 NOP $0, $0, $0
# NOP necesarios para la carga de memorias, y evitacion de arrores con jump
 BEQ $1, $2, 9
# Compara el valor que esta en 1 != 2, por lo tanto ignora beq
 NOP $0, $0, $0
 NOP $0, $0, $0
 Add $30, $31, $29
# Suma 30 + 31 = 61 <- Se guarda en 29
 Sub $29, $29, $29
# Resta 61 - 61 = 0 <- Se guarda en 29
 Div $20, $10, $23
# Divide 20 / 10 = 2 <- Se guarda en 23
 AND $23, $23, $22
# Operacion 23 && 23 = 23 <- Se guarda en 22
 OR $22, $21, $20
 # Operacion 23 || 21 = 23 <- Se guarda en 20
 ADDI $30, $31, 1
# Suma inmediata de 30 + 1 = 31 <- Se guarda en 31
 ADD $1, $1, $1
# Suma 1 + 1 = 2 <- Se guarda en 1, esto con fin de salir del bucle de beq
 j main
# Jump de regreso al bucle beq para evaluar de nuevo
 NOP $0, $0, $0
 NOP $0, $0, $0
```

Como se puede ver en el código en los comentarios viene que hace cada una de las instrucciones, estas instrucciones se encuentran dentro de una función principal, la cual se va a seguir ejecutando hasta que beq sea verdadera.
Las siguientes imágenes muestran dos memorias, en la primera imagen de memoria son los datos que se encontraban almacenados en el banco de registros después de la ejecución. 
En esta memoria podemos ver algunas de las instrucciones ejecutadas
*  En el regitro 29 se cambio el dato que se tenia por un 61 el cual corresponde  al add que se encuentra en la línea 12. *  Después se guarda la disision de la línea 16 en el registro numero 23 en la memoria, el cual es dos.
* La siguiente instrucción que se ve reflejada es el AND el cual da un resultado de 23 y se guarda en el registro 22.
* El or que se ejecuta en la línea 20, arroja un resultado también de 23 y este lo guarda en el registro 20
* En la instrucción que esta en la línea 22 se ejecuta una addi que da 31 y la guarda en el registro 31
* Por ultimo se suman el registro 1 y 1 por lo que da 2 y con esto se rompe el bucle.

![1](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/1a.png)

En la segunda imagen podemos observar los datos que contiene la memoria de datos en donde se  ve que la memoria quedo intacta y no hubo ningún cambio dentro de ella.

![2](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/2.png)

Después se realizo el tb en el cual salieron las siguientes ondas que corroboran que las instrucciones funcionan de manera correcta y hacen lo que se le especifico en la memoria de instrucciones por lo que nuestro datapath corre correctamente 

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/3.png)


## Segunda comprobación 

Por ultimo se hicieron pruebas a cada una de las instrucciones que nuestro datapath realiza, las instrucciones son las siguientes: 

```asm
# Instrucciones para comprobar el funcionamiento del MIPS
# NOP necesarios para la carga de memorias, y evitacion de errores con jump
 NOP $0, $0, $0
 NOP $0, $0, $0
 NOP $0, $0, $0
 NOP $0, $0, $0
main:
 BEQ $1, $2, 9 # Compara el valor que esta en 1 != 2, por lo tanto ignora beq
 Add $30, $31, $29 # Suma 30 + 31 = 61 <- Se guarda en 29
 Sub $29, $29, $29 # Resta 61 - 61 = 0 <- Se guarda en 29
 Div $20, $10, $23 # Divide 20 / 10 = 2 <- Se guarda en 23
 AND $23, $23, $22 # Operacion 23 && 23 = 23 <- Se guarda en 22
 OR $22, $21, $20 # Operacion 23 || 21 = 23 <- Se guarda en 20
 LW $22, 0($0) # Recupera el contenido de $0 y lo guarda en $22 
 ADDI $22, $22, 13 # Suma inmediata para sumarle a $22 el valor 13
 SW $22, 0($0) # Guarda el contenido de $22 en el primer apartado de la memoria de datos 
 ADD $1, $1, $1 # Suma 1 + 1 = 2 <- Se guarda en 1, esto con fin de salir del bucle de beq
 j main
# Jump de regreso al bucle beq para evaluar de nuevo
 NOP $0, $0, $0
 NOP $0, $0, $0
```

Despues estas instrucciones pasaron al decodificador para conventirlas en codigo binario 

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/5.png)

Ya realizando la simulacion de todas estas instrucciones lo que salio fue lo siguiente

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/9.png)

con las memorias de la siguiente forma:

![Memoria de instrucciones](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/8.png)

![Banco de registros](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/7.png)

![Memoria de datos](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/6.png)






