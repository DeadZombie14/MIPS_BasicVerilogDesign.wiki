Esta herramienta nos permite poder realizar la conversion de las instrucciones MIPS a codigo binario de una manera mas sencilla, para asi poder introducir estas instrucciones ya en codigo binario dentro de la memoria de instrucciones para la simulacion correspondiente. Aparte de realizar la conversion a codigo binario este decoder cuenta con una insterfaz grafica hecha con tkinter una libreria disponible en python.

## Inicializacion

Para inicializar el decodificador se importaron las librerias necesaria, despues se configuro como iba a llenar la memoria predeterminadamente, por lo que se le dieron los valores de ancho (8) y extension (128) las cuales corresponden a lo que puede almacenar la memoria de instrucciones.

```python
import os #To get current working directory
import re #To use regex function
from tkinter import *
from tkinter import filedialog # To open file dialogs
from tkinter import messagebox # To send messages in new windows

# Default memory layout configuration
charsPerLine = 8 #37 #8
minimumLines = 128 #32 #128

```