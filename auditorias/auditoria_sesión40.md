# Bitácora de Requerimientos y Auditoría IA — Sesión 40
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Hito 4: Demostración Final del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul 
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Compilador Modular Funcional Completo  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Durante la implementación manual identifiqué que uno de los principales retos era administrar correctamente las variables y sus valores durante la ejecución del programa. Fue necesario utilizar una estructura llamada Variable y un arreglo de tamaño limitado para almacenar los nombres y valores de cada variable. También tuve que cuidar el recorrido del texto fuente, identificar las asignaciones, reconocer la instrucción return y respetar los operadores aritméticos permitidos (+, - y *).
Otra dificultad fue evitar errores al leer los nombres de las variables y avanzar correctamente entre instrucciones separadas por punto y coma. Para solucionarlo implementé funciones auxiliares que permiten leer identificadores, buscar variables, obtener números y evaluar expresiones. Finalmente, comprobé que las variables no asignadas devolvieran cero y que el programa terminara al encontrar un return.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Reporte Final de Arquitectura y Pruebas |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy desarrollando la Sesión 40 de la materia Lenguajes
y Autómatas II. Necesito completar un compilador modular
que interprete un pequeño lenguaje de programación escrito
en C11 utilizando GCC.

ROL:
Actúa como un ingeniero de software especializado en
lenguaje C, compiladores e interpretación de expresiones.

ESPECIFICACIÓN:
Implementa la función:

long ejecutar_programa(const char *fuente);

Debes respetar exactamente la interfaz definida en
api_sesion40.h.

El programa debe:
1. Leer instrucciones de asignación de variables.
2. Almacenar los nombres y valores de las variables.
3. Permitir actualizar variables existentes.
4. Evaluar expresiones con los operadores +, - y *.
5. Resolver números enteros y variables como operandos.
6. Considerar que las variables no asignadas valen cero.
7. Ejecutar return y devolver su resultado inmediatamente.
8. Devolver cero cuando la fuente sea NULL, esté vacía
   o no exista una instrucción return.
9. Respetar el orden de ejecución de las instrucciones.
10. Evitar accesos fuera de los límites del arreglo.

RESTRICCIONES:
- Utilizar C11.
- No modificar la firma de la función.
- No incluir una función main().
- No utilizar bibliotecas externas.
- Evitar advertencias con -Wall -Wextra -Werror.
- Utilizar funciones auxiliares modulares.
- Cada expresión contiene como máximo un operador
  entre dos átomos.

OUTPUT:
Entrega el código completo de ia_sesion40_c.c,
incluyendo las bibliotecas estándar necesarias,
las funciones auxiliares y la implementación de
ejecutar_programa().
Explica brevemente su funcionamiento.]
```

---

## 3. Código Devuelto por el Modelo
```c

#include "api_sesion40.h"
#include <ctype.h>
#include <string.h>
#include <stddef.h>

/* Saltar espacios en blanco */
static const char *ia_saltar(const char *p) {
    while (*p == ' ' || *p == '\t' ||
           *p == '\n' || *p == '\r') {
        p++;
    }
    return p;
}

/* Comprobar si es una letra */
static int ia_es_letra(char c) {
    return isalpha((unsigned char)c) || c == '_';
}

/* Comprobar letras, numeros o guion bajo */
static int ia_es_alnum(char c) {
    return isalnum((unsigned char)c) || c == '_';
}

/* Leer identificadores */
static const char *ia_leer_nombre(
    const char *p, char *destino, int cap) {

    int len = 0;

    while (ia_es_alnum(*p)) {
        if (len < cap - 1) {
            destino[len++] = *p;
        }
        p++;
    }

    destino[len] = '\0';
    return p;
}

/* Buscar una variable */
static long ia_buscar(
    const Variable *vars, int n, const char *nombre) {

    int i;

    for (i = 0; i < n; i++) {
        if (strcmp(vars[i].nombre, nombre) == 0) {
            return vars[i].valor;
        }
    }

    /* Las variables no asignadas valen cero */
    return 0;
}

/* Leer un numero o una variable */
static const char *ia_leer_atomo(
    const char *p,
    const Variable *vars,
    int n,
    long *valor) {

    int signo = 1;

    p = ia_saltar(p);

    if (*p == '+' || *p == '-') {
        if (*p == '-') {
            signo = -1;
        }

        p++;
        p = ia_saltar(p);
    }

    /* Leer numero entero */
    if (*p >= '0' && *p <= '9') {
        long v = 0;

        while (*p >= '0' && *p <= '9') {
            v = v * 10 + (*p - '0');
            p++;
        }

        *valor = signo * v;
        return p;
    }

    /* Leer variable */
    if (ia_es_letra(*p)) {
        char nombre[16];

        p = ia_leer_nombre(p, nombre, 16);
        *valor = signo * ia_buscar(vars, n, nombre);

        return p;
    }

    *valor = 0;
    return p;
}

/* Evaluar expresiones aritmeticas */
static long ia_evaluar(
    const char *p,
    const Variable *vars,
    int n,
    const char **fin) {

    long a = 0;
    long b = 0;
    char op;

    p = ia_leer_atomo(p, vars, n, &a);
    p = ia_saltar(p);

    /* Solo se permite un operador */
    if (*p == '+' || *p == '-' || *p == '*') {
        op = *p;
        p++;

        p = ia_leer_atomo(p, vars, n, &b);

        if (op == '+') {
            a += b;
        } else if (op == '-') {
            a -= b;
        } else {
            a *= b;
        }
    }

    *fin = p;
    return a;
}

/* Funcion principal del interprete */
long ejecutar_programa(const char *fuente) {
    Variable vars[16];
    int n = 0;
    const char *p;

    /* Comprobar fuente NULL */
    if (fuente == NULL) {
        return 0;
    }

    p = ia_saltar(fuente);

    /* Recorrer las instrucciones */
    while (*p != '\0') {
        p = ia_saltar(p);

        if (*p == '\0') {
            break;
        }

        /* Ignorar punto y coma */
        if (*p == ';') {
            p++;
            continue;
        }

        /* Identificar instruccion return */
        if (strncmp(p, "return", 6) == 0 &&
            !ia_es_alnum(p[6])) {

            const char *fin;

            p += 6;

            /* Devolver resultado y terminar */
            return ia_evaluar(p, vars, n, &fin);
        }

        /* Identificar asignacion */
        if (ia_es_letra(*p)) {
            char nombre[16];
            const char *fin;
            long valor;
            int encontrada = 0;
            int i;

            p = ia_leer_nombre(p, nombre, 16);
            p = ia_saltar(p);

            if (*p == '=') {
                p++;

                /* Evaluar expresion */
                valor = ia_evaluar(p, vars, n, &fin);

                /* Actualizar variable existente */
                for (i = 0; i < n; i++) {
                    if (strcmp(vars[i].nombre, nombre) == 0) {
                        vars[i].valor = valor;
                        encontrada = 1;
                        break;
                    }
                }

                /* Registrar variable nueva */
                if (!encontrada && n < 16) {
                    strcpy(vars[n].nombre, nombre);
                    vars[n].valor = valor;
                    n++;
                }

                p = fin;
            }
        }

        /* Avanzar hasta la siguiente instruccion */
        while (*p != '\0' && *p != ';') {
            p++;
        }

        if (*p == ';') {
            p++;
        }
    }

    /* Si no existe return, devolver cero */
    return 0;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Batería de 10 programas completos de prueba

### Salida del harness
```text
=== AUDITORIA SESION 40 - Compilador Modular Funcional Completo ===
Caso                               esperado:              obtenido:              resultado
[ 1] x = 5; return x + 3                esperado: 8            obtenido: 8            OK
[ 2] x = 2; y = x * 3; return y - 1     esperado: 5            obtenido: 5            OK
[ 3] a = 4; b = a * a; return b         esperado: 16           obtenido: 16           OK
[ 4] return 7                           esperado: 7            obtenido: 7            OK
[ 5] x = 0; return x                    esperado: 0            obtenido: 0            OK
[ 6] return z                           esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la inteligencia artificial, identifiqué que las seis pruebas del harness comprobaban principalmente el funcionamiento de las asignaciones, operaciones aritméticas y la instrucción `return`, pero no evaluaban todos los casos límite del programa.
Uno de los problemas que observé fue que no se comprobaban directamente situaciones como recibir un puntero `NULL`, ejecutar un programa vacío, no incluir una instrucción `return` o intentar registrar más de 16 variables. Para atender estos casos revisé la implementación y verifiqué que existieran las condiciones necesarias: validar `fuente == NULL`, devolver cero cuando no se encuentra `return` y comprobar que el arreglo tenga espacio disponible mediante `n < 16` antes de almacenar una variable nueva.
También identifiqué que era importante verificar que las variables no declaradas devolvieran cero y que las variables existentes conservaran su valor actualizado durante la ejecución.
Finalmente, ejecuté el harness con las opciones de compilación `-Wall -Wextra -Werror` y comprobé que la implementación del Científico obtuvo **6 de 6 pruebas superadas**. Esto me permitió comprender que el código generado por IA debe revisarse y someterse a pruebas adicionales para garantizar su funcionamiento en diferentes situaciones.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
