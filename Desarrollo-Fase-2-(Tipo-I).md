# Datapath Tipo I
Esta etapa continúa en la semana 2, que es el comienzo de la fase 2, donde se tratara con los módulos correspondientes a las instrucciones tipo I, las cuales consisten en carga de datos o en almacenamiento, estructuradas por opecode (6 bits), $rs (5 bits), $rt (5 bits) y inmediato (16 bits).
En esta fase de la wiki solo se describirán módulos nuevos que se implementaran para la ejecución de instrucciones tipo I, Los demás módulos están descritos en otras fases:

[CFDEEX](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-CFDEEX)

[Fase 1 Tipo R](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)

## Control
Este modulo ya tiene una descripción en la fase 1, ya que también fue utilizada para las instrucciones tipo R, pero recibe modificaciones de las cuales se van a mencionar:
Se agregaron 4 casos en el switch que corresponden a las 4 instrucciones tipo I que se utilizaran en este MIPS (Lw, Sw, Slti y BEQ), cada uno es diferente ya que a diferencia de las instrucciones tipo R, las I necesitan de señales habilitadas diferentes por cada instrucción por lo tanto se necesita 4 diferentes opecode que mande sus respectivas señales a los multiplexores y a los módulos con entradas de señales de la unidad de control.
Otra modificación fue que una señal de AluOp se agrando a 3 bits para poder seleccionar las operaciones en la ALUCTRL.
Este modulo pertenece a la etapa de Decode (DE) del pipeline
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
			6'b100011: //lw
                begin 
                EX = {  1'b0, // RegDst
                        1'b0, // ALUOp
                        1'b1  // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b1, // MemRead
                        1'b0 // MemWrite
                    };
                WB= {   1'b1, // RegWrite
                        1'b1 // MemtoReg
                    };
                end
            6'b101011: //sw
                begin 
                EX = {  1'b0, // RegDst
                        1'b0, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b1 // MemWrite
                    };
                WB ={   1'b0, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b000100: //beq
                begin
                EX = {  1'b0, // RegDst
                        1'b1, // ALUOp
                        1'b0 // ALUSrc
                    };
                M = {   1'b1, // Branch
                        1'b0, // MemRead
                        1'b0 // MemWrite
                    }; 
                WB ={   1'b0, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b001010: //SLTI
                begin 
                EX = {  1'b0, // RegDst
                        1'b0, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b0 // MemWrite
                    };
                WB ={   1'b0, // RegWrite
                        1'b0 // MemtoReg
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

## ALU Control
Al igual que el modulo anterior este ya esta descrito en las fases anteriores, la única modificación que recibe es el tamaño de la señal que recibe por parte de la unidad de control aumenta de dos bits a 3 bits.
```verilog
// Def I/O
module ALUCTRL(
	input [31:0]alu_in,
	input alu_op_in,
	output reg [3:0]alu_out
);
// Conexiones
wire [5:0]ALUselector;

assign ALUselector[5:0] = alu_in[5:0];

// Cuerpo del modulo
always@*
begin
	case(ALUselector)
		6'b100000:
			begin
				alu_out = 4'b0000; // ADD
			end
		6'b100010:
			begin
				alu_out = 4'b0001; // SUB
			end
		6'b000010:
			begin
				alu_out = 4'b0010;  // MUL
			end
		6'b011010:
			begin
				alu_out = 4'b0011;  // DIV
			end
		6'b100100:
			begin
				alu_out = 4'b0100;  // AND
			end
		6'b100101:
			begin
				alu_out = 4'b0101;  // OR
			end
		6'b100111:
			begin
				alu_out = 4'b0110;  // NOR
			end
		6'b000000:
			begin
				alu_out = 4'b0111;  // NOP
			end
		6'b000011:
			begin
				alu_out = 4'b1000;  // SRL
			end
		6'b101010:
			begin
				alu_out = 4'b1001;  // SLT
			end
		6'b100110:
			begin
				alu_out = 4'b1010;  // XOR
			end
		6'b001010:
			begin
				alu_out = 4'b1011; // SLT
			end 
		default:
			begin
				alu_out = 4'b0000;
			end
	endcase
end

endmodule
```

## DataMemory
Es un registro como su nombre lo indica es una memoria de datos, esta implementada como nuevo modulo en la fase 2, ya que la utilizaremos para algunas instrucciones tipo I. Como se explico anteriormente las instrucciones tipo I consisten en desplazamiento de datos de una memoria a otra o de almacenamiento. Las características de esta memorias son: 32 bits de ancho de palabra, 32 de capacidad de direcciones, es una memoria se lectura y escritura pero solo se puede realizar una a la vez a diferencia del banco de registros. Se necesita tener habilitado las señales que provienen de la unidad de control.

Tiene 4 entradas: una pertence al dato que se desea cargar, almacenar o desplazar, dependiendo de la instrucción, con un ancho de 32 bits, otra entrada es la dirección de lectura/escritura (dependiendo el caso), con un ancho de 5 bits, dos entradas pertenecen a las señales que provienen de la unidad de control con finalidad de activar si la memoria va a leer o va escribir, con un ancho de solo 1 bit.

Tiene una única salida que el dato que la memoria leyó si ese fue el caso, un dato de 32 bits.

El código esta compuesto por registro de tipo arreglo que funciona de la misma manera que las demas memoria, que es crear una memoria que después de inicializará en el TB. En el cuerpo del código hay un always que hace la funcionalidad de que la memoria solo pueda leer o solo pueda escribir pero nunca al mismo tiempo.
```verilog
// Def I/O
module DataMemory(
    input [31:0]memAddr,memData,
    input memReadFlag, memWriteFlag,
	output reg [31:0]data
);
// Conexiones 

// Memoria ASYNC
reg [31:0]dataMemory[31:0]; // 32 espacios de 32 bit

// Cuerpo del modulo
always@*
begin
   if(memWriteFlag)
   begin
        dataMemory[memAddr] <= memData;
   end 

   if(memReadFlag)
   begin
        data <= dataMemory[memAddr];   
   end
end

endmodule
```
![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/master/Wiki/dataMemory.PNG)

## TestBench
Para la prueba de las instrucciones tipo I, solo utilizamos 4 instrucciones que son (BEQ, LW, SW y SLTI). Las cuales se inicializan en el testbench con el archivo .txt enviado para realizar las respectivas pruebas. Mientra que el banco de registros queda intacto como en las instrucciones tipo R.
```verilog
`timescale 1ns/1ps // Definir escala de tiempo
module DatapathI_TB();

reg clk = 1;
wire [31:0]resultado;

CPUControlRType DatapathI_TB(.clk_CPU(clk),.resultado(resultado));

always #10 clk = !clk;

initial
    begin
    $readmemb("C:/Users/aleja/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/TestF1_BReg.mem",DatapathI_TB.BR.registerBank);
    $readmemb("C:/Users/aleja/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/TestF2_MemInstruct.mem",DatapathI_TB.IM.instBank);

    #30 //carga de memoria
    
    #400

    $stop;
    end
endmodule 
```
![Wave TB_fase2](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/Datapath_I/Wiki/TB_fase2.png)

Esta imagen representa los resultados obtenidos durante la ejecución de las instrucciones tipo I.

![Instrucciones en ensamblador](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/Datapath_I/Wiki/Instrucciones_ensamblador2.png)

Instrucciones utilizadas en la ejecución en lenguaje ensamblador.

![Instrucciones en binario](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/Datapath_I/Wiki/Instrucciones_binario2.png)

Instrucciones traducidas a binario.

[Fase 3 ](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-3-(Tipo-J))