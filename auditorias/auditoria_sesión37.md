# Bitácora de Requerimientos y Auditoría IA — Sesión 37
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Integración de Pipeline del Compilador  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul
**Matrícula:** 24531399 
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Conexión de Frontend, TAC y Backend  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Durante la implementación manual identifiqué que era necesario calcular correctamente el espacio que ocuparía el código ensamblador dentro del buffer de salida. También tuve que cuidar la sintaxis de las instrucciones de ensamblador, especialmente el uso del símbolo % en los registros, ya que al utilizar snprintf() se debe escribir como %% para que aparezca correctamente en el resultado.

Otro problema fue evitar que se escribiera información incompleta cuando el buffer no tuviera capacidad suficiente. Para solucionarlo utilicé snprintf(NULL, 0, ...), que permite calcular el tamaño necesario antes de escribir el contenido.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Flujo modular completo sin fisuras |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[CONTEXTO:
Estoy desarrollando un proyecto de Lenguajes y Autómatas II
en lenguaje C. Necesito implementar la función
emitir_funcion() para integrar el pipeline de un compilador.

ROL:
Actúa como un ingeniero de software especializado en
programación en C, compiladores y arquitectura x86-64.

ESPECIFICACIÓN:
Implementa la función:

int emitir_funcion(const char *nombre, int retorno,
                   char *salida, int cap);

Debe cumplir los siguientes requisitos:

1. Validar que nombre y salida no sean NULL.
2. Validar que la capacidad del buffer sea suficiente.
3. No escribir nada si ocurre un error.
4. Generar las siguientes instrucciones:
   .text
   .globl nombre
   nombre:
   pushq %rbp
   movq %rsp, %rbp
   movq $retorno, %rax
   leave
   ret
5. Cada instrucción debe terminar con un salto de línea.
6. Devolver 0 si la operación es correcta y -1 si ocurre
   algún error.
7. Mantener exactamente la firma establecida en
   api_sesion37.h.
8. No incluir la función main().
9. Utilizar snprintf() para calcular y escribir el contenido.

OUTPUT:
Entrega únicamente la implementación completa en C,
con sus encabezados necesarios y comentarios breves.
El código debe compilar con:
gcc -std=c11 -Wall -Wextra -Werror]
```

---

## 3. Código Devuelto por el Modelo
```c
#include "api_sesion37.h"
#include <stdio.h>

int emitir_funcion(const char *nombre, int retorno,
                   char *salida, int cap)
{
    int longitud;

    if (nombre == NULL || salida == NULL || cap <= 0) {
        return -1;
    }

    longitud = snprintf(NULL, 0,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre, nombre, retorno);

    if (longitud < 0 || longitud >= cap) {
        return -1;
    }

    snprintf(salida, (size_t)cap,
        ".text\n"
        ".globl %s\n"
        "%s:\n"
        "pushq %%rbp\n"
        "movq %%rsp, %%rbp\n"
        "movq $%d, %%rax\n"
        "leave\n"
        "ret\n",
        nombre, nombre, retorno);

    return 0;
}
```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Compilación de código fuente a ASM

### Salida del harness
```text
=== AUDITORIA SESION 37 - Conexion de Frontend, TAC y Backend ===
Caso                               esperado:              obtenido:              resultado
[ 1] emitir_funcion("main", 7)          esperado: 0            obtenido: 0            OK
[ 2] salida .globl main                 esperado: 1            obtenido: 1            OK
[ 3] salida pushq %rbp                  esperado: 1            obtenido: 1            OK
[ 4] salida movq $7, %rax               esperado: 1            obtenido: 1            OK
[ 5] emitir_funcion(NULL)               esperado: -1           obtenido: -1           OK
[ 6] buffer de 16 bytes                 esperado: -1           obtenido: -1           OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Al revisar el código generado por la IA identifiqué que no contemplaba el caso de recibir un nombre de función vacío (""). Aunque validaba los punteros NULL y la capacidad del buffer, no comprobaba que el nombre realmente contuviera caracteres.
Para solucionar este problema agregué la condición nombre[0] == '\0' en la validación inicial de la implementación del Artesano. De esta manera se evita generar una etiqueta de función vacía y se devuelve -1 cuando el nombre no es válido.
Este caso adicional no estaba incluido en las seis pruebas originales del harness, por lo que fue necesario identificarlo mediante la revisión del código y proponer una validación adicional.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragoza
**Firma digital:** [Usuario de GitHub]
