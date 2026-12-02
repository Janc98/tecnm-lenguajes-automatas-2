# Bitácora de Requerimientos y Auditoría IA — Sesión 31
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Introducción a Ensamblador x86-64  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul  
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo de TAC a instrucciones mov/add/sub  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar la implementación manual identifiqué que una de las principales dificultades fue comprender cómo se relacionan las operaciones representadas mediante código intermedio TAC con las instrucciones del lenguaje ensamblador x86-64. Tuve que identificar correctamente cada operador aritmético para relacionarlo con su mnemónico correspondiente: ADDQ para la suma, SUBQ para la resta e IMULQ para la multiplicación.
También encontré dificultades al analizar la cadena de texto que contiene el cuádruplo, ya que era necesario identificar el destino, los operandos y el operador, respetando los espacios y la sintaxis establecida. Además, fue importante validar que los datos fueran números enteros y evitar errores cuando la cadena estuviera incompleta o tuviera un formato incorrecto.
Comprendí que en ensamblador las operaciones se realizan utilizando registros de la CPU y que es necesario respetar el tamaño de los datos y las reglas de representación numérica.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Sintaxis estándar de ensamblador GNU |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy trabajando en la Sesión 31 de la materia Lenguajes y
Autómatas II. Necesito desarrollar un programa en lenguaje C
que permita realizar el mapeo de operaciones TAC a instrucciones
del ensamblador x86-64.

ROL:
Actúa como un ingeniero de software especializado en arquitectura
de computadoras, lenguaje ensamblador y desarrollo de compiladores.

ESPECIFICACIÓN:
Desarrolla dos funciones respetando exactamente las siguientes
firmas:

const char *mnemonico(char op);
long ejecutar_tac(const char *tac);

La función mnemonico debe identificar los operadores:
+ y devolver "addq".
- y devolver "subq".
* y devolver "imulq".
Para cualquier operador desconocido debe devolver "nop".

La función ejecutar_tac debe recibir cuádruplos con el formato:
tN = A op B

Donde A y B son números enteros decimales con signo y op puede
ser +, - o *.

Debe realizar la operación correspondiente y devolver el
resultado calculado.

Consideraciones:
- Validar que el cuádruplo tenga una estructura correcta.
- Manejar cadenas NULL.
- Rechazar operadores desconocidos.
- Validar errores de conversión numérica.
- No permitir caracteres adicionales al final de la cadena.
- Evitar comportamientos indefinidos en las operaciones
  aritméticas.
- Utilizar las bibliotecas estándar de C.
- No incluir la función main().
- Mantener compatibilidad con GCC y las opciones
  -std=c11 -Wall -Wextra -Werror.

OUTPUT:
Entrega el código completo en C, modular y comentado.
Explica brevemente la complejidad temporal y espacial
de las funciones implementadas.]
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion31.h"
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>
#include <errno.h>
#include <string.h>

const char *mnemonico(char op) {
    switch (op) {
        case '+':
            return "addq";
        case '-':
            return "subq";
        case '*':
            return "imulq";
        default:
            return "nop";
    }
}

long ejecutar_tac(const char *tac) {
    const char *p;
    char *fin;
    long a, b, valor;
    unsigned long resultado;

    if (tac == NULL)
        return 0;

    p = tac;

    if (*p++ != 't')
        return 0;

    if (!isdigit((unsigned char)*p))
        return 0;

    while (isdigit((unsigned char)*p))
        p++;

    while (isspace((unsigned char)*p))
        p++;

    if (*p++ != '=')
        return 0;

    while (isspace((unsigned char)*p))
        p++;

    errno = 0;
    a = strtol(p, &fin, 10);

    if (fin == p || errno == ERANGE)
        return 0;

    p = fin;

    while (isspace((unsigned char)*p))
        p++;

    char op = *p++;

    if (op != '+' && op != '-' && op != '*')
        return 0;

    while (isspace((unsigned char)*p))
        p++;

    errno = 0;
    b = strtol(p, &fin, 10);

    if (fin == p || errno == ERANGE)
        return 0;

    p = fin;

    while (isspace((unsigned char)*p))
        p++;

    if (*p != '\0')
        return 0;

    switch (op) {
        case '+':
            resultado = (unsigned long)a + (unsigned long)b;
            break;

        case '-':
            resultado = (unsigned long)a - (unsigned long)b;
            break;

        case '*':
            resultado = (unsigned long)a * (unsigned long)b;
            break;

        default:
            return 0;
    }

    memcpy(&valor, &resultado, sizeof(valor));

    return valor;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Ejecución de operaciones aritméticas en CPU

### Salida del harness
```text
=== AUDITORIA SESION 31 - Mapeo de TAC a instrucciones mov/add/sub ===
Caso                               esperado:              obtenido:              resultado
[ 1] mnemonico('+')                     esperado: addq         obtenido: addq         OK
[ 2] mnemonico('*')                     esperado: imulq        obtenido: imulq        OK
[ 3] mnemonico('?')                     esperado: nop          obtenido: nop          OK
[ 4] ejecutar_tac("t0 = 4 + 5")         esperado: 9            obtenido: 9            OK
[ 5] ejecutar_tac("t1 = 10 - 25")       esperado: -15          obtenido: -15          OK
[ 6] ejecutar_tac("t2 = 7 * 6")         esperado: 42           obtenido: 42           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la inteligencia artificial identifiqué que, aunque cumplía correctamente con los seis casos establecidos por el harness, no se estaban probando situaciones adicionales como recibir una cadena vacía, un cuádruplo incompleto, un operador desconocido o números que superaran el rango permitido por el tipo de dato long.
Para comprobar el comportamiento ante estas situaciones, revisé las validaciones realizadas mediante las funciones strtol(), isdigit() e isspace(). También observé que el programa verifica si la cadena termina correctamente y devuelve cero cuando encuentra un formato inválido.
Como mejora, consideré importante agregar pruebas adicionales para comprobar estos casos y verificar los límites de los números enteros. También identifiqué que el programa realiza la operación mediante aritmética de enteros sin signo y utiliza memcpy() para recuperar la representación del resultado, por lo que su comportamiento está orientado a la arquitectura x86-64 utilizada en esta práctica.
Con esta revisión comprendí que no es suficiente con obtener resultados correctos en los casos principales, sino que también es necesario verificar cómo responde un programa cuando recibe datos incorrectos o valores extremos.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragoza 
**Firma digital:** [Usuario de GitHub]
