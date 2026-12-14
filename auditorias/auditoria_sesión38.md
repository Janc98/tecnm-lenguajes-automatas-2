# Bitácora de Requerimientos y Auditoría IA — Sesión 38
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Enlace y Creación de Binarios ELF  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul 
**Matrícula:** 24531399 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Llamada a ensamblador as y enlazador gcc  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al desarrollar el código manualmente, identifiqué que era necesario recorrer correctamente la cadena de símbolos sin salir de sus límites y reconocer cuáles terminaban exactamente con la marca :U. También tuve que considerar el uso de punteros, variables auxiliares y condiciones para evitar errores al trabajar con cadenas vacías. Otra dificultad fue aplicar correctamente una operación AND bit a bit para obtener los 8 bits inferiores del valor de retorno de main.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Generación de binario ejecutable nativo |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy desarrollando la Sesión 38 de la materia Lenguajes y
Autómatas II. Necesito implementar dos funciones en lenguaje
C para un proyecto de compiladores relacionado con el
enlazado y la creación de binarios ELF.

ROL:
Actúa como un ingeniero de software especializado en C,
sistemas operativos y desarrollo de compiladores.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente
las firmas del archivo api_sesion38.h:

int codigo_salida(int retorno_main);
int simbolos_sin_resolver(const char *tabla);

1. codigo_salida debe devolver los 8 bits inferiores del
valor recibido utilizando una operación AND con 0xFF.

2. simbolos_sin_resolver debe recorrer una cadena que
contiene símbolos separados por espacios y contar únicamente
los tokens que terminan exactamente en :U.

3. Debe ignorar espacios, tabulaciones y saltos de línea.

4. Debe devolver 0 cuando la cadena esté vacía o sea NULL.

5. No debe contar tokens terminados en :T ni aquellos que
contengan :U en una posición diferente al final.

6. No debe modificar la cadena original.

OUTPUT:
Entrega únicamente código C modular, comentado y funcional.
No incluyas main().
Utiliza bibliotecas estándar.
El código debe compilar con:

gcc -std=c11 -Wall -Wextra -Werror

Explica brevemente la complejidad temporal y espacial.]
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion38.h"
#include <stddef.h>
#include <ctype.h>

/* Obtiene los 8 bits inferiores del retorno de main. */
int codigo_salida(int retorno_main)
{
    return (int)((unsigned int)retorno_main & 0xFFu);
}

/* Cuenta los símbolos que terminan exactamente en :U. */
int simbolos_sin_resolver(const char *tabla)
{
    int contador = 0;
    const char *inicio;

    if (tabla == NULL) {
        return 0;
    }

    while (*tabla != '\0') {

        /* Ignorar espacios en blanco. */
        while (*tabla != '\0' &&
               isspace((unsigned char)*tabla)) {
            tabla++;
        }

        if (*tabla == '\0') {
            break;
        }

        inicio = tabla;

        /* Recorrer el token actual. */
        while (*tabla != '\0' &&
               !isspace((unsigned char)*tabla)) {
            tabla++;
        }

        /* Comprobar si termina en :U. */
        if ((tabla - inicio) >= 2 &&
            tabla[-2] == ':' &&
            tabla[-1] == 'U') {
            contador++;
        }
    }

    return contador;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Comprobación de código de salida ($?)

### Salida del harness
```text
=== AUDITORIA SESION 38 - Llamada a ensamblador as y enlazador gcc ===
Caso                               esperado:              obtenido:              resultado
[ 1] codigo_salida(42)                  esperado: 42           obtenido: 42           OK
[ 2] codigo_salida(256)                 esperado: 0            obtenido: 0            OK
[ 3] codigo_salida(-1)                  esperado: 255          obtenido: 255          OK
[ 4] simbolos_sin_resolver("printf:U malloc:U main:T") esperado: 2            obtenido: 2            OK
[ 5] simbolos_sin_resolver("")          esperado: 0            obtenido: 0            OK
[ 6] simbolos_sin_resolver("main:T")    esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Durante la revisión de la solución generada por la IA se identificó que el harness original no contemplaba una prueba específica para una tabla con valor NULL ni para diferentes separadores en blanco.
Para comprobar estos casos se propusieron pruebas adicionales:
Una tabla NULL debe devolver 0.
Una tabla con tabulaciones y saltos de línea debe contar correctamente los símbolos indefinidos.
Un símbolo que contiene :U pero no termina exactamente con esa marca no debe contabilizarse.
Se verificó que la implementación contempla estos casos mediante la validación del puntero, la función isspace() y la comprobación de los dos últimos caracteres de cada token.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragoza 
**Firma digital:** [Usuario de GitHub]
