# Bitácora de Requerimientos y Auditoría IA — Sesión 14
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Declaración vs Uso de Variables  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul  
**Matrícula:** 24531399 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Detección de variables no declaradas  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:AAl realizar el código manualmente identifiqué que el principal problema era controlar que una variable estuviera declarada antes de utilizarla. También tuve que evitar que se registrara dos veces el mismo nombre dentro de la tabla de símbolos. Otra dificultad fue realizar las comparaciones correctamente, ya que no se deben confundir nombres parecidos como "x" y "xy". Además, fue necesario validar los valores NULL, los nombres vacíos y el espacio disponible en la tabla para evitar errores de memoria.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Invariante de definición previa |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Contexto:
Estoy trabajando en Lenguajes y Autómatas II, en la sesión 14,
sobre declaración y uso de variables. Utilizo C99 y GCC.

Rol:
Actúa como un ingeniero de software especializado en
programación de sistemas y desarrollo de compiladores.

Especificación:
Implementa las funciones declarar() y usar() en lenguaje C.

Debes respetar las siguientes firmas:
int declarar(Tabla *tabla, const char *nombre);
int usar(const Tabla *tabla, const char *nombre);

Requisitos:
1. declarar() debe insertar un nombre si todavía no existe.
2. Debe devolver 1 cuando la declaración sea exitosa.
3. Debe devolver 0 cuando el nombre ya esté declarado.
4. Debe devolver -1 cuando reciba NULL, un nombre vacío
   o cuando la tabla esté llena.
5. usar() debe devolver 1 si el nombre ya fue declarado.
6. Debe devolver 0 si el nombre no existe.
7. Utilizar strcmp() para comparar nombres completos.
8. No confundir nombres como "x" y "xy".
9. No permitir que se incremente el total al redeclarar.
10. Respetar el límite TABLA_MAX.
11. No modificar las estructuras ni las firmas del archivo
    api_sesion14.h.
12. No incluir una función main().

Output:
Entrega únicamente código modular en C, con comentarios
y una explicación breve de la complejidad temporal y espacial.
El código debe compilar con:
gcc -std=c11 -Wall -Wextra -Werror]
```

---

## 3. Código Devuelto por el Modelo
```c
/*
 * ia_sesion14_c.c
 * Fase 2: El Cientifico
 * Declaracion previa y redeclaracion
 */

#include "api_sesion14.h"
#include <string.h>

/* Funcion auxiliar para buscar un nombre */
static int buscar_nombre(const Tabla *tabla, const char *nombre) {

    int posicion = 0;

    while (posicion < tabla->total) {

        if (strcmp(tabla->nombres[posicion], nombre) == 0) {
            return posicion;
        }

        posicion++;
    }

    return -1;
}

/* Declarar una variable */
int declarar(Tabla *tabla, const char *nombre) {

    if (tabla == NULL || nombre == NULL || nombre[0] == '\0') {
        return -1;
    }

    if (buscar_nombre(tabla, nombre) != -1) {
        return 0;
    }

    if (tabla->total >= TABLA_MAX) {
        return -1;
    }

    tabla->nombres[tabla->total] = nombre;
    tabla->total += 1;

    return 1;
}

/* Utilizar una variable */
int usar(const Tabla *tabla, const char *nombre) {

    if (tabla == NULL || nombre == NULL || nombre[0] == '\0') {
        return 0;
    }

    if (buscar_nombre(tabla, nombre) >= 0) {
        return 1;
    }

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Uso antes de declarar y redeclaración

### Salida del harness
```text
=== AUDITORIA SESION 14 - Declaracion previa y redeclaracion ===
Caso                               esperado:              obtenido:              resultado
[ 1] usar sin declarar                  esperado: 0            obtenido: 0            OK
[ 2] usar despues de declarar           esperado: 1            obtenido: 1            OK
[ 3] redeclarar el mismo nombre         esperado: 0            obtenido: 0            OK
[ 4] total tras redeclarar              esperado: 1            obtenido: 1            OK
[ 5] prefijo no es el mismo nombre      esperado: 0            obtenido: 0            OK
[ 6] declarar nombre vacio              esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la IA identifiqué que no se contemplaba de manera explícita el caso de una tabla llena ni la validación de una tabla con valores NULL. Aunque el código sí incluye la validación de punteros y del límite TABLA_MAX, estos casos no aparecen directamente en las seis pruebas del harness. Por eso, es importante considerar pruebas adicionales para verificar que no se produzcan accesos fuera de los límites de memoria. También observé que la función utiliza strcmp() para comparar los nombres completos, evitando confundir variables con nombres similares. Finalmente, comprobé que el código cumpliera con las pruebas proporcionadas y obtuviera 6 de 6 resultados correctos.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
