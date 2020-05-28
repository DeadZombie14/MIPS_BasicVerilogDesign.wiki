### Objetivos

El objetivo del proyecto en general es crear un Single Datapath el cual sea capas de poder implementar instrucciones de tipo R, I y J. Para que todo esto sea posible es necesario la implementación de un pipeline el cual se encarga de la simultaneidad de la ejecución de instrucciones por medio de etapas las cuales son, Fetch, Decode, Execution y Write-back.

Dentro de los ojetivos mas importantes dentro del Datapath es poder implementar una unidad de control la cual le indique a los multiplexores que flujo de onformacion es el que debe de pasar con lo cual se dictamina que tipo de instrucción es la que se esta ejecutando, todo esto la unidad de control lo hace gracias a lo que la memoria de isntrucciones le envía . 

Algunos cambios que se van a requerir hacer dentro de los módulos ya existentes, son las entradas y salidas de los buffers, la entrada del ALU CTRL ya que se esta debe recibir 32’b en vez de 6 y a dónde se dirigen las direcciones que salen de la memoria de instrucciones.
![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/d178f5ab1a9fcfacbfdc3082bf3665cc230e1c25/Wiki/objetivos.jpg)

[Desarrollo Fase 1](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)
