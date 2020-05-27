Dado a que la explicación dentro de la exposición no fue clara, usaremos este modulo como medio para comprobar que nuestro datapath funciona a la perfección. Esto se hará por medio de una simulación en donde se correrán todas las instrucciones implementadas dentro de nuestro datapath las cuales son instrucciones de tipo I, J y R.

Este en un listado de todas las instrucciones que están implementadas en nuestro datapath de los tres tipos de instrucciones:
* ADD    * NOP    * LW
* SUB    * SRL    * SW
* MUL    * SLT    * BEQ
* DIV    * XNOR   * SLTI
* AND    * SLT    * J   
* OR     * ORI
* NOR    * ANDI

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

Como se puede ver en el código en los comentarios viene que hace cada una de las instrucciones, estas instrucciones se encuentran dentro de una función principal, la cual se 
La memoria de isntrucciones previamente precargada con las instrucciones en binario quedo de la siguiente manera 


