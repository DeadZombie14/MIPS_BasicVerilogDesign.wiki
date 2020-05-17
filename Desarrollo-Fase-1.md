# Desarrollo de la Fase 1
### Datapath tipo R
Este proyecto se inicia después de tener el diseño de CFDEEX, por lo cual ya se creo un reporte detallado de todos los módulos utilizados durante ese diseño, por lo cual solo se dará una explicación breve de estos módulos.

[Desarrollo CFDEEX](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-CFDEEX)

Para iniciar primero diseñamos el esquema sin nombres de cableado, esto para poder ir añadiendo conforme modifiquemos el esquema y poder tener un esquema el cual esté completamente acorde a nuestro diseño.

Primero hay que añadir aquellos módulos faltantes en el programa, incluso si no los conectamos.

El primero resulta ser el multiplexor 0 (Mux0).

La funcionalidad de los multiplexores es seleccionar un dato a transmitir de entre dos entradas, según lo indique la unidad de control con un bit.

Se agregó el módulo con más relevancia dentro de esta práctica el cual fue la unidad de control, la cual le envía señales de 0 y 1 a los multiplexores.

El siguiente módulo es el sign extender, el cual va a recibir los datos de la instrucción que sale de 16’b y le agregara otros 16’b que serán dependiendo el bit de signo que dirá si el número es positivo o negativo y con esto se completen los 32 bits.

El tercer módulo que se agregó al esquema fue el multiplexor 1 al cual le llegan dos señales, una de ellas viene desde el sign extender y la segunda señal de entrada es la instrucción de 32’b.

El cuarto es el multiplexor 2

Después se agregaron módulos como SLL2, ADD 1 y el data memory las cuales son módulos que no vamos a necesitar, pero decidimos agregar a este esquema para tenerlo completo.

La siguiente es una compuerta AND y el buffer 3.

Por último es agregar el último de los multiplexores.

Después de agregar estos archivos al esquema del datapath, agregamos estos mismos al proyecto con el mismo nombre que vienen dentro del esquema.

### MUX0
El módulo mux0 tendrá 3 entradas y una salida en donde una de las entradas es el control que le indicará si es 0 y 1, por lo que esta señal se puso como condición dentro de un always donde si es 0 dará como salida la entrada InstAddr y si es 1 su salida será del elemento ADD1.


```verilog
// Def I/O
module Mux0(
    input ctrlSignalmux0,
	input [7:0]input1_mux0, input2_mux0,
	output reg [7:0]output_mux0
);
// Conexiones


// Cuerpo del modulo
always@*
begin
	if(ctrlSignalmux0)
        begin
            output_mux0 = input2_mux0;
        end
    else
        begin
            output_mux0 = input1_mux0;
        end
end

endmodule
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/MUX0.jpg)

### Sign Extender
El SignE cuenta solo con una entrada y una salida, la función de este módulo es extender el dato que reciba a 32 bits, pero una característica importante es que esos 16’b se asignan acorde al bit de signo el cual si es positivo se rellenará con 0 y si es negativo se rellenará con 1.

```verilog
// Def I/O
module SignE(
    input [15:0]inputSignE,
	output reg [31:0]outputSignE
);
// Conexiones 

// Cuerpo del modulo
always@*
begin
    if(inputSignE[15])
        begin
            outputSignE = {16'b1111111111111111,inputSignE[15:0]};
        end
    else
        begin
            outputSignE = {16'b0,inputSignE[15:0]};
        end
    //outputSignE[31:0] = inputSignE[15:0] <<< 16;
end

endmodule
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/SE.jpg)

### Control
Este módulo se encarga de la señal que va a recibir cada multiplexor, el cual dependiendo cual mande es el tipo de instrucción que se está ejecutando. El módulo cuenta con 1 entrada y 3 salidas en las cuales se concentran 3 bits y 2 en la última, cada bit corresponde para un multiplexor diferente y la entrada la recibe del apartado font de la instrucción que sale de la memoria de instrucciones.

La primer salida con nombre EX corresponden a RegDst , ALUSrc y ALUop en ese orden como en esta ocasión solo van a ser de tipo R siempre van a tener esa salida. 

La segunda con el nombre M son Branch, MemRead y MemWrite. Y la última salida es WB que corresponden a RegWrite y MemtoReg.

```verilog
// Def I/O
module Control(
    input [5:0]op,
    output reg [2:0]EX,M,
    output reg [1:0]WB
);
// Conexiones 


// Cuerpo del modulo
always@*
    begin
        case(op)
            6'b000000:
                begin
                EX = {1'b1, // RegDst
                      1'b1, // ALUOp
                      1'b0  // ALUSrc
                    };
                M =  {1'b0, // Branch
                      1'b0, // MemRead
                      1'b0  // MemWrite
                    };
                WB = {1'b1, // RegWrite
                      1'b0  // MemtoReg
                    };
                end            
            default:
				begin
				EX = 3'b0;
				M = 3'b0;
				WB = 2'b0;
				end
        endcase
    end
endmodule
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/Control.jpg)

### MUX1
El MUX1 tiene la tarea de pasar la información que la unidad de control le indique, Este módulo cuenta con 3 entradas y una salida, en las entradas esta la señal que habilita, y las dos entradas de 32 bits con las que se va a condicionar la salida. Si la señal es 0 se mandará a la salida la entrada que viene desde el banco de registros, si la señal es 1 se mandará a la salida la señal del SingE.

```verilog
// Def I/O
module Mux1(
    input ctrlSignalmux1,
	input [31:0]input1_mux1, input2_mux1,
	output reg [31:0]output_mux1
);
// Conexiones


// Cuerpo del modulo
always@*
begin
	if(ctrlSignalmux1)
        begin
            output_mux1 = input2_mux1;
        end
    else
        begin
            output_mux1 = input1_mux1;
        end
end

endmodule
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/MUX1.jpg)

### MUX2
El módulo MUX2 igual que los otros multiplexores cuenta con 3 entradas (1 de 1’b y 2 de 5’b) y una salida, en las cuales las entradas vienen desde el buffer1 rt y rd de la instrucción principal de 32 bits, si la señal habilitadora es 1 arroja rd, si es 0 arroja rt y la salida va hacia el BF2.

```verilog
// Def I/O
module Mux2(
    input ctrlSignalmux2,
	input [4:0]input1_mux2, input2_mux2,
	output reg [4:0]output_mux2
);
// Conexiones


// Cuerpo del modulo
always@*
begin
	if(ctrlSignalmux2)
        begin
            output_mux2 = input2_mux2;
        end
    else
        begin
            output_mux2 = input1_mux2;
        end
end

endmodule
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/MUX2.png)

### AND
Este componente solo es una compuerta la cual tiene como entradas la zf de la ALU Y MemRead de la unidad de control, la salida pues va a ser 1 y 0 y esto se dirigió al multiplexor 0 la cual será la señal habilitadora.

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/AND.jpg)

### Buffer 3
El buffer3 al igual que los buffers anteriormente puestos dentro del Datapath tiene la función de almacenar en un registro temporal las salidas de los módulos, este buffer por el momento va a contar con 4 entradas y 5 salidas. las cuales se conforman por la salida del multiplexor 2, el resultado de la ALU, WB de la unidad de control y la señal de clk.

En su salida es el bit que le corresponde al multiplexor 3, el regWriteflag, el dato 1 del multiplexor 3 que todavia no esta habilitado y el resultado de la ALU que se dirige al multiplexor.

```verilog
// Def I/O
module BF3(
    input [31:0]data_BF3_IN,resALU_BF3_IN,
    input [4:0]mux2Output_BF3_IN,
    input [1:0]WB_BF3_IN,
    input clk_BF3,
	output reg [31:0]data_BF3,resALU_BF3,
    output reg [4:0]mux2Output_BF3,
    output reg RegWrite_BF3,MemtoReg_BF3 //Señales de la unidad de control utilizadas en ID/EX
);
// Conexiones 


// Cuerpo del modulo
always@(posedge clk_BF3)
begin
   data_BF3 <= data_BF3_IN[31:0]; //
   resALU_BF3 <= resALU_BF3_IN[31:0]; //
   mux2Output_BF3 <= mux2Output_BF3_IN[4:0]; //
   
   RegWrite_BF3 <= WB_BF3_IN[1]; //RegWrite
   MemtoReg_BF3 <= WB_BF3_IN[0]; //MemtoReg
end

endmodule
```

### MUX3
Este módulo contiene 3 entradas y una salida las entradas vienen desde el buffer en donde una es el resultado de la ALU y la segunda entrada es de un módulo que no está incluido en esta práctica y su habilitación llega desde el control WB.

```verilog
// Def I/O
module Mux3(
    input ctrlSignalmux3,
	input [31:0]input1_mux3, input2_mux3,
	output reg [31:0]output_mux3
);
// Conexiones


// Cuerpo del modulo
always@*
begin
	if(ctrlSignalmux3)
        begin
            output_mux3 = input1_mux3;
        end
    else
        begin
            output_mux3 = input2_mux3;
        end
end

endmodule
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/MUX3.jpg)

### CPUControlRType
Este modulo conectará todos los componentes que conforman las instrucciones de tipo r por lo que, los módulos antes presentados están dentro de él. Contiene una entrada de 1 bit la cual es el reloj  y una salida de 32’b. Para poder realizar todas las instancias correspondientes se tuvieron que declarar  48 cables en total.
 
Después de declarar los cables se agregaron todos los módulos a través de instancias que en total fueron 19 y para finalizar se agregaron la compuerta and y la salida para verificar el resultado.

```verilog
//Conexiones
wire [7:0]mux0_inputPC, PC_Ins, bf2_mux0, insaddr_mux0, bf0_bf1_1, bf1_add, add_bf2;
wire and_mux0, bf3_br2, bf1_mux1_1, bf1_AC_1, bf1_mux2, ALU_bf2_1, bf2_and_2, bf2_and_1, bf2_dm_3, bf2_dm_4, bf3_mux3_1;
wire [31:0]insmem_bf0, SE_bf1, mux3_br, br_bf1_1, br_bf1_2, bf1_AC_2, bf1_mux1_2, bf1_ALU, mux1_ALU, sl_add, ALU_bf2_2, bf2_dm_1, bf2_dm_2, dm_bf3, bf3_mux3_2, bf3_mux3_3;
wire [5:0]bf0_uc;
wire [15:0]bf0_SE;
wire [4:0]bf0_br1, bf0_br2, bf0_bf1_2, bf3_br, bf1_mux2_2, bf1_mux2_1, mux2_bf2, bf2_bf3_2;
wire [2:0]bf1_bf2_2, uc_bf1_1, uc_bf1_2;
wire [1:0]bf1_bf2_1, bf2_bf3_1, uc_bf1_3;
wire [3:0]AC_ALU;



//Cuerpo del modulo
PC PC_TR(.inputPC(mux0_inputPC),.clk_PC(clk_CPU),.outputPC(PC_Ins));
Mux0 MUX0(.input1_mux0(insaddr_mux0),.input2_mux0(bf2_mux0),.ctrlSignalmux0(and_mux0),.output_mux0(mux0_inputPC));
InstAdder INSA(.currentInst(PC_Ins),.nextInst(insaddr_mux0));
InstMemory IM(.instAddr(PC_Ins),.instruction(insmem_bf0));
BF0 bf0(.clk_BF0(clk_CPU),.nextInst_BF0_IN(insaddr_mux0),.instruction_BF0_IN(insmem_bf0),.nextInst_BF0(bf0_bf1_1),.op_BF0(bf0_uc),.rdshfunct_BF0(bf0_SE),.rs_BF0(bf0_br1),.rt_BF0(bf0_br2),.rd_BF0(bf0_bf1_2));
SignE SE(.inputSignE(bf0_SE),.outputSignE(SE_bf1));
BancoRegistros BR(.rAddr1(bf0_br1),.rAddr2(bf0_br2),.wAddr(bf3_br),.wrData(mux3_br),.regWriteFlag(bf3_br2),.regData1(br_bf1_1),.regData2(br_bf1_2));
Control UC(.op(bf0_uc),.EX(uc_bf1_1),.M(uc_bf1_2),.WB(uc_bf1_3));
BF1 bf1(.nextInst_BF1_IN(bf0_bf1_1),.regData1_BF1_IN(br_bf1_1),.regData2_BF1_IN(br_bf1_2),.rdshfunct_BF1_IN(SE_bf1),.rd_BF1_IN(bf0_bf1_2),.rt_BF1_IN(bf0_br2),.M_BF1_IN(uc_bf1_2),.EX_BF1_IN(uc_bf1_1),.WB_BF1_IN(uc_bf1_3),.clk_BF1(clk_CPU),.WB_BF1(bf1_bf2_1),.M_BF1(bf1_bf2_2),.ALUSrc_BF1(bf1_mux1_1),.ALUOp_BF1(bf1_AC_1),.RegDst(bf1_mux2),.nextInst_BF1(bf1_add),.regData1_BF1(bf1_ALU),.regData2_BF1(bf1_mux1_2),.rdshfunct_BF1(bf1_AC_2),.rd_BF1(bf1_mux2_2),.rt_BF1(bf1_mux2_1));
Mux2 MUX2(.ctrlSignalmux2(bf1_mux2),.input1_mux2(bf1_mux2_1),.input2_mux2(bf1_mux2_2),.output_mux2(mux2_bf2));
Mux1 MUX1(.ctrlSignalmux1(bf1_mux1_1),.input1_mux1(bf1_mux1_2),.input2_mux1(bf1_AC_2),.output_mux1(mux1_ALU));
SLL2 SL(.inputSLL2(bf1_AC_2),.outputSll2(sl_add));
ALUCTRL AC(.alu_in(bf1_AC_2),.alu_op_in(bf1_AC_1),.alu_out(AC_ALU));
Add1 ADD1(.xAdd1(bf1_add),.yAdd1(sl_add[7:0]),.resAdd1(add_bf2));
ALU alu(.x32bit(bf1_ALU),.y32bit(mux1_ALU),.sel(AC_ALU),.res32bit(ALU_bf2_2),.zf(ALU_bf2_1));
BF2 bf2(.resAdd1_BF2_IN(add_bf2),.zf_BF2_IN(ALU_bf2_1),.resALU_BF2_IN(ALU_bf2_2),.regData2_BF2_IN(bf1_mux1_2),.mux2Output_BF2_IN(mux2_bf2),.M_BF2_BF2_IN(bf1_bf2_2),.WB_BF2_BF2_IN(bf1_bf2_1),.clk_BF2(clk_CPU),.resAdd1_BF2(bf2_mux0),.zf_BF2(bf2_and_2),.resALU_BF2(bf2_dm_1),.regData2_BF2(bf2_dm_2),.mux2Output_BF2(bf2_bf3_2),.WB_BF2(bf2_bf3_1),.branch_BF2(bf2_dm_4),.MemRead_BF2(bf2_and_1),.MemWrite_BF2(bf2_dm_3));
DataMemory DM(.memAddr(bf2_dm_1),.memData(bf2_dm_2),.memReadFlag(bf2_dm_4),.memWriteFlag(bf2_dm_3),.data(dm_bf3));
BF3 bf3(.data_BF3_IN(dm_bf3),.resALU_BF3_IN(bf2_dm_1),.mux2Output_BF3_IN(bf2_bf3_2),.WB_BF3_IN(bf2_bf3_1),.clk_BF3(clk_CPU),.data_BF3(bf3_mux3_2),.resALU_BF3(bf3_mux3_3),.mux2Output_BF3(bf3_br),.RegWrite_BF3(bf3_br2),.MemtoReg_BF3(bf3_mux3_1));
Mux3 MUX3(.ctrlSignalmux3(bf3_mux3_1),.input1_mux3(bf3_mux3_2),.input2_mux3(bf3_mux3_3),.output_mux3(mux3_br));

assign and_mux0 = bf2_and_1 && bf2_and_2; //Compuerta and
assign resultado = mux3_br; //Salida para verificar el resultado

endmodule
```

### Testbench Datapath R
Después de realizar todos los módulos correspondientes a la instrucción tipo R se hizo el tb para verificar que todo funcionara correctamente, dentro de este módulo primero se declararon los wires y los registros para conectarlos con las entradas y salidas correspondientes del módulo final, después se declararon la instancia, una vez declarada se pusieron los flancos de reloj y después se inicializan las memorias.
 
Una vez declarado todo esto, se dejó un tiempo de 30 para cargar la memoria y de 400 para que se completaran todas las instrucciones en ese tiempo. Lo que salió fue los siguiente.

```verilog
`timescale 1ns/1ps // Definir escala de tiempo
module DatapathR_TB();

reg clk_CPU_tb = 1;
wire [31:0]resultado_tb;

CPUControlRType DatapathTypeR(.clk_CPU(clk_CPU_tb),.resultado(resultado_tb));
always #10 clk_CPU_tb = !clk_CPU_tb; //Ciclos de reloj cada 20 ns

 initial
 	begin
 	$readmemb("C:/Users/luman/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/TestF1_BReg.mem", DatapathTypeR.BR.registerBank);
 	$readmemb("C:/Users/luman/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/TestF1_MemInst.mem", DatapathTypeR.IM.instBank);
	#30 // Dar tiempo a cargar la memoria.

     #400
    
 	$stop;
 	end

endmodule 
```

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/TB_Wave.jpg)

Las instrucciones a continuación son las que se ejecutaron en el test bench pasado.

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/TB_Ensamblador.jpg)

Las instrucciones que están dentro del banco de registros son las que están en la segunda imagen, aunque solo se ven 10 dentro de este archivo se encuentran 32 instrucciones los espacios que están es 0 es porque no fueron modificados en el tb las líneas como la 16, 31 y 32 son algunas de las líneas en las que se grabaron los resultados del anterior testbench.

#### Pruebas con archivos enviados
Después de haber revisado el archivo para verificar que todos los módulos funcionan correctamente con nuestro propio tb debíamos de probar que el archivo funcionara bien con dos archivos que el profesor mandó los resultados son los siguientes.

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/TB_Test_Wave.jpg)
![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/TB_Test_BR.jpg)

[Desarrollo de la fase 2 (Tipo I)](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-2-(Tipo-I))