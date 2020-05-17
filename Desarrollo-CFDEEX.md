Esta parte del proyecto fue creada en la actividad anterior por lo que las descripciones de cada módulo serán breves. Como el nombre de esta fase indica, solo incluye las etapas de ciclo fetch (CF), decode (DE), y ejecución (EX).
Para empezar, describir todos los módulos que se encuentran en el ciclo fetch:

## Ciclo fetch
### PC
Este módulo consiste en un contador de programas y funciona al igual que u buffer (aunque en unos casos puede ser asíncrona), retiene las instrucciones que llegan de ADD y estas van hacia la memoria de instrucciones cada vez que se ejecuta un ciclo de reloj (Ya sea posedge o nedge).
```verilog
// Def I/O
module PC(
    input [7:0]inputPC,
    input clk_PC,
	output reg [7:0]outputPC
);
// Conexiones 

// Cuerpo del modulo
always@(posedge clk_PC)
begin
    if(inputPC)
    begin
    outputPC[7:0] <= inputPC[7:0];
    end
    else
    begin
    outputPC = 8'd0;
    end
end

endmodule
```
### InsAddr
Este módulo consiste en un sumador como su nombre lo indica, que lo que hace es sumar 4 a la instrucción que va llegando para así tener un orden con las instrucción como son en 4..8..12. Solo tiene una sola entrada que es la instrucción ejecutada anteriormente y una única salida que es la instrucción ya agregado con los 4, que seria la siguiente instrucción a ejecutar.
```verilog
// Def I/O
module InstAdder(
	input [7:0]currentInst,
	output [7:0]nextInst
);
// Conexiones

// Cuerpo del modulo

// Sumar 4 a la dirección de la instrucción actual
ADD8bit instAdder1(.a8bit(currentInst[7:0]),.b8bit(8'b00000100),.inputCarry8bit(1'b0),.sum8bit(nextInst[7:0]),.outputCarry8bit());

endmodule
```

### InsMemory
Esta memoria tiene como características: un ancho de palabra de 8 bits, una capacidad de 128 direcciones, es una memoria de solo lectura, y no necesita un eneable para poder leer.
Este módulo consiste en una memoria inicializada previamente con un archivo .txt que contiene las instrucciones a ejecutar. Cabe decir que las instrucciones en un MIPS son de 32 bits, y el ancho de palabra de esta memoria es de 8 bits, por lo que una sola instrucción abarca 4 direcciones, y aqui la explicacion del funcionamiento del ADD, la memoria recibe una única dirección y lo que hace es sumar a la salida que es de 32 bits, 3 direcciones mas a la introducida, que sería la instrucción completa acomodada en orden.
```verilog
// Def I/O
module InstMemory(
	input [7:0]instAddr,
	output reg [31:0]instruction
);
// Conexiones 
// Memoria ASYNC
reg [7:0]instBank[0:127]; // 128 espacios de 8 bits = 32 instrucciones (4 bytes por inst)

// Cuerpo del modulo
always@*
begin
   instruction <= {instBank[instAddr],instBank[instAddr + 1],instBank[instAddr + 2],instBank[instAddr + 3]};
end

endmodule
```

### BF0
El buffer 0 se puede tomar como la parte final de la etapa del ciclo fetch y el comienzo de la etapa de decode.
Este módulo consiste en un retén de datos cuyo propósito es que todos los datos vayan en orden y no se pierdan en el transcurso. Después de ejecutar un ciclo de reloj este dará las salida a las entradas.
```verilog
// Def I/O
module BF0(
    input [31:0]instruction_BF0_IN,
    input clk_BF0,
    input [7:0]nextInst_BF0_IN,
    output reg [7:0]nextInst_BF0,
	output reg [4:0]rs_BF0, rt_BF0, rd_BF0,
    output reg [5:0]op_BF0,
    output reg [15:0]rdshfunct_BF0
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
end
//31 30 29 28 27 26  OP
//25 24 23 22 21     RS
//20 19 18 17 16     RT
//15 14 13 12 11     RD
//10 9  8  7  6      SH
//5  4  3  2  1  0   FUNCTION
endmodule
```

## Decode
Ahora describiré los módulos que están el etapa de Decode (DE):

### Banco de registros
Este modulo consiste en una memoria que tiene como características: Un ancho de palabra de 32 bits, una capacidad de 32 direcciones, puede leer 2 datos y escribir uno al mismo tiempo, y contiene un eneable para poder escribir en el banco de registro.
Tiene 5 entradas que son las dos direcciones a leer, una dirección donde se va a escribir junto con el dato a escribir y el eneable.
```verilog
// Def I/O
module BancoRegistros(
    input [31:0]wrData,
	input [4:0]rAddr1, rAddr2, wAddr,
    input regWriteFlag,
	output reg [31:0]regData1,regData2
);
// Conexiones 
// Memoria ASYNC
reg [31:0]registerBank[31:0]; // 32 espacios de 32 bit

// Cuerpo del modulo
always@*
begin
   regData1 <= registerBank[rAddr1];
   regData2 <= registerBank[rAddr2];

   if(regWriteFlag)
   begin
       if(wAddr)
            registerBank[wAddr] = wrData;
   end 
end

endmodule
```

### BFF1
Este modulo define le final de la etapa decode y el comienzo de la etapa ejecución.
Al igual que los demás buffers retiene los datos para mantener un orden, y necesita que se ejecute un ciclo de reloj para poder pasar a la siguiente etapa.
```verilog
// Def I/O
module BF1(
    input [7:0]nextInst_BF1_IN,
    input [31:0]regData1_BF1_IN,regData2_BF1_IN,rdshfunct_BF1_IN,
    input [4:0]rd_BF1_IN,
    input [4:0]rt_BF1_IN,
    input [2:0]M_BF1_IN,EX_BF1_IN, //Señales de Unidad de control(M,EX)
    input [1:0]WB_BF1_IN, //Señales de unidad de control WB
    input clk_BF1,
    output reg [2:0]M_BF1, //señales de la unidad de control que van hacia el BF2
    output reg ALUSrc_BF1,ALUOp_BF1,RegDst, //Señales de la unidad de control utilizadas en ID/EX
    output reg [7:0]nextInst_BF1,
	output reg [31:0]regData1_BF1,regData2_BF1,rdshfunct_BF1,
    output reg [4:0]rd_BF1,
    output reg [4:0]rt_BF1,
    output reg [1:0]WB_BF1
);
// Conexiones 


// Cuerpo del modulo
always@(posedge clk_BF1)
begin
   // ==== Señales de control ===
   M_BF1 <= M_BF1_IN; //Señales M
   WB_BF1 <= WB_BF1_IN; //Señales WB

   RegDst <= EX_BF1_IN[2]; //señal que va al MUX2
   ALUOp_BF1 <= EX_BF1_IN[1]; //señal que va a la ALU control
   ALUSrc_BF1 <= EX_BF1_IN[0]; //Señal que va al MUX1
   // ===========================

   nextInst_BF1 <= nextInst_BF1_IN; //Instruccion de adder
   regData1_BF1 <= regData1_BF1_IN; //Va al ALU
   regData2_BF1 <= regData2_BF1_IN; //Va al Mux1 y al BF2
   rdshfunct_BF1 <= rdshfunct_BF1_IN; // Bits 15-0 con SignE
   rd_BF1 <= rd_BF1_IN; // rd van al MUX2
   rt_BF1 <= rt_BF1_IN; // rt van al MUX2
end

endmodule
```

## Ejecución (EX)
Los siguientes módulos a describir pertenecen a la respectiva etapa:

### ALUCTRL
El propósito de este modulo es traducir su entrada de (funct) a un código que ser interpretado por la alu para hacer respectiva operación, ya sea suma, sub, mult, etc.
Este consiste en un switch case que interpreta cada una de las instrucciones que serán introducidas.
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
		default:
			begin
				alu_out = 4'b0000;
			end
	endcase
end

endmodule
```

### ALU
Este modulo tiene como propósito realizar las operaciones que contiene por default un procesador, que son: suma, sub, mult, div or, nop, and, sll, etc.
Sus dos entradas de datos para operar provienen del banco de registros, y realizará una operación dependiendo la señal que proviene de la ALUCTRL.
```verilog
module ALU(
	input [31:0]x32bit, y32bit,
	input [3:0]sel,
	output reg [31:0]res32bit, 
	output reg zf
);
// Conexiones
wire [31:0]add32, sub32, mul32, div32, and32, or32, nor32, sll32, srl32, slt32, xor32;

// Cuerpo
ADD32bit A32(.a32bit(x32bit[31:0]),.b32bit(y32bit[31:0]),.inputCarry32bit(1'b0),.sum32bit(add32[31:0]));
SUB32bit S32(.aSub32bit(x32bit[31:0]),.bSub32bit(y32bit[31:0]),.sub32bit(sub32[31:0]));
MUL32bit M32(.aMul32bit(x32bit[31:0]),.bMul32bit(y32bit[31:0]),.mul32bit(mul32[31:0]));
DIV32bit D32(.aDiv32bit(x32bit[31:0]),.bDiv32bit(y32bit[31:0]),.div32bit(div32[31:0]));
AND32bit AND32(.aAND32bit(x32bit[31:0]),.bAND32bit(y32bit[31:0]),.and32bit(and32[31:0]));
OR32bit	 OR32(.aOR32bit(x32bit[31:0]),.bOR32bit(y32bit[31:0]),.or32bit(or32[31:0]));	
NOR32bit NOR32(.aNOR32bit(x32bit[31:0]),.bNOR32bit(y32bit[31:0]),.nor32bit(nor32[31:0]));
SLT32bit SLT32(.aSLT32bit(x32bit[31:0]),.bSLT32bit(y32bit[31:0]),.slt32bit(slt32[31:0]));
XOR32bit XOR32(.aXOR32bit(x32bit[31:0]),.bXOR32bit(y32bit[31:0]),.xor32bit(xor32[31:0]));	

// Modulo always (multiplexor)
always@*
	begin		
		case(sel)
			4'b0000:
				begin
					res32bit[31:0] <= add32[31:0]; // Suma
				end
			4'b0001:
				begin
					res32bit[31:0] <= sub32[31:0]; // Resta
				end
			4'b0010:
				begin
					res32bit[31:0] <= mul32[31:0]; // Multiplicación
				end
			4'b0011:
				begin
					res32bit[31:0] <= div32[31:0]; // División
				end
			4'b0100:
				begin
					res32bit[31:0] <= and32[31:0]; // AND
				end
			4'b0101:
				begin
					res32bit[31:0] <= or32[31:0];  // OR
				end
			4'b0110:
				begin
					res32bit[31:0] <= nor32[31:0];  // NOR
				end
			4'b0111:
				begin
					res32bit[31:0] <= 32'b00000000000000000000000000000000; //Nop
				end
			4'b1001:
				begin
					res32bit[31:0] <= slt32[31:0];  // Set On Less Than
				end
			4'b1010:
				begin
					res32bit[31:0] <= xor32[31:0];  // XOR
				end
			default:
				begin
					res32bit[31:0] <= 32'b00000000000000000000000000000000;
				end
		endcase
		if(res32bit)
			zf = 1'b0;
		else
			zf = 1'b1;
	end
endmodule
```

### BFF2
Este buffer marca el final de la etapa (Decode).
Al igual que los demás buffers retienen los datos que son ingresados en sus respectivas entradas, y al ejecutar un ciclo de reloj este libera los datos que fueron ingresados.
Esto quiere decir que para que una instrucción se puede ejecutar completamente en estas tres etapas se requieren 4 ciclos de reloj (4 veces posedge o 4 veces nedge), un ciclo de reloj correspondiente a PC y los otros 3 a los buffers 0-2.


Estos son los módulos que se utilizaron en la actividad anterior para partir de aquí a un procesador con todas sus etapas completas y pueda ejecutar cualquier tipo de instrucciones que son R, I y J.

[Desarrollo Fase 1(Tipo R)](https://github.com/DeadZombie14/MIPS_BasicVerilogDesign/wiki/Desarrollo-Fase-1)
[Desarrollo Fase 2 (Tipo I)]()
[Desarrollo Fase 3 (Tipo J)]()
