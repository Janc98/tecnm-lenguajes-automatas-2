# Bitácora de Requerimientos y Auditoría IA — Sesión 34
**Materia:** Lenguajes y Autómatas II (SCD-1016)  
**Tema:** Marco de Pila y Prólogo/Epílogo  
**Docente Titular:** MCC. Iván Márquez Larios (`ijmarquezl`)  
**Estudiante:** Jose Alfredo Nahuat Canul
**Matrícula:** 24531399
**Track:** C (el harness evalúa C; la versión en Rust es opcional y no se califica con este harness)  

---

## 1. Fase 1: El Artesano (Dificultad Manual)
*Reto:* Configuración de punteros RBP y RSP  
*Describe qué problema o restricción de memoria/sintaxis identificaste al codificar a mano:Al realizar la implementación manual tuve que comprender cómo calcular el espacio necesario para las variables locales sin afectar la alineación de la pila. La principal dificultad fue entender que el tamaño del marco no solamente debe cubrir los bytes de las variables locales, sino que también debe considerar los registros callee-saved que fueron preservados previamente. También tuve que cuidar que el resultado mantuviera la alineación de 16 bytes requerida por la convención de llamada System V AMD64. Otra restricción fue respetar las firmas de las funciones declaradas en el archivo api_sesion34.h y evitar agregar una función main(), porque esta ya se encuentra en el harness.*
> 

---

## 2. Fase 2: El Científico (Ingeniería de Requerimientos C-R-E-O)

### 2.1 Matriz de Especificación Formal
| Elemento C-R-E-O | Definición Técnica |
| :--- | :--- |
| **Contexto (C)** | C99 / GCC o Rust 2021 sin bibliotecas no estándar |
| **Rol (R)** | Ingeniero de software de sistemas y compiladores |
| **Especificación (E)** | Convención de llamada ABI System V |
| **Output (O)** | Solo código modular y análisis de complejidad |

### 2.2 Prompt Estructurado
```text
[Actúa como un ingeniero de software especializado en
lenguaje C, arquitectura x86-64 y desarrollo de compiladores.

CONTEXTO:
Estoy realizando la Sesión 34 de Lenguajes y Autómatas II.
Necesito implementar el marco de pila (Stack Frame),
el prólogo y el epílogo de una función.

ROL:
Actúa como un programador experto en C y arquitectura
de computadoras, especializado en la convención ABI
System V AMD64.

ESPECIFICACIÓN:
Implementa las siguientes funciones respetando
exactamente las firmas de api_sesion34.h:

int marco_alineado(int locales, int callee_saved);
const char *epilogo(void);

La función marco_alineado debe:
1. Recibir los bytes de variables locales.
2. Recibir el número de registros callee-saved preservados.
3. Calcular el menor tamaño de marco que cubra las
   variables locales y mantenga RSP alineado a 16 bytes.
4. Considerar que el prólogo ya empujó RBP y los
   registros callee-saved.
5. Devolver -1 si alguno de los parámetros es negativo.

La función epilogo debe devolver exactamente:
"leave; ret"

RESTRICCIONES:
- Utilizar C11.
- No incluir main().
- No modificar las firmas de las funciones.
- No utilizar bibliotecas externas.
- Compilar con -Wall -Wextra -Werror.
- Evitar advertencias del compilador.

OUTPUT:
Entrega el código completo de ia_sesion34_c.c,
con comentarios explicativos y listo para compilar
junto con el harness de la actividad.]
```

---

## 3. Código Devuelto por el Modelo
```c

/*
 * ia_sesion34_c.c - Fase 2: El Cientifico
 * Sesion 34: Marco de Pila (Stack Frame)
 * Materia: Lenguajes y Automatas II
 *
 * Implementacion del calculo de marco alineado
 * y del epilogo de una funcion.
 */

#include "api_sesion34.h"

/*
 * Funcion: marco_alineado
 * Descripcion:
 * Calcula el menor espacio necesario para las variables
 * locales, manteniendo la alineacion de RSP a 16 bytes.
 *
 * Parametros:
 * locales: bytes necesarios para variables locales.
 * callee_saved: cantidad de registros preservados.
 *
 * Retorno:
 * -1 si algun parametro es negativo.
 * El tamaño minimo del marco alineado en caso contrario.
 */
int marco_alineado(int locales, int callee_saved) {

    /* Validar que los parametros sean positivos o cero */
    if (locales < 0 || callee_saved < 0) {
        return -1;
    }

    /*
     * Si el numero de registros preservados es impar,
     * se necesita una alineacion de 8 bytes.
     * Si es par, se necesita una alineacion de 0 bytes.
     */
    int alineacion = (callee_saved % 2) * 8;

    /* Iniciar con el espacio requerido por las variables */
    int marco = locales;

    /*
     * Incrementar el tamaño hasta encontrar el menor
     * valor que cumpla con la alineacion requerida.
     */
    while (marco % 16 != alineacion) {
        marco++;
    }

    return marco;
}

/*
 * Funcion: epilogo
 * Descripcion:
 * Devuelve la secuencia compacta utilizada para
 * finalizar una funcion y restaurar la pila.
 */
const char *epilogo(void) {

    return "leave; ret";
}

```

---

## 4. Fase 3: El Auditor (Resultados del Test Harness)
*Pruebas ejecutadas:* Preservación de registros Callee-Saved

### Salida del harness
```text
=== AUDITORIA SESION 34 - Configuracion de punteros RBP y RSP ===
Caso                               esperado:              obtenido:              resultado
[ 1] marco_alineado(0, 0)               esperado: 0            obtenido: 0            OK
[ 2] marco_alineado(8, 0)               esperado: 16           obtenido: 16           OK
[ 3] marco_alineado(24, 0)              esperado: 32           obtenido: 32           OK
[ 4] marco_alineado(8, 1)               esperado: 8            obtenido: 8            OK
[ 5] marco_alineado(-1, 0)              esperado: -1           obtenido: -1           OK
[ 6] epilogo()                          esperado: leave; ret   obtenido: leave; ret   OK

RESULTADO: 6/6 pruebas superadas
TODO EN VERDE.
```

* [ ] Caso base y límites superados sin *Crash*.
* [ ] No existen accesos fuera de límites ni *Memory Leaks*.
* [ ] La complejidad teórica coincide con la implementada.

### Reporte Crítico
*¿Qué caso borde o problema omitió la IA y cómo lo solucionaste?*
> 
Durante la revisión del código generado por la IA identifiqué que el harness proporcionado solamente prueba un valor negativo en el parámetro locales, pero no contempla directamente un valor negativo en callee_saved.
Para comprobar esta condición revisé el contrato de la actividad, donde se establece que cualquier parámetro negativo debe rechazarse con el valor -1.
Por este motivo, agregué una validación para ambos parámetros al inicio de la función marco_alineado(). Posteriormente, identifiqué como prueba adicional el caso marco_alineado(8, -1), cuyo resultado esperado es -1.
De esta manera comprobé que la implementación también contempla este caso borde y no solamente los ejemplos proporcionados por el harness.

---Jose Alfredo Nahuat Canul Unidad: Ignacio Zaragoza 
**Firma digital:** [Usuario de GitHub]
