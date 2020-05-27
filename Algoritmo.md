Para poder probar que nuestro Single datapath sirve totalmente debemos implementar un programa en cualquier lenguaje que pudiera ser ejecutado con este datapath por medio del decodificador ya mencionado anteriormente, esto va a ser por medio de la conversión de las instrucciones del lenguaje c en instrucciones en ensamblador esto se va a hacer por medio del decodificador. A continuación se planteara el algoritmo a implementar en nuestro single Datapath  

## Gato

El algoritmo propuesto a implementar será un juego de gato, el cual esta hecho en c, este contiene un movimiento de teclado el cual incluye el movimiento de las flechas y las tecla espaciadora.
La primer parte que se realizo dentro del código fue incluir las librerías necesarias, definir las constantes y las variables locales y la declaración de las funciones

```c
// === Librerías ===
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include "conio2.h"

// === Constantes ===

#define FLECHAS 224
#define FLECHA_ARRIBA 72
#define FLECHA_DER 77
#define FLECHA_IZQ 75
#define FLECHA_ABAJO 80

#define COLOR_INTERFAZ YELLOW
#define COLOR_X RED
#define COLOR_O GREEN

const int coord_casillas[9][2] = {    { 3,3 },{ 7,3 },{ 11,3 } ,
                                      { 3,5 },{ 7,5 },{ 11,5 } ,
                                      { 3,7 },{ 7,7 },{ 11,7 } };

// === Variables globales ===

int salirDelJuego = 0; // Bandera para salir del juego (Presionar ENTER)
int casillaActualCoord[2] = {0,0};
int casillaActual = 0;
int jugador_actual = 1;
int dos_jugadores = 0;
int ocupadas[9] = {0}; // Arreglo de casillas ocupadas

// === Declaración de funciones ===
int dibujar_tablero();
int limpiar_casillas();
int get_teclado();
int mover_de_casilla(int origen, int direccion);
int set_casilla_actual(int numero);
int jugar_IA();
int checarGanador();
int switch_player();
int inicializar();
int menu();
```