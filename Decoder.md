Esta herramienta nos permite poder realizar la conversión de las instrucciones MIPS a código binario de una manera mas sencilla, para así poder introducir estas instrucciones ya en código binario dentro de la memoria de instrucciones para la simulación correspondiente. Aparte de realizar la conversión a código binario este decoder cuenta con una interfaz gráfica hecha con tkinter una librería disponible en python.

## Inicializacion

Para inicializar el decodificador se importaron las librerías necesaria, después se configuro como iba a llenar la memoria predeterminadamente, por lo que se le dieron los valores de ancho (8) y extensión (128) las cuales corresponden a lo que puede almacenar la memoria de instrucciones.

```python
import os #To get current working directory
import re #To use regex function
from tkinter import *
from tkinter import filedialog # To open file dialogs
from tkinter import messagebox # To send messages in new windows

# Default memory layout configuration
charsPerLine = 8 #37 #8
minimumLines = 128 #32 #128

cwd = os.getcwd() # Current working directory

```
## Instrucciones

Para almacenar las instrucciones con sus respectivos valores en binario se utilizaron los diccionarios en donde se definieron cada una de las instrucciones que íbamos a utilizar, dentro de este diccionario cada instrucción viene con su opcode, el nombre y el funct.

```python
assemblyInstructionlist = [
            {'id':'NOP' ,'op':'000000', 'funct':'000000'},
            {'id':'ADD' ,'op':'000000', 'funct':'100000'},
            {'id':'SUB' ,'op':'000000', 'funct':'100010'},
            {'id':'MUL' ,'op':'011100', 'funct':'000010'},
            {'id':'DIV' ,'op':'000000', 'funct':'011010'},
            {'id':'AND' ,'op':'000000', 'funct':'100100'},
            {'id':'OR'  ,'op':'000000', 'funct':'100101'},
            {'id':'NOR' ,'op':'000000', 'funct':'100111'},
            {'id':'XOR' ,'op':'000000', 'funct':'100110'},
            {'id':'SLT' ,'op':'000000', 'funct':'101010'},
            {'id':'SLL' ,'op':'000000', 'funct':'000000'},
            {'id':'SRL' ,'op':'000000', 'funct':'000010'},
            {'id':'LW'  ,'op':'100011', 'funct':'000000'},
            {'id':'SW'  ,'op':'101011', 'funct':'000000'},
            {'id':'J'   ,'op':'000010', 'funct':'000000'},
            {'id':'JAL' ,'op':'000011', 'funct':'000000'},
            {'id':'JR'  ,'op':'000000', 'funct':'001000'},
            {'id':'BEQ' ,'op':'000100', 'funct':'000000'},
            {'id':'SLTI','op':'001010', 'funct':'000000'},
            {'id':'ADDI','op':'001000', 'funct':'000000'},
            {'id':'ANDI','op':'001100', 'funct':'000000'},
            {'id':'ORI' ,'op':'001101', 'funct':'000000'}
        ]

```

## Definiendo el cuerpo del decoder

Para poder definirlo se necesita crear una clase la cual tiene como nombre decoder, dentro de el se le dan características como:

```python
class Decoder:
```
La primer característica que se le da es poder almacenar los datos, guardar los valores en binario y en ensamblador así como también se le asigna un contador para las instrucciones y los funct.

```python
def __init__(self):
        self.functionProgramList = [] # This keeps all functions labels and values
        self.instructionList = [] # This keeps all instructions in the program in its text format, binary format and stores its instruction type
        self.functCounter = 1 # This keeps the amount of funct we have in this program
        self.instCounter = 1 # This keeps the amount of inst we have in this program
        pass
```
Despues se le agrega lo necesario para la interfaz grafica del decoder la cual se hace con la herramienta antes mencionada Tkinter.

```python
def decode(self, guiInterface):
        guiInterface.clearInstructions()
        guiInterface.clearFunctions()
        self.readAssembly(guiInterface, guiInterface.getAssemblyFile(), guiInterface.getBinaryFile())
        pass
```

Lo siguiente que se le agrega es lo mas importante lo cual es leer el ensamblador el cual lo lee desde un archivo ensamblador o directamente de la interfaz, y después de convertirlo a binario esto lo introduce dentro de la memoria de instrucciones.
Esta función solo leerá la linea si esta no esta en blanco y solo leerá lo que no este en comentario.

```python
def readAssembly(self, guiInterface, assemblyFile, binaryFile):
        assemblyFile = open(assemblyFile, "r")
        instMemoryFile = open(binaryFile,"w+")
        i = 0
        ### For each line in file
        for line in assemblyFile:
            ### If line isn't blank
            if line.rstrip() != "":
                ### If it isn't a commentary
                if line.rstrip()[0] != "#":
                    ### If it is a function label
                    if line.rstrip()[-1] == ":":
                        functionLabel = line.rstrip()
                        functionLabel = functionLabel[:-1]
                        newFunction = {"functID":self.functCounter,"label":functionLabel,"instAddress":((self.instCounter))-1}
                        self.functionProgramList.append(newFunction)
                        self.functCounter = self.functCounter+1
                    else:
                        ### It contains instructions, read all of them
                        self.readInstructionsPerLine(line)
        # For each function in general
        for function in self.functionProgramList:
            print(function)
            guiInterface.insertFunction(function)
        # For each instruction in general
        for instruction in self.instructionList:
            guiInterface.insertInstruction(instruction)
            # Split binary in 8 digits format (file only)
            for j in range(0, len(instruction["binary"]), charsPerLine):
                lineaNueva = instruction["binary"][j:j+charsPerLine]
                instMemoryFile.write(lineaNueva)
                instMemoryFile.write("\n")
                i = i + 1
        # Fill the rest with instructions NOP (00000000000000000000000000000000)
        for k in range(i,minimumLines,1):
            nopFunction = "0" * charsPerLine
            instMemoryFile.write(nopFunction)
            #Avoid writing more than maximum inst memory size
            if k != minimumLines-1:
                instMemoryFile.write("\n")
        assemblyFile.close()
        instMemoryFile.close()
```
Después viene el inverso a lo anterior, si nosotros ingresamos el código binario de las instrucciones hará lo mismo que en el pasado, leerá linea por linea y solo lo hará con lo que no tenga comentario, después de haber leído cada una de las lineas y transformarlo lo guardará en un nuevo archivo en el cual se pondrá también una instrucción por linea.

```python
def readInstructionsPerLine(self,line):
        ### Ignore any comment after the instructions
        cut = line.find("#")
        if cut:
            line = line[:cut] # cut the rest of the line

        ### Read instruction by instruction from the line given
        ### NOTE: At the end I decided to just handle 1 instruction per line ###
        returnedData = self.readInstruction(line)
        newInst = {"instID":self.instCounter,"text":line.strip(),"binary":returnedData[0],"type":returnedData[1]}
        self.instCounter = self.instCounter + 1
        print(newInst)
        self.instructionList.append(newInst)
        pass
```
Lo siguiente es darle la forma a la instruccion dependiendo de lo que se encuentre en el archivo con una series de if los cuales daran el opcode correcto para la isntruccion 

```python
    def readInstruction(self,instructionText):
        for instruction in assemblyInstructionlist:
            if instructionText.split()[0].upper() == instruction["id"]:
                if instruction["op"] == "000000" and instruction["id"] != "SLL" and instruction["id"] != "SRL":
                    instructionType = "R"
                    parameters = self.readParametersR(instructionText)
                    return (instruction["op"] + parameters + instruction["funct"], instructionType)
                elif instruction["op"] == "000000" and (instruction["id"] == "SLL" or instruction["id"] == "SRL")  : # R: Special
                    instructionType = "R"
                    parameters = self.readParametersRSA(instructionText)
                    return (instruction["op"] + parameters + instruction["funct"], instructionType)
                elif instruction["op"] == "000100": # I: BEQ
                    instructionType = "I"
                    parameters = self.readParametersI(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "100011": # I: LW
                    instructionType = "IS"
                    parameters = self.readParametersISWLW(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "101011": # I: SW
                    instructionType = "IS"
                    parameters = self.readParametersISWLW(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "001010": # I: SLTI
                    instructionType = "I"
                    parameters = self.readParametersI(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "001100": # I: ANDI
                    instructionType = "I"
                    parameters = self.readParametersI(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "001000": # I: ADDI
                    instructionType = "I"
                    parameters = self.readParametersI(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "001101": # I: ORI
                    instructionType = "I"
                    parameters = self.readParametersI(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "000010": # J: J
                    instructionType = "J"
                    parameters = self.readParametersJ(instructionText)
                    return (instruction["op"] + parameters, instructionType)
                elif instruction["op"] == "000011": # J: JAL
                    instructionType = "J"
                    parameters = self.readParametersJ(instructionText)
                    return (instruction["op"] + parameters, instructionType)
```
Por ultimo se agregaron los parámetros para cada uno de los tipos de instrucción que vamos a utilizar ( I, J, R ), según el tipo de instrucción es los parámetros que debían llevar (rs, rt, rd, offset).

```python
 # Parameters for instruction type R
    def readParametersR(self, line):
        # Split 3 parameters from instruction
        parameters = ""
        for i in range(1,4):
            word = line.split()[i]
            word = word[1:] # Cut $ sign
            if word[-1] == ",":
                word = word[:-1] # Cut , sign if exists
            parameters = parameters + f"{int(word):05b}"
        return parameters + "00000" # now shamt is 0
    
    # Parameters for instruction type R SPECIAL
    def readParametersRSA(self, line):
        # Split 2 parameters from instruction
        parameters = ""
        for i in range(1,3):
            word = line.split()[i]
            word = word[1:] # Cut $ sign
            if word[-1] == ",":
                word = word[:-1] # Cut , sign if exists
            parameters = parameters + f"{int(word):05b}"
        word = line.split()[3]
        parameters = parameters + f"{int(word):05b}" # Include the shamt value
        return "00000" + parameters # now rs is 0

    # Parameters for instruction type I
    def readParametersI(self, line):
        # Split 3 parameters from instruction
        parameters = ""
        for i in range(1,3):
            word = line.split()[i]
            word = word[1:] # Cut $ sign
            if word[-1] == ",":
                word = word[:-1] # Cut , sign if exists
            parameters = parameters + f"{int(word):05b}"
        # Get lower 16 bits from instruction
        word = line.split()[3]
        # if word[1] == "#":
        #     word = word[1:] # Cut hashtag sign if exists
        parameters = parameters + f"{int(word):016b}"
        return parameters

    # Parameters for instruction type I SW/LW
    def readParametersISWLW(self, line):
        # Split 3 parameters from instruction
        
        # First parameter: rt value
        parameters = ""
        word = line.split()[1]
        word = word[1:] # Cut $ sign
        if word[-1] == ",":
            word = word[:-1] # Cut , sign if exists
        parameters = parameters + f"{int(word):05b}"

        word = line.split()[2]

        # Third parameter: base value
        baseValue = re.search('\(([^)]+)', word).group(1)
        parameters = parameters + f"{int(baseValue):05b}" # Extract content inside parenthesis

        # Second parameter: offset value
        offsetValue = word[:word.find("(")] # Erase everything after the first parenthesis
        parameters = parameters + f"{int(offsetValue):016b}"
        return parameters

    # Parameters for instruction type J
    def readParametersJ(self, line):
        parameters = ""
        word = line.split()[1]
        # If instAddress was specified
        if re.search('^[0-9]', word):
            parameters = f"{int(word):026b}"
            return parameters
        else:
            # Find function in functList and replace its label to its instAddress
            for function in self.functionProgramList:
                if word == function['label']:
                    parameters = f"{int(function['instAddress']):026b}"
            return parameters
```


