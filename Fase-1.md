### Objetivos
El objetivo de la actividad es realizar el datapath para las instrucciones de tipo R, en donde el cambio más importante que tendrá es el de agregar la unidad de control de las cuales se derivan más módulos como los multiplexores. Aunque la instrucción de tipo R agrega la mayoría de los módulos que un datapath requiere en esta actividad se agregaran 6 de 10 de los módulos que se requieren.


La función de la unidad de control es determinar qué instrucción pasará en los multiplexores, esta instrucción que le llega a la unidad de control viene desde la instrucción que sale de la memoria de instrucciones en el cual le corresponden los últimos 6’b de esta. En la siguiente tabla se muestra la entrada y salidas que debe tener para las instrucciones de tipo R.
Algunos cambios que se van a requerir hacer dentro de los módulos ya existentes, son las entradas y salidas de los buffers, la entrada del ALU CTRL ya que se esta debe recibir 32’b en vez de 6 y a dónde se dirigen las direcciones que salen de la memoria de instrucciones.
![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/d178f5ab1a9fcfacbfdc3082bf3665cc230e1c25/Wiki/objetivos.jpg)

[Desarrollo Fase 1](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1/_edit)
