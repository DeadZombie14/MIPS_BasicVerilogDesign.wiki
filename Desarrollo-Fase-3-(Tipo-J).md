#Datapath Tipo J
En la tercer semana, comenzamos con la fase 3 del proyecto la cual consta de implementar las instrucciones de tipo J, las cuales consisten en un salto condicional en el cual están estructuradas por un opcode de 16 bits y una dirección de 26 bits. 
Con los módulos anteriores
[CFDEEX](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-CFDEEX)
[Datapath tipo R](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)
[Datapath I](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-2-(Tipo-I))
Se podrán describir y modificar los módulos necesarios para implementación de las instrucciones de tipo J que a continuación se especificaran en la wiki.

## Control 

El modulo control es perteneciente a la etapa de Decode (DE) en pipeline
Este modulo previamente utilizado en instrucciones de tipo I y R se mdifico agregando los siguientes puntos:
Se agregó un case que corresponde a la instruccion de tipo J y se modifico la señal de entrada M a 4 bits ya que se le agrego el bit correspondiente de que se ejecute o no el salto.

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

