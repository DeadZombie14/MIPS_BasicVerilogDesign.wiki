### Objetivos

El objetivo del proyecto en general es crear un Single Datapath el cual sea capas de poder implementar instrucciones de tipo R, I y J. Para que todo esto sea posible es necesario la implementación de un pipeline el cual se encarga de la simultaneidad de la ejecución de instrucciones por medio de etapas las cuales son, Fetch, Decode, Execution y Write-back.

Dentro de los objetivos mas importantes dentro del Datapath es poder implementar una unidad de control la cual le indique a los multiplexores que flujo de información es el que debe de pasar con lo cual se dictamina que tipo de instrucción es la que se esta ejecutando, todo esto la unidad de control lo hace gracias a lo que la memoria de instrucciones le envía . La siguiente tabla muestra las señales que le van a llegar tanto a los multiplexores como a la ALU control.

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/Presentación%20sin%20título.jpg)

Algunos cambios que se van a requerir hacer al comienzo del proyecto dentro de los módulos ya existentes, son las entradas y salidas de los buffers, la entrada del ALU CTRL ya que se esta debe recibir 32’b en vez de 6 y a dónde se dirigen las direcciones que salen de la memoria de instrucciones, también agregar todos los nuevos módulos y conectarlos entre si.

En la siguiente imagen se muestra un esquema en el cual se ve el resultado final de este proyecto teniendo todas las partes necesarias para el funcionamiento de cada uno de los módulos correspondientes a cada instrucción.

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/d178f5ab1a9fcfacbfdc3082bf3665cc230e1c25/Wiki/objetivos.jpg)

[Desarrollo Fase 1](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)
