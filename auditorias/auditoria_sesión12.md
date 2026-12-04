# Bitácora de Requerimientos y Auditoría IA — Sesión 12
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Atributos de Símbolos y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul 
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Estructura de registro de símbolos  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar la implementación manual identifiqué que no es suficiente con sumar el tamaño de cada variable para calcular su posición en memoria, porque es necesario respetar la alineación de cada tipo de dato. Por ejemplo, una variable de tipo char ocupa 1 byte, mientras que una variable int necesita comenzar en una dirección múltiplo de 4. También tuve que considerar los diferentes tamaños de los tipos de datos y validar que el registro no fuera NULL, que el cursor no fuera negativo y que el tipo de dato existiera. Una dificultad adicional fue evitar desbordamientos de enteros al realizar las operaciones para calcular los desplazamientos.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Cálculo de desplazamientos y alineación |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Actúa como un ingeniero de software especializado en sistemas
y compiladores.

CONTEXTO:
Estoy trabajando en Lenguajes y Autómatas II, sesión 12,
utilizando lenguaje C99 y compilador GCC.

ROL:
Desarrolla una solución modular y eficiente para administrar
los atributos de símbolos y calcular posiciones de memoria.

ESPECIFICACIÓN:
Implementa las siguientes funciones:

int ancho_de_tipo(const char *tipo);
int asignar_offset(Simbolo *simbolo, int cursor);

La estructura Simbolo está declarada en api_sesion12.h.

La función ancho_de_tipo debe devolver los siguientes tamaños:

char = 1 byte
short = 2 bytes
int = 4 bytes
float = 4 bytes
double = 8 bytes
puntero = 8 bytes

Si el tipo no existe debe devolver -1.

La función asignar_offset debe:
1. Validar que el registro no sea NULL.
2. Rechazar cursores negativos.
3. Obtener el tamaño del tipo mediante ancho_de_tipo().
4. Calcular el desplazamiento respetando la alineación natural.
5. Guardar el desplazamiento calculado en simbolo->offset.
6. Devolver el cursor donde comenzará la siguiente variable.
7. Rechazar operaciones que puedan provocar desbordamiento
   de enteros.
8. Devolver -1 cuando exista algún error.

RESTRICCIONES:
- No modificar las firmas de las funciones.
- No incluir una función main().
- Utilizar únicamente bibliotecas estándar.
- El código debe compilar con:
  gcc -std=c11 -Wall -Wextra -Werror

OUTPUT:
Devuelve únicamente el código modular en C y un análisis
breve de su complejidad temporal y espacial.]
```

---

## 3. Código Devuelto por el Modelo
```c

/*
 * ia_sesion12_c.c
 * Fase 2: El Cientifico
 * Registro de simbolos y calculo de memoria.
 */

#include "api_sesion12.h"
#include <string.h>
#include <limits.h>

int ancho_de_tipo(const char *tipo) {

    if (tipo == NULL) {
        return -1;
    }

    if (strcmp(tipo, "char") == 0) {
        return 1;
    }
    else if (strcmp(tipo, "short") == 0) {
        return 2;
    }
    else if (strcmp(tipo, "int") == 0 ||
             strcmp(tipo, "float") == 0) {
        return 4;
    }
    else if (strcmp(tipo, "double") == 0 ||
             strcmp(tipo, "puntero") == 0) {
        return 8;
    }

    return -1;
}

int asignar_offset(Simbolo *simbolo, int cursor) {

    int tamano;
    int residuo;
    int desplazamiento;

    if (simbolo == NULL || cursor < 0) {
        return -1;
    }

    tamano = ancho_de_tipo(simbolo->tipo);

    if (tamano <= 0) {
        return -1;
    }

    residuo = cursor % tamano;

    if (residuo == 0) {
        desplazamiento = cursor;
    }
    else {
        int ajuste = tamano - residuo;

        if (cursor > INT_MAX - ajuste) {
            return -1;
        }

        desplazamiento = cursor + ajuste;
    }

    if (desplazamiento > INT_MAX - tamano) {
        return -1;
    }

    simbolo->offset = desplazamiento;

    return desplazamiento + tamano;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Alineación de tipos y tamaños en bytes

### Salida del harness
```text
=== AUDITORIA SESION 12 - Registro de simbolo y offsets alineados ===
Caso                               esperado:              obtenido:              resultado
[ 1] ancho_de_tipo("int")               esperado: 4            obtenido: 4            OK
[ 2] ancho_de_tipo("double")            esperado: 8            obtenido: 8            OK
[ 3] int en cursor 0                    esperado: 4            obtenido: 4            OK
[ 4] char e int: offset de b            esperado: 4            obtenido: 4            OK
[ 5] double desde cursor 4              esperado: 8            obtenido: 8            OK
[ 6] registro NULL                      esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la IA identifiqué que era importante considerar los casos de desbordamiento de enteros durante el cálculo de los desplazamientos. Si el cursor se encuentra cerca del valor máximo permitido por un entero, sumar los bytes necesarios para realizar la alineación podría provocar un desbordamiento. Para solucionar este problema se agregaron validaciones utilizando INT_MAX, comprobando que las operaciones fueran seguras antes de realizarlas. También se verificó que los registros NULL, los cursores negativos y los tipos desconocidos fueran rechazados correctamente. Finalmente, se ejecutó el harness y se obtuvieron las seis pruebas superadas, confirmando que la implementación cumple con los casos de evaluación establecidos.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
