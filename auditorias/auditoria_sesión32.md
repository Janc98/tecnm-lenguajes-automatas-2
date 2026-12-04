# Bitácora de Requerimientos y Auditoría IA — Sesión 32
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Asignación Ingenua de Registros  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul
**Matrícula:** 24531399 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Asignador directo de temporales a registros  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar manualmente el código, identifiqué que era necesario validar correctamente el nombre de cada temporal antes de calcular su desplazamiento de memoria. También tuve que considerar que cada temporal ocupa 8 bytes y que su posición dentro de la pila se calcula mediante la fórmula -8 * (N + 1). Una dificultad fue evitar que se aceptaran nombres incorrectos, como una letra diferente de t o caracteres adicionales después del número. Además, tuve que respetar las firmas de las funciones establecidas en el archivo api_sesion32.h y evitar utilizar main(), porque el harness proporciona su propia función principal.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Uso de registros de propósito general |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy desarrollando la práctica de la sesión 32 de Lenguajes y
Autómatas II. Necesito implementar un asignador ingenuo de
registros en lenguaje C.

ROL:
Actúa como un ingeniero de software especializado en C,
compiladores y arquitectura x86-64.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando exactamente
las firmas de api_sesion32.h:

int slot_temporal(const char *temporal);
const char *registro_de_trabajo(int indice);

La función slot_temporal debe:
- Reconocer nombres como t0, t1, t2 y t7.
- Calcular el desplazamiento mediante -8 * (N + 1).
- Devolver 0 cuando el nombre sea inválido.
- Rechazar letras, signos y caracteres adicionales.
- Evitar desbordamientos numéricos.

La función registro_de_trabajo debe:
- Devolver %rax para el índice 0.
- Devolver %rbx para el índice 1.
- Devolver %r10 para el índice 2.
- Devolver %r11 para el índice 3.
- Devolver ninguno para índices negativos o mayores o iguales a 4.

El código debe compilar utilizando:
gcc -std=c11 -Wall -Wextra -Werror

No debe incluir main(), porque el harness contiene su propia
función principal.

OUTPUT:
Entrega el código completo en C, modular, comentado y
con análisis de complejidad temporal y espacial.]
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion32.h"
#include <limits.h>

int slot_temporal(const char *temporal)
{
    int numero = 0;
    int i = 1;

    if (temporal == 0 || temporal[0] != 't')
        return 0;

    if (temporal[1] == '\0')
        return 0;

    while (temporal[i] != '\0')
    {
        if (temporal[i] < '0' || temporal[i] > '9')
            return 0;

        int digito = temporal[i] - '0';

        if (numero > (INT_MAX / 8 - 1 - digito) / 10)
            return 0;

        numero = numero * 10 + digito;
        i++;
    }

    return -8 * (numero + 1);
}

const char *registro_de_trabajo(int indice)
{
    static const char *registros[] = {
        "%rax",
        "%rbx",
        "%r10",
        "%r11"
    };

    if (indice < 0 || indice >= 4)
        return "ninguno";

    return registros[indice];
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Mapeo eficiente de registros RAX, RBX

### Salida del harness
```text
=== AUDITORIA SESION 32 - Asignador directo de temporales a registros ===
Caso                               esperado:              obtenido:              resultado
[ 1] slot_temporal("t0")                esperado: -8           obtenido: -8           OK
[ 2] slot_temporal("t7")                esperado: -64          obtenido: -64          OK
[ 3] slot_temporal("x")                 esperado: 0            obtenido: 0            OK
[ 4] registro_de_trabajo(0)             esperado: %rax         obtenido: %rax         OK
[ 5] registro_de_trabajo(3)             esperado: %r11         obtenido: %r11         OK
[ 6] registro_de_trabajo(4)             esperado: ninguno      obtenido: ninguno      OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE. 
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Durante la revisión del código identifiqué que era importante comprobar los nombres de temporales que contienen caracteres adicionales, como t1x, así como los nombres que solamente contienen la letra t. Estos casos no deben aceptarse porque el formato correcto es una letra t seguida únicamente de números. También consideré los números demasiado grandes, ya que podrían provocar un desbordamiento al realizar el cálculo del desplazamiento.
Para solucionar estos problemas agregué validaciones de caracteres y comprobaciones de límites numéricos antes de realizar las operaciones. También verifiqué que la función de registros devolviera "ninguno" cuando recibe un índice fuera del rango permitido. De esta manera, el código cumple con las condiciones establecidas y funciona correctamente con las pruebas del harness.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragosa
**Firma digital:** [Usuario de GitHub]
