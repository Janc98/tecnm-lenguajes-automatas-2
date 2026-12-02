# Bitácora de Requerimientos y Auditoría IA — Sesión 33
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Derramamiento a Memoria (Spilling)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul 
**Matrícula:** 24531399 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Manejo de pila ante agotamiento de registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar manualmente la implementación identifiqué que el principal problema era controlar correctamente la cantidad de valores vivos que superan los registros disponibles. También tuve que analizar cómo recorrer un arreglo para encontrar el valor cuyo próximo uso se encuentra más lejano.
Una dificultad fue considerar los casos especiales, principalmente cuando el arreglo está vacío o el puntero es NULL. Además, fue necesario cuidar que, cuando dos valores tienen el mismo próximo uso, se seleccione el índice menor. Para resolverlo utilicé una comparación estrictamente mayor (>), evitando cambiar la víctima cuando existe un empate.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Instrucciones push/pop hacia stack frame |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto:
Estoy desarrollando la Sesión 33 de Lenguajes y Autómatas II.
El tema es Derramamiento a Memoria (Register Spilling).
Necesito implementar dos funciones en lenguaje C para manejar
los valores vivos que superan la cantidad de registros disponibles.

Rol:
Actúa como un ingeniero de software especializado en lenguaje C,
arquitectura de computadoras y desarrollo de compiladores.

Especificación:
Implementa las siguientes funciones respetando exactamente
las firmas del archivo api_sesion33.h:

int ranuras_derrame(int vivas, int registros);
int victima_desalojo(const int *proximos, int n);

La función ranuras_derrame debe devolver cero cuando los valores
vivos caben en los registros disponibles. Si los superan,
debe devolver la diferencia entre ambos valores.

La función victima_desalojo debe seleccionar el índice cuyo
próximo uso sea más lejano. Si existe un empate, debe ganar
el índice menor.

Si el arreglo es NULL o n es menor o igual a cero,
debe devolver -1.

Condiciones:
- Utilizar C estándar C11.
- No incluir main().
- No modificar las firmas originales.
- Evitar advertencias con -Wall -Wextra -Werror.
- Utilizar código modular y fácil de comprender.
- Considerar los casos borde.

Output:
Entrega el código completo para ia_sesion33_c.c,
incluyendo api_sesion33.h y las dos funciones implementadas.
Explica brevemente su funcionamiento y su complejidad
temporal y espacial.]
```

---

## 3. Código Devuelto por el Modelo
```c
/*
 * ia_sesion33_c.c
 * Fase 2: El Cientifico
 * Sesion 33 - Derramamiento a Memoria (Register Spilling)
 */

#include "api_sesion33.h"
#include <stddef.h>

/*
 * Calcula cuantas ranuras de derrame se necesitan.
 * Si los valores vivos superan los registros disponibles,
 * devuelve la diferencia.
 */
int ranuras_derrame(int vivas, int registros) {

    if (vivas <= registros) {
        return 0;
    }

    return vivas - registros;
}

/*
 * Selecciona la victima cuyo proximo uso esta mas lejano.
 * En caso de empate, conserva el indice menor.
 * Si el arreglo es NULL o esta vacio, devuelve -1.
 */
int victima_desalojo(const int *proximos, int n) {

    if (proximos == NULL || n <= 0) {
        return -1;
    }

    int indice_victima = 0;

    for (int i = 1; i < n; i++) {

        if (proximos[i] > proximos[indice_victima]) {
            indice_victima = i;
        }
    }

    return indice_victima;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Estrés con más de 10 variables activas

### Salida del harness
```text
=== AUDITORIA SESION 33 - Manejo de pila ante agotamiento de registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] ranuras_derrame(12, 8)             esperado: 4            obtenido: 4            OK
[ 2] ranuras_derrame(10, 8)             esperado: 2            obtenido: 2            OK
[ 3] ranuras_derrame(3, 8)              esperado: 0            obtenido: 0            OK
[ 4] victima_desalojo({1,9,4}, 3)       esperado: 1            obtenido: 1            OK
[ 5] victima_desalojo({2,2,2}, 3)       esperado: 0            obtenido: 0            OK
[ 6] victima_desalojo(NULL, 0)          esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Durante la revisión de la propuesta de inteligencia artificial identifiqué que era necesario comprobar especialmente el caso de un arreglo NULL o vacío. Si la función intenta recorrerlo sin validar primero el puntero y su tamaño, puede provocar un acceso inválido a memoria.
Para solucionar este posible problema agregué la condición if (proximos == NULL || n <= 0), que devuelve -1 cuando no existe un arreglo válido para seleccionar una víctima.
También revisé el caso de empate con los valores {2,2,2}. Comprobé que la función utiliza el operador > para conservar el índice menor cuando los próximos usos son iguales.
La auditoría permitió comprobar que las dos funciones cumplen con los seis casos establecidos por el docente. También aprendí que es importante revisar el código generado por IA y no confiar únicamente en su resultado sin realizar pruebas.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
