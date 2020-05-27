#Datapath Tipo J
En la tercer semana, comenzamos con la fase 3 del proyecto la cual consta de implementar las instrucciones de tipo J, las cuales consisten en un salto condicional en el cual están estructuradas por un opcode de 16 bits y una dirección de 26 bits. 
Con los módulos anteriores

[CFDEEX](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-CFDEEX)

[Datapath tipo R](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)

[Datapath I](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-2-(Tipo-I))

Se podrán describir y modificar los módulos necesarios para implementación de las instrucciones de tipo J que a continuación se especificaran en la wiki.

## Control 

El modulo control el cual es perteneciente a la etapa de Decode (DE) en pipeline
Este modulo previamente utilizado en instrucciones de tipo R e instrucciones de tipo  I se modifico agregando los siguientes puntos:
Se agregó un case que corresponde a la instrucción de tipo J en el cual fue puesto el opcode correspondiente a la instrucción j que tiene dentro de el las diversas señales que serán enviadas a los diferentes multiplexores que se encuentran en el datapath 
Se modifico la señal de entrada M a 4 bits ya que se le agrego el bit correspondiente del multiplexor encargado de que se ejecute o no el salto y se le agrego esta señal a cada uno de los case que se encuentran en el modulo.

```verilog
// Def I/O
module Control(
    input [5:0]op,
    output reg [3:0]EX,
    output reg [3:0]M,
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
                      2'b10, // ALUOp
                      1'b0  // ALUSrc
                    };
                M =  {1'b0, // Branch
                      1'b0, // MemRead
                      1'b0,  // MemWrite
                      1'b0 //Jump
                    };
                WB = {1'b1, // RegWrite
                      1'b0  // MemtoReg
                    };
                end
			6'b100011: //lw
                begin 
                EX = {  1'b0, // RegDst
                        2'b00, // ALUOp
                        1'b1  // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b1, // MemRead
                        1'b0, // MemWrite
                        1'b0 //Jump
                    };
                WB= {   1'b1, // RegWrite
                        1'b1 // MemtoReg
                    };
                end
            6'b101011: //sw
                begin 
                EX = {  1'b0, // RegDst
                        2'b00, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b1, // MemWrite7
                        1'b0 //Jump
                    };
                WB ={   1'b0, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b000100: //beq
                begin
                EX = {  1'bx, // RegDst
                        2'b01, // ALUOp
                        1'b0 // ALUSrc
                    };
                M = {   1'b1, // Branch
                        1'b0, // MemRead
                        1'b0, // MemWrite
                        1'b0 //Jump
                    }; 
                WB ={   1'b0, // RegWrite
                        1'bx // MemtoReg
                    };
                end
            6'b001010: //SLTI
                begin 
                EX = {  1'b0, // RegDst
                        2'b10, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b0, // MemWrite
                        1'b0 //Jump
                    };
                WB ={   1'b0, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b001101: // ORI
                begin
                EX = {  1'b0, // RegDst
                        2'b10, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b0, // MemWrite
                        1'b0 //Jump
                    };
                WB= {   1'b1, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b001000: //ADDI
                begin
                EX = {  1'b0, // RegDst
                        2'b10, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b0, // MemWrite
                        1'b0 //Jump
                    };
                WB= {   1'b1, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b001100: //ANDI
                begin
                EX = {  1'b0, // RegDst
                        2'b10, // ALUOp
                        1'b1 // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'b0, // MemRead
                        1'b0, // MemWrite
                        1'b0 //Jump
                    };
                WB= {   1'b1, // RegWrite
                        1'b0 // MemtoReg
                    };
                end
            6'b001100: //J
                begin
                EX = {  1'bx, // RegDst
                        2'b11, // ALUOp
                        1'bx // ALUSrc
                    };
                M = {   1'b0, // Branch
                        1'bx, // MemRead
                        1'bx, // MemWrite
                        1'b1 //Jump
                    };
                WB= {   1'bx, // RegWrite
                        1'bx // MemtoReg
                    };
                end
            default:
				begin
				EX = 3'b0;
				M = 4'b0;
				WB = 2'b0;
				end
        endcase
    end
endmodule
```

## ALUCTRL

La explicación de todos los módulos a los cuales solo se les hizo modificaciones se encuentran en las fases anteriores por lo que solo se hablará acerca de estas.
La modificación que se hizo en este modulo fue agregarle la entrada correspondiente a J que le indica a la ALU que debe hacer un NOP para así mostrar como resultado 32 bits en 0 y activar la señal ZF

```verilog
// Def I/O
module ALUCTRL(
	input [31:0]alu_in,
	input [1:0]alu_op_in,
	output reg [3:0]alu_out
);
// Conexiones
wire [5:0]ALUselector;
wire [1:0]alu_op;

assign ALUselector[5:0] = alu_in[5:0];
assign alu_op[1:0] = alu_op_in[1:0];

// Cuerpo del modulo
always@*
begin
	case(alu_op)
		2'b10:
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
						alu_out = 4'b1011; // SLTi
					end
				6'b001101:
					begin
						alu_out = 4'b0101; //ORi
					end
				6'b001000:
					begin
						alu_out = 4'b0000; // ADDi
					end
				6'b001100:
					begin
						alu_out = 4'b0100;  // ANDi
					end
				default:
					begin
						alu_out = 4'b0000;
					end
			endcase
		end
		2'b00:
		begin
			alu_out = 4'b0000; // add
		end
		2'b01:
		begin
			alu_out = 4'b0001; // sub 
		end
		2'b11:
		begin
			alu_out = 4'b0111; //ZF activado
		end
	endcase 
end

endmodule

```

## BF0

Las modificaciones que se le hicieron al modulo Bf0 son de tamaños de variables y se agregaron elementos como nuevos outputs, también se hizo una modificación dentro del always para poder pasar una nueva señal.

Señales agregadas:
Target_BF0
rdshfunct_BF0

```verilog
// Def I/O
module BF0(
    input [31:0]instruction_BF0_IN,
    input clk_BF0,
    input [7:0]nextInst_BF0_IN,
    output reg [7:0]nextInst_BF0,
	output reg [4:0]rs_BF0, rt_BF0, rd_BF0,
    output reg [5:0]op_BF0,
    output reg [15:0]rdshfunct_BF0,
    output reg [25:0]target_BF0
);
// Conexiones 


// Cuerpo del modulo
always@(posedge clk_BF0)
begin
   nextInst_BF0 <= nextInst_BF0_IN[7:0];
   op_BF0 <= instruction_BF0_IN[31:26];
   rdshfunct_BF0 <= instruction_BF0_IN[15:0];
   rs_BF0 <= instruction_BF0_IN[25:21];
   rt_BF0 <= instruction_BF0_IN[20:16];
   rd_BF0 <= instruction_BF0_IN[15:11];
   target_BF0 <= instruction_BF0_IN[25:0];
end
//31 30 29 28 27 26  OP
//25 24 23 22 21     RS
//20 19 18 17 16     RT
//15 14 13 12 11     RD
//10 9  8  7  6      SH
//5  4  3  2  1  0   FUNCTION
endmodule
```
## BF1
Se modifico el tamaño de la señal M de 2'b a 3 bits, se agrego la señal concatenadora tanto en la entrada como en la salida y por ultimo se agregaron estas dos señales al always 

```verilog
// Def I/O
module BF1(
    input [7:0]nextInst_BF1_IN,
    input [31:0]regData1_BF1_IN,regData2_BF1_IN,rdshfunct_BF1_IN,concatenador_BF1_IN,
    input [4:0]rd_BF1_IN,
    input [4:0]rt_BF1_IN,
    input [3:0]M_BF1_IN, //Señales de Unidad de control(M,EX)
    input [3:0]EX_BF1_IN, 
    input [1:0]WB_BF1_IN, //Señales de unidad de control WB
    input clk_BF1,
    output reg [3:0]M_BF1, //señales de la unidad de control que van hacia el BF2
    output reg ALUSrc_BF1, RegDst, //Señales de la unidad de control utilizadas en ID/EX
    output reg [7:0]nextInst_BF1,
	output reg [31:0]regData1_BF1,regData2_BF1,rdshfunct_BF1,concatenador_BF1,
    output reg [4:0]rd_BF1,
    output reg [4:0]rt_BF1,
    output reg [1:0]WB_BF1 ,ALUOp_BF1
);
// Conexiones 


// Cuerpo del modulo
always@(posedge clk_BF1)
begin
   // ==== Señales de control ===
   M_BF1 <= M_BF1_IN; //Señales M
   WB_BF1 <= WB_BF1_IN; //Señales WB

   RegDst <= EX_BF1_IN[3]; //señal que va al MUX2
   ALUOp_BF1 <= EX_BF1_IN[2:1]; //señal que va a la ALU control
   ALUSrc_BF1 <= EX_BF1_IN[0]; //Señal que va al MUX1
   // ===========================

   nextInst_BF1 <= nextInst_BF1_IN; //Instruccion de adder
   regData1_BF1 <= regData1_BF1_IN; //Va al ALU
   regData2_BF1 <= regData2_BF1_IN; //Va al Mux1 y al BF2
   rdshfunct_BF1 <= rdshfunct_BF1_IN; // Bits 15-0 con SignE
   rd_BF1 <= rd_BF1_IN; // rd van al MUX2
   rt_BF1 <= rt_BF1_IN; // rt van al MUX2
   concatenador_BF1 <= concatenador_BF1_IN; //Cable del jump que va al Bf2
end

endmodule
```
## MUX4

Este modulo fue una implementación nueva que necesitaban las instrucciones de tipo j en el cual se le indica cual de las dos direcciones son las que debe pasar según la entrada que le llegue desde el control, si es 1 pasara la correspondiente para que se ejecute el salto sino solo mandara el segundo input.

```verilog
// Def I/O
module Mux4(
    input jump_mux4,
	input [31:0]input1_mux4, 
    input [7:0]input2_mux4,
	output reg [7:0]output_mux4
);
// Conexiones


// Cuerpo del modulo
always@*
begin
	if(jump_mux4)
        begin
            output_mux4 = input1_mux4[7:0];
        end
    else
        begin
            output_mux4 = input2_mux4;
        end
end

endmodule
```

## SLL2_J

Por ultimo se agregó el modulo SSL2 el cual se encarga de hacer que la cifra que es ingresada tenga una salida con una cifra múltiplo de 4 para así poder brincar a la instrucción en el comienzo de la dirección correcta.

Contiene 1 entrada la cual pertenece a la salida de la instrucción en donde se toman los primeros 26 bits a los cuales dentro del always seran recorridos 2 bits.
Presenta como salida el resultado de recorrer esos dos bits que convierten a la cifra en un múltiplo de 4 

```verilog
// Def I/O
module SLL2_J(
	input [25:0]inputSLL2_J,
	output reg[27:0]outputSll2_J
);
// Conexiones


// Cuerpo del modulo
always@*
begin
    outputSll2_J[27:0] = inputSLL2_J[25:0] << 2;
end

endmodule 
```

## Testbench

Para comprobar que se ejecutan las instrucciones de tipo J correctamente debíamos hacer una prueba con el testbench por lo que creamos un nuevo archivo en el cual se iba a probar la instrucción jump con el archivo .mem que inicializa la memoria que realizara las pruebas correspondientes.
```verilog
`timescale 1ns/1ps // Definir escala de tiempo
module DatapathJ_TB();

reg clk = 1;
wire [31:0]resultado;

CPUControlRType Datapath_TB(.clk_CPU(clk),.resultado(resultado));

always #10 clk = !clk;

initial
    begin
    $readmemb("C:/Users/luman/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/TestF1_BReg.mem",Datapath_TB.BR.registerBank);
    $readmemb("C:/Users/luman/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/TestF3_MemInst.mem",Datapath_TB.IM.instBank);
	$readmemb("C:/Users/luman/OneDrive/Documentos/GitHub/MIPS_BasicVerilogDesign/dataMemory.mem",Datapath_TB.DM.dataMemory);

    #30 //carga de memoria
    
    #800

    $stop;
    end
endmodule 
``` 
En la siguiente imagen se puede observar que los resultados esperados son correctos ya que se muestran los datos 0,1337,0,613,0,606,0 y 1 
Con lo que podemos comprobar que la implementacion de estas intrucciones fue correcta 

![](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/blob/Datapath_J/Wiki/Anotaci%C3%B3n%202020-05-24%20195046.png)


[Decoder](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Decoder)