# Bitácora de Requerimientos y Auditoría IA — Sesión 39
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Auditoría de Rendimiento y Memoria  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Inspección de tiempos y fugas de memoria  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Durante la implementación manual identifiqué que uno de los principales problemas era controlar correctamente la memoria y validar las operaciones antes de realizarlas. En la función bloques_arena() fue necesario evitar errores de división entre cero, cantidades negativas y posibles desbordamientos al calcular el número de bloques necesarios. En la función fugas_en_log() el reto consistió en interpretar correctamente el registro de reservas y liberaciones, considerando espacios, saltos de línea y tabulaciones. También fue importante detectar liberaciones sin una reserva previa y evitar que el contador de memoria quedara en valores negativos.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Compilador sin memory leaks en Heap |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Actúa como un ingeniero de software especializado en sistemas
y compiladores.

CONTEXTO:
Estoy desarrollando una práctica de Lenguajes y Autómatas II
en lenguaje C99, utilizando GCC y bibliotecas estándar.

REQUERIMIENTOS:
1. Implementa la función bloques_arena() para calcular la
   cantidad de bloques necesarios para almacenar objetos.
2. La función debe validar valores negativos, tamaños de
   bloque iguales a cero y evitar desbordamientos.
3. Implementa fugas_en_log() para analizar un registro de
   reservas y liberaciones de memoria.
4. Utiliza 'm' para representar una reserva y 'f' para
   representar una liberación.
5. Acepta espacios, tabulaciones y saltos de línea como
   separadores.
6. Detecta registros inválidos, liberaciones sin reservas
   previas y punteros nulos.
7. No utilices memoria dinámica innecesaria.

RESTRICCIONES:
- Código compatible con C99.
- No incluir una función main().
- Utilizar únicamente bibliotecas estándar.
- Evitar advertencias con -Wall -Wextra -Werror.
- Mantener las funciones modulares y legibles.

SALIDA:
Entrega únicamente las implementaciones en C y un análisis
de complejidad temporal y espacial.]
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion39.h"
#include <limits.h>
#include <ctype.h>
#include <stddef.h>

int bloques_arena(int objetos, int tam_objeto, int tam_bloque)
{
    long long total;
    long long bloques;

    if (objetos < 0 || tam_objeto < 0 || tam_bloque <= 0) {
        return -1;
    }

    if (objetos == 0 || tam_objeto == 0) {
        return 0;
    }

    total = (long long)objetos * (long long)tam_objeto;

    bloques = total / tam_bloque;

    if (total % tam_bloque != 0) {
        bloques++;
    }

    if (bloques > INT_MAX) {
        return -1;
    }

    return (int)bloques;
}

int fugas_en_log(const char *log)
{
    int reservas = 0;
    const char *p;

    if (log == NULL) {
        return -1;
    }

    p = log;

    while (*p != '\0') {
        int longitud = 0;
        char operacion;

        while (*p != '\0' && isspace((unsigned char)*p)) {
            p++;
        }

        if (*p == '\0') {
            break;
        }

        operacion = *p;

        while (*p != '\0' && !isspace((unsigned char)*p)) {
            longitud++;
            p++;
        }

        if (longitud != 1) {
            return -1;
        }

        if (operacion == 'm') {
            reservas++;
        } else if (operacion == 'f') {
            if (reservas <= 0) {
                return -1;
            }

            reservas--;
        } else {
            return -1;
        }
    }

    return reservas;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de programas largos

### Salida del harness
```text
=== AUDITORIA SESION 39 - Inspeccion de tiempos y fugas de memoria ===
Caso                               esperado:              obtenido:              resultado
[ 1] bloques_arena(1000, 32, 4096)      esperado: 8            obtenido: 8            OK
[ 2] bloques_arena(10, 32, 1024)        esperado: 1            obtenido: 1            OK
[ 3] bloques_arena(0, 32, 4096)         esperado: 0            obtenido: 0            OK
[ 4] fugas_en_log("m f")                esperado: 0            obtenido: 0            OK
[ 5] fugas_en_log("m m f")              esperado: 1            obtenido: 1            OK
[ 6] fugas_en_log("f")                  esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
>
 La IA omitió considerar algunos casos borde, como recibir un registro nulo (`NULL`), encontrar una operación desconocida (`x`) o intentar liberar memoria sin haber realizado una reserva previa (`f`). También era necesario evitar errores al calcular los bloques cuando el tamaño del bloque es cero o cuando el resultado supera el límite del tipo de dato `int`.
 Para solucionarlo, agregué validaciones que detectan estos errores, comprueban que las operaciones sean únicamente `m` o `f` y utilizan el tipo `long long` para evitar desbordamientos durante los cálculos. De esta manera, el programa puede identificar registros incorrectos y manejar de forma más segura la memoria.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragoza 
**Firma digital:** [Usuario de GitHub]
