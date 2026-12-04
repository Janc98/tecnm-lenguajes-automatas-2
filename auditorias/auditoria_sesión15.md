# Bitácora de Requerimientos y Auditoría IA — Sesión 15
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Bloques Anidados y Ciclo de Vida  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul
**Matrícula:** 24531399  
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Operaciones Push y Pop de ámbito  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar el código manualmente, identifiqué que era necesario reservar memoria dinámicamente para crear cada nuevo ámbito utilizando malloc(). También tuve que asegurarme de que el nuevo ámbito conservara el enlace hacia su padre mediante el puntero padre. Una dificultad importante fue controlar la liberación de memoria con free(), porque solamente se debe liberar el ámbito actual y nunca la raíz. También fue necesario comprobar que los parámetros no fueran NULL para evitar errores durante la ejecución.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Liberación de memoria al cerrar bloque |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy trabajando en la Sesión 15 de la materia Lenguajes y
Autómatas II. Necesito implementar operaciones push y pop
para administrar ámbitos anidados utilizando el lenguaje C11.

ROL:
Actúa como un ingeniero de software especializado en
programación de sistemas y compiladores.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente
las firmas declaradas en api_sesion15.h:

Ambito *push_ambito(Ambito *actual, const char *nombre);
Ambito *pop_ambito(Ambito *actual);

La función push_ambito debe:
- Validar que actual y nombre no sean NULL.
- Reservar memoria dinámicamente para un nuevo ámbito.
- Comprobar si la reserva de memoria fue exitosa.
- Guardar el nombre recibido.
- Enlazar el nuevo ámbito con su padre.
- Devolver el nuevo ámbito o NULL si ocurre un error.

La función pop_ambito debe:
- Validar que el ámbito actual no sea NULL.
- Evitar eliminar la raíz cuando padre sea NULL.
- Guardar el puntero al padre.
- Liberar únicamente el ámbito actual.
- Devolver el puntero al padre.

OUTPUT:
Devuelve únicamente el código C completo para
ia_sesion15_c.c.
Incluye api_sesion15.h y las bibliotecas necesarias.
No agregues main().
El código debe compilar con:
gcc -std=c11 -Wall -Wextra -Werror]
```

---

## 3. Código Devuelto por el Modelo
```c

#include "api_sesion15.h"
#include <stdlib.h>

Ambito *push_ambito(Ambito *actual, const char *nombre)
{
    Ambito *nuevo;

    if (actual == NULL || nombre == NULL)
    {
        return NULL;
    }

    nuevo = calloc(1, sizeof(Ambito));

    if (nuevo == NULL)
    {
        return NULL;
    }

    nuevo->padre = actual;
    nuevo->nombre = nombre;

    return nuevo;
}

Ambito *pop_ambito(Ambito *actual)
{
    Ambito *anterior;

    if (actual == NULL || actual->padre == NULL)
    {
        return NULL;
    }

    anterior = actual->padre;

    free(actual);

    return anterior;
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Aislamiento de variables fuera de bloque

### Salida del harness
```text
=== AUDITORIA SESION 15 - Push y pop de ambitos ===
Caso                               esperado:              obtenido:              resultado
[ 1] nombre del ambito nuevo            esperado: if           obtenido: if           OK
[ 2] profundidad con dos push           esperado: 3            obtenido: 3            OK
[ 3] pop devuelve el padre              esperado: 1            obtenido: 1            OK
[ 4] pop sobre la raiz                  esperado: 1            obtenido: 1            OK
[ 5] push con padre NULL                esperado: 1            obtenido: 1            OK
[ 6] profundidad tras pop               esperado: 2            obtenido: 2            OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la inteligencia artificial, observé que guarda directamente el apuntador del nombre recibido en lugar de realizar una copia independiente de la cadena. Esto significa que el nombre debe permanecer válido mientras exista el ámbito. Si la memoria original deja de estar disponible, podría producirse un acceso inválido. Para evitar este problema, se debe garantizar que la cadena original permanezca disponible o realizar una copia dinámica del nombre y liberarla al eliminar el ámbito. También identifiqué que el harness no comprueba de manera independiente algunos casos como pop_ambito(NULL) y push_ambito() con nombre NULL, aunque el código sí contempla estas condiciones.

--- Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
