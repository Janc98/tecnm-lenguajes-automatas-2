# Bitácora de Requerimientos y Auditoría IA — Sesión 36
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Traducción de Comparaciones y Saltos  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul 
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Instrucciones cmp, jmp y saltos condicionales  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar el código manualmente, tuve dificultad para identificar qué instrucción de salto correspondía a cada operador relacional. También tuve que diferenciar entre las comparaciones con signo y sin signo, porque utilizan instrucciones diferentes en ensamblador. Otra dificultad fue utilizar correctamente la función strcmp() para comparar cadenas de texto y evitar errores cuando el operador recibido no era válido.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Mapeo de banderas de estado de CPU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy desarrollando un traductor de comparaciones y saltos
a ensamblador x86-64 para la materia Lenguajes y Autómatas II.

ROL:
Actúa como un ingeniero de software experto en lenguaje C,
arquitectura de computadoras y diseño de compiladores.

ESPECIFICACIÓN:
Implementa las siguientes funciones:

const char *salto_para(const char *operador, int con_signo);
int evaluar_salto(const char *operador, long a, long b);

La función salto_para debe reconocer los operadores:
<, <=, >, >=, == y !=.

Para comparaciones con signo utiliza:
<  = jl
<= = jle
>  = jg
>= = jge

Para comparaciones sin signo utiliza:
<  = jb
<= = jbe
>  = ja
>= = jae

Para igualdad utiliza je y para diferencia jne.

La función evaluar_salto debe comparar los valores
recibidos y devolver 1 si la condición es verdadera
y 0 si es falsa.

Si recibe un operador desconocido debe devolver nop
en salto_para y 0 en evaluar_salto.

No modifiques las firmas originales.
No incluyas main().
El código debe compilar con:
gcc -std=c11 -Wall -Wextra -Werror.

OUTPUT:
Entrega el código C completo, modular, ordenado
y compatible con el harness de pruebas proporcionado.]
```
---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion36.h"
#include <string.h>

const char *salto_para(const char *operador, int con_signo) {

    if (operador == NULL) {
        return "nop";
    }

    if (strcmp(operador, "<") == 0) {
        return con_signo ? "jl" : "jb";
    }

    if (strcmp(operador, "<=") == 0) {
        return con_signo ? "jle" : "jbe";
    }

    if (strcmp(operador, ">") == 0) {
        return con_signo ? "jg" : "ja";
    }

    if (strcmp(operador, ">=") == 0) {
        return con_signo ? "jge" : "jae";
    }

    if (strcmp(operador, "==") == 0) {
        return "je";
    }

    if (strcmp(operador, "!=") == 0) {
        return "jne";
    }

    return "nop";
}

int evaluar_salto(const char *operador, long a, long b) {

    if (operador == NULL) {
        return 0;
    }

    if (strcmp(operador, "<") == 0) {
        return (a < b) ? 1 : 0;
    }

    if (strcmp(operador, "<=") == 0) {
        return (a <= b) ? 1 : 0;
    }

    if (strcmp(operador, ">") == 0) {
        return (a > b) ? 1 : 0;
    }

    if (strcmp(operador, ">=") == 0) {
        return (a >= b) ? 1 : 0;
    }

    if (strcmp(operador, "==") == 0) {
        return (a == b) ? 1 : 0;
    }

    if (strcmp(operador, "!=") == 0) {
        return (a != b) ? 1 : 0;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estructuras if y ciclos en ensamblador

### Salida del harness
```text
=== AUDITORIA SESION 36 - Instrucciones cmp, jmp y saltos condicionales ===
Caso                               esperado:              obtenido:              resultado
[ 1] salto_para("<", 1)                 esperado: jl           obtenido: jl           OK
[ 2] salto_para("<", 0)                 esperado: jb           obtenido: jb           OK
[ 3] salto_para("==", 0)                esperado: je           obtenido: je           OK
[ 4] evaluar_salto("<", 3, 5)           esperado: 1            obtenido: 1            OK
[ 5] evaluar_salto(">=", 5, 5)          esperado: 1            obtenido: 1            OK
[ 6] evaluar_salto("!=", 7, 7)          esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. 
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
La IA inicialmente podía omitir la validación de operadores nulos o desconocidos. Esto podía provocar errores al intentar comparar una cadena que no contiene un operador válido. Para solucionar este problema agregué una validación con operador == NULL al inicio de ambas funciones. También agregué una respuesta predeterminada para operadores desconocidos, devolviendo "nop" en salto_para() y 0 en evaluar_salto(). De esta manera el programa puede manejar entradas no válidas sin provocar fallos.

--- Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
