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

Lo siguiente es darle cuerpo a las funciones las cuales van a tener dentro de ellas caracteristicas como el movimiento del juego, el menu en donde vas a indicar como deseas jugarlo, la limpieza del tablero, entre otras cosas

```c
// === Ejecución del programa ===
int main()
{
    menu();
    return 0;
}

// Muestra el menú principal de opciones
int menu() {
    int op;
    while(op != '4'){
        clrscr();
        textcolor(COLOR_INTERFAZ);
        cprintf("\n+==========================================================+");
        textcolor(GREEN);
        cprintf("\n\n");
        cprintf("     d888b   .d8b.  d888888b  .d88b.       db    db  db \n");
        cprintf("    88' Y8b d8' `8b `~~88~~' .8P  Y8.      88    88 o88 \n");
        cprintf("    88      88ooo88    88    88    88      Y8    8P  88 \n");
        cprintf("    88  ooo 88~~~88    88    88    88      `8b  d8'  88 \n");
        cprintf("    88. ~8~ 88   88    88    `8b  d8'       `8bd8'   88 \n");
        cprintf("     Y888P  YP   YP    YP     `Y88P'          YP     VP \n");
        textcolor(COLOR_INTERFAZ);
        cprintf("\n+==========================================================+");
        printf("\nBienvenido!");
        printf("\n1. Jugar 1P vs IA\n2. Jugar 2P\n3. Ver controles\n4. Salir del juego");
        printf("\nSelecciona una opci%cn: ",162);
        //scanf("%s",&op);
        op = getch();

        switch(op) {
                case '1':
                    // Jugar 1P vs IA
                    inicializar();
                    dos_jugadores = 0;
                    while(salirDelJuego != 1){
                        textcolor(COLOR_INTERFAZ);
                        checarGanador();
                        get_teclado();
                    }
                    break;
                case '2':
                    // Jugar 2P
                    inicializar();
                    dos_jugadores = 1;
                    while(salirDelJuego != 1){
                        textcolor(COLOR_INTERFAZ);
                        checarGanador();
                        get_teclado();
                    }
                    break;
                case '3':
                    // Ver controles
                    textcolor(WHITE);
                    printf("\nControles:\nFLECHA_IZQ: Mover Izquierda\nFLECHA_DER: Mover Derecha\nBARRA_ESPACIADORA: Poner marca\nENTER: Salir\n");
                    getch();
                    clrscr();
                    break;
                case '4':
                    // Salir
                    clrscr();
                    break;
                default:
                    // Hacer nada
                    clrscr();
                    break;
            }
        salirDelJuego = 0; // Evita que no puedas reiniciar el juego.
    }
    return 0;
}

// Dibujar el tablero con números de casilla
int dibujar_tablero(){
    printf("\n=============");
    printf("\n| 0 | 1 | 2 |");
    printf("\n|---+---+---|");
    printf("\n| 3 | 4 | 5 |");
    printf("\n|---+---+---|");
    printf("\n| 6 | 7 | 8 |");
    printf("\n=============");
    printf("\n\n\n\n\nPresiona ENTER para salir del juego en cualquier momento...");
    return 0;
}

// Limpiar tablero
int limpiar_casillas() {
    int renglon, columna, i;
    for(renglon=3; renglon<=7; renglon+=2){
        for(columna=4;columna<=12;columna+=4){
            gotoxy(columna,renglon);
            printf("\b \b");
        }
    }
    for(i = 0; i<=9; i++){
        ocupadas[i] = 0;
    }
    return 0;
}

// Inicializa el juego
int inicializar(){
    // Semilla random
    srand(time(NULL));

    // Setear jugador en casilla 0
    gotoxy(coord_casillas[0][0],coord_casillas[0][1]);
    set_casilla_actual(0);

    clrscr();
    dibujar_tablero();
    limpiar_casillas();
    return 0;
}

// Detectar entradas del teclado (ASCII)
int get_teclado() {
    int tecla,flecha;
    textcolor((jugador_actual == 1) ? COLOR_X : COLOR_O); // Definir un color distinto por jugador
    gotoxy(5,10); printf("Jugador actual: %c",(jugador_actual == 1) ? 'X' : 'O');
    gotoxy(casillaActualCoord[0],casillaActualCoord[1]);
    tecla = getch();
    if(tecla == FLECHAS){
        flecha = getch();
        mover_de_casilla(casillaActual, flecha);
    } else {
        if(tecla == 13){
            clrscr();
            salirDelJuego = 1;
        }
        if(tecla == ' ' && ocupadas[casillaActual] == 0){
            cprintf("\b %c\b",(jugador_actual == 1) ? 'X' : 'O');
            ocupadas[casillaActual] = jugador_actual;
            if(dos_jugadores){
                    switch_player();
            }else {
                jugar_IA();
            }
        }
        //printf("%c \b",tecla); // DEBUG
    }
    return 0;
}

// Mueve el cursor y guarda la posición actual en base al teclado
int mover_de_casilla(int origen, int direccion){
    switch(direccion){
        case FLECHA_ARRIBA:
            break;
        case FLECHA_IZQ:
            if(casillaActual > 0){
                set_casilla_actual(casillaActual-1);
            } else {
                set_casilla_actual(8);
            }
            break;
        case FLECHA_DER:
            if(casillaActual < 8){
                set_casilla_actual(casillaActual+1);
            } else {
                set_casilla_actual(0);
            }
            break;
        case FLECHA_ABAJO:
            break;
    }

    // === Debug ===
    //printf("A");
    //gotoxy(10,10);
    //printf("%d",casillaActual);
    return 0;
}

// Setear casilla actual en base a un número del 0 al 8
int set_casilla_actual(int numero){
    int i;
    for(i=0;i<2;i++){
        casillaActualCoord[i] = coord_casillas[numero][i];
    }
    casillaActual = numero;
    gotoxy(casillaActualCoord[0],casillaActualCoord[1]);
    return 0;
}


// IA: Casilla aleatoria vacía a ocupar
int jugar_IA(){
    checarGanador();
    int casilla = 0;
    do {
        casilla = rand() % 9;
        gotoxy(coord_casillas[casilla][0],coord_casillas[casilla][1]);
    } while ( ocupadas[casilla] != 0 || ocupadas[casilla] == 1 || ocupadas[casilla] == 2 );
    textcolor(COLOR_O); // Definir un color distinto por IA
    cprintf("O");
    textcolor(COLOR_INTERFAZ); // Regresar color original
    ocupadas[casilla] = 2;
    checarGanador();
    do {
        casilla = rand() % 9;
        gotoxy(coord_casillas[casilla][0],coord_casillas[casilla][1]);
    } while ( ocupadas[casilla] != 0 || ocupadas[casilla] == 1 || ocupadas[casilla] == 2);
    return 0;
}

// Verifica si alguien ha ganado, o ha empatado.
int checarGanador() {
    textcolor(COLOR_INTERFAZ); // Regresar color original
    int jugadores = 2, jugador;
    for(jugador = 1; jugador <= jugadores; jugador++){
        if(ocupadas[0] == jugador && ocupadas[4] == jugador && ocupadas[8] == jugador  || // Diagonal derecha
           ocupadas[2] == jugador && ocupadas[4] == jugador && ocupadas[6] == jugador  || // Diagonal izquierda

           ocupadas[0] == jugador && ocupadas[1] == jugador && ocupadas[2] == jugador  || // Linea horizontal 1
           ocupadas[3] == jugador && ocupadas[4] == jugador && ocupadas[5] == jugador  || // Linea horizontal 2
           ocupadas[6] == jugador && ocupadas[7] == jugador && ocupadas[8] == jugador  || // Linea horizontal 3

           ocupadas[0] == jugador && ocupadas[3] == jugador && ocupadas[6] == jugador  || // Linea vertical 1
           ocupadas[1] == jugador && ocupadas[4] == jugador && ocupadas[7] == jugador  || // Linea vertical 2
           ocupadas[2] == jugador && ocupadas[5] == jugador && ocupadas[8] == jugador     // Linea vertical 3
        ) {
            clrscr();
            printf("Ha ganado el jugador %d.",jugador);
            getch();
            clrscr();
            system("clear||cls");
            dibujar_tablero();
            limpiar_casillas();
            inicializar();

        } else {
            int comparaciones= 0,i;
            for(i=0;i<9;i++){
                if(ocupadas[i] != 0) {
                    comparaciones++;
                    //("C%d",comparaciones);
                }
            }
            if(comparaciones == 9){
                clrscr();
                printf("Ha habido un empate.");
                getch();
                clrscr();
                dibujar_tablero();
                limpiar_casillas();
                inicializar();
            }
        }
    }
    return 0;
}

// Intercambia de jugador
int switch_player() {
    if(jugador_actual == 1) {
        jugador_actual = 2;
    } else {
        jugador_actual = 1;
    }
    return 0;
}
```