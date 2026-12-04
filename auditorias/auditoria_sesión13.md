# Bitácora de Requerimientos y Auditoría IA — Sesión 13
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Manejo de Ámbitos (Scope Global/Local)  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul 
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Pila de tablas de símbolos (Stack Scopes)  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar la implementación manual identifiqué que uno de los principales problemas es mantener correctamente los ámbitos relacionados mediante apuntadores, ya que cada ámbito debe conocer a su ámbito padre para poder realizar una búsqueda jerárquica. También tuve dificultad para controlar el espacio disponible en el arreglo de nombres, porque cada ámbito solamente puede almacenar un máximo de 8 identificadores.
Otro problema fue comprender cómo funciona el ocultamiento de variables (Shadowing), debido a que una variable puede tener el mismo nombre en diferentes ámbitos. Para resolverlo, fue necesario que la función declarar() solamente revisara el ámbito actual, mientras que la función buscar() recorriera desde el ámbito más interno hasta llegar a la raíz.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Ocultamiento de variables (Shadowing) |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Actúa como un ingeniero de software especializado en sistemas
y compiladores.

CONTEXTO:
Trabaja en lenguaje C99 utilizando GCC y únicamente bibliotecas
estándar. La implementación debe utilizar la estructura Ambito
definida en api_sesion13.h.

ROL:
Compórtate como un desarrollador experto en estructuras de datos,
tablas de símbolos y manejo de ámbitos en compiladores.

ESPECIFICACIÓN:
Implementa las funciones declarar() y buscar() respetando
exactamente las siguientes firmas:

int declarar(Ambito *ambito, const char *nombre);
const char *buscar(const Ambito *ambito, const char *nombre);

La función declarar() debe:
1. Validar que el ámbito y el nombre no sean NULL.
2. Rechazar nombres vacíos.
3. Verificar que el ámbito no esté lleno.
4. Evitar identificadores duplicados dentro del mismo ámbito.
5. Permitir el mismo identificador en ámbitos diferentes.
6. Guardar el nombre y actualizar el contador.
7. Retornar 1 si se declara correctamente, 0 si ya existe
   y -1 si ocurre un error.

La función buscar() debe:
1. Validar los parámetros recibidos.
2. Buscar el identificador en el ámbito actual.
3. Si no existe, continuar buscando en el ámbito padre.
4. Respetar el ocultamiento de variables (Shadowing).
5. Retornar el nombre del ámbito donde se encontró.
6. Retornar NULL si el identificador no existe.

SALIDA:
Entrega únicamente código modular en C, sin main(),
compatible con -std=c11 -Wall -Wextra -Werror.
Incluye un análisis de complejidad temporal de las funciones.
No modifiques las estructuras ni las firmas establecidas
en api_sesion13.h.]
```

---

## 3. Código Devuelto por el Modelo
```c

/*
 * ia_sesion13_c.c
 * Fase 2: El Cientifico
 * Manejo de ambitos globales y locales.
 */

#include "api_sesion13.h"
#include <string.h>

int declarar(Ambito *ambito, const char *nombre)
{
    if (ambito == NULL || nombre == NULL || nombre[0] == '\0') {
        return -1;
    }

    if (ambito->total < 0 || ambito->total >= AMBITO_MAX) {
        return -1;
    }

    int posicion = 0;

    while (posicion < ambito->total) {

        if (ambito->nombres[posicion] != NULL &&
            strcmp(ambito->nombres[posicion], nombre) == 0) {
            return 0;
        }

        posicion++;
    }

    ambito->nombres[posicion] = nombre;
    ambito->total++;

    return 1;
}

const char *buscar(const Ambito *ambito, const char *nombre)
{
    if (ambito == NULL || nombre == NULL || nombre[0] == '\0') {
        return NULL;
    }

    const Ambito *actual = ambito;

    while (actual != NULL) {

        int posicion = 0;

        while (posicion < actual->total &&
               posicion < AMBITO_MAX) {

            if (actual->nombres[posicion] != NULL &&
                strcmp(actual->nombres[posicion], nombre) == 0) {
                return actual->nombre;
            }

            posicion++;
        }

        actual = actual->padre;
    }

    return NULL;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Búsqueda jerárquica de identificadores

### Salida del harness
```text
=== AUDITORIA SESION 13 - Pila de ambitos y busqueda jerarquica ===
Caso                               esperado:              obtenido:              resultado
[ 1] declarar(&g, "x")                  esperado: 1            obtenido: 1            OK
[ 2] buscar en el mismo ambito          esperado: global       obtenido: global       OK
[ 3] buscar subiendo al padre           esperado: global       obtenido: global       OK
[ 4] shadowing en el hijo               esperado: bloque       obtenido: bloque       OK
[ 5] tres niveles hasta la raiz         esperado: raiz         obtenido: raiz         OK
[ 6] nombre no declarado                esperado: (nulo)       obtenido: (nulo)       OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la IA identifiqué que no se contemplaba explícitamente el caso de encontrar una posición nula dentro del arreglo de nombres de un ámbito. Si se intentaba comparar ese elemento utilizando strcmp() directamente, podía producirse un error de ejecución.
Para solucionar este problema agregué una validación que comprueba que el elemento no sea NULL antes de realizar la comparación. También verifiqué que el contador de elementos no fuera negativo ni superara la capacidad máxima permitida de 8 identificadores.
Después de realizar estas comprobaciones y compilar nuevamente el programa, ejecuté el harness con las opciones -std=c11 -Wall -Wextra -Werror. Los seis casos de prueba se ejecutaron correctamente y se obtuvo el resultado de 6/6 pruebas superadas.
Esta práctica me permitió comprender que los ámbitos locales y globales se pueden organizar mediante estructuras enlazadas y que la búsqueda debe comenzar desde el ámbito actual para respetar el ocultamiento de variables.

--- Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragoza 
**Firma digital:** [Usuario de GitHub]
