# Bitácora de Requerimientos y Auditoría IA — Sesión 35
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Paso de Argumentos por Registro  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Mapeo a registros RDI, RSI, RDX, RCX, R8, R9  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar la implementación manual identifiqué que era necesario llevar un control independiente de los argumentos enteros y flotantes, ya que utilizan diferentes grupos de registros. También tuve que cuidar los índices de los arreglos para evitar accesos fuera de sus límites. Una dificultad fue identificar cuándo los argumentos ya no podían almacenarse en registros y debían enviarse a la pila. Para solucionarlo utilicé condiciones que verifican la cantidad de registros disponibles.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Alineación de pila a 16 bytes |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Actúa como un ingeniero de software especializado en
sistemas y compiladores.

CONTEXTO:
Estoy trabajando en la sesión 35 de Lenguajes y Autómatas II.
Necesito implementar el paso de argumentos por registros
utilizando la convención System V AMD64.

ROL:
Desarrollador experto en lenguaje C y arquitectura x86-64.

ESPECIFICACIÓN:
Implementa las funciones:

const char *registro_argumento(int indice, char tipo);
int en_pila(int total, int flotantes);

Los primeros seis argumentos enteros utilizan los registros:
%rdi, %rsi, %rdx, %rcx, %r8 y %r9.

Los primeros ocho argumentos flotantes utilizan:
%xmm0 hasta %xmm7.

Los contadores de registros enteros y flotantes deben ser
independientes.

Cuando se exceda la cantidad de registros disponibles,
el argumento debe enviarse a la pila.

Respeta las firmas originales de api_sesion35.h.
No agregues una función main().
Evita advertencias con -Wall -Wextra -Werror.

OUTPUT:
Entrega el código completo en C, modular y funcional,
listo para compilar con el harness de la sesión 35.]
```

---

## 3. Código Devuelto por el Modelo
```c
/* ia_sesion35_c.c - Fase 2: El Cientifico
 * Sesion 35: Paso de Parametros por Registro y Convencion ABI
 *
 * Implementacion generada mediante Inteligencia Artificial.
 */

#include "api_sesion35.h"

const char *registro_argumento(int indice, char tipo) {

    static const char *registros_enteros[] = {
        "%rdi", "%rsi", "%rdx",
        "%rcx", "%r8", "%r9"
    };

    static const char *registros_flotantes[] = {
        "%xmm0", "%xmm1", "%xmm2", "%xmm3",
        "%xmm4", "%xmm5", "%xmm6", "%xmm7"
    };

    if (indice < 0) {
        return "pila";
    }

    if (tipo == 'e') {
        if (indice < 6) {
            return registros_enteros[indice];
        }
        return "pila";
    }

    if (tipo == 'f') {
        if (indice < 8) {
            return registros_flotantes[indice];
        }
        return "pila";
    }

    return "pila";
}

int en_pila(int total, int flotantes) {

    if (total < 0 || flotantes < 0 || flotantes > total) {
        return 0;
    }

    int enteros = total - flotantes;

    int enteros_pila = 0;
    int flotantes_pila = 0;

    if (enteros > 6) {
        enteros_pila = enteros - 6;
    }

    if (flotantes > 8) {
        flotantes_pila = flotantes - 8;
    }

    return enteros_pila + flotantes_pila;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Funciones con múltiples parámetros

### Salida del harness
```text
=== AUDITORIA SESION 35 - Mapeo a registros RDI, RSI, RDX, RCX, R8, R9 ===
Caso                               esperado:              obtenido:              resultado
[ 1] registro_argumento(0, 'e')         esperado: %rdi         obtenido: %rdi         OK
[ 2] registro_argumento(5, 'e')         esperado: %r9          obtenido: %r9          OK
[ 3] registro_argumento(3, 'f')         esperado: %xmm3        obtenido: %xmm3        OK
[ 4] registro_argumento(6, 'e')         esperado: pila         obtenido: pila         OK
[ 5] en_pila(8, 0)                      esperado: 2            obtenido: 2            OK
[ 6] en_pila(7, 3)                      esperado: 0            obtenido: 0            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Un caso borde que se debe considerar es cuando la función recibe un índice negativo o un tipo de argumento diferente de los permitidos. Esto podría provocar un acceso incorrecto a los arreglos de registros. Para solucionarlo agregué condiciones que verifican que el índice sea válido y que el tipo corresponda a un argumento entero o flotante. También agregué validaciones para evitar cantidades negativas o inconsistentes en la función en_pila(). De esta manera el programa puede manejar entradas incorrectas sin provocar errores de ejecución.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
