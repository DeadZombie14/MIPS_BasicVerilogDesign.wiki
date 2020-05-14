# Desarrollo de la Fase 1
### Datapath tipo R
Este proyecto se inicia después de tener el diseño de CFDEEX, por lo cual ya se creo un reporte detallado de todos los módulos utilizados durante ese diseño, por lo cual solo se dará una explicación breve de estos módulos.

(Modulos CFDEEX)[]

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