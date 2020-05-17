# Datapath Tipo I
Esta etapa continua en la semana 2, que es el comienzo de la fase 2, donde se tratara con los módulos correspondientes a las instrucciones tipo I, las cuales consisten en carga de datos o en almacenamiento, estructuradas por opecode (6 bits), $rs (5 bits), $rt (5 bits) y inmediato (16 bits).
En esta fase de la wiki solo se describirán módulos nuevos que se implementaran para la ejecución de instrucciones tipo I, Los demás módulos estan descritos en otras fases:
[CFDEEX](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-CFDEEX)
[Tipo R](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)

## Control
Este modulo ya tiene una descripción en la fase 1, ya que también fue utilizada para las instrucciones tipo R, pero recibe modificaciones de las cuales se van a mencionar:
Se agregaron 4 casos en el switch que corresponden a las 4 instrucciones tipo I que se utilizaran en este MIPS (Lw, Sw, Slti y BEQ), cada uno es diferente ya que a diferencia de las instrucciones tipo R, las I necesitan de señales habilitadas diferentes por cada instrucción por lo tanto se necesita 4 diferentes opecode que mande sus respectivas señales a los multiplexores y a los módulos con entradas de señales de la unidad de control.
Otra modificación fue que una señal de AluOp se agrando a 3 bits para poder seleccionar las operaciones en la ALUCTRL.
```verilog

## ALU Control
## DataMemory
## Banco de registros