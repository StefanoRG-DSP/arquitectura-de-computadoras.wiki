# Segmentación de datos a través del Datapath

> Material base: explicación de pipeline usando una arquitectura RISC basada en el [ISA de MIPS](https://s3-eu-west-1.amazonaws.com/downloads-mips/documents/MD00086-2B-MIPS32BIS-AFP-6.06.pdf).

## 1. Etapas de una instrucción

Para completar una instrucción en lenguaje ensamblador, esta debe recorrer el circuito del *datapath*. Para facilitar el análisis, se considera una arquitectura RISC basada en MIPS.

Ejemplo:

```asm
lw $8, 0x60($10)
```

Si el registro `$10` contiene la dirección base `0x00400000`, entonces la dirección efectiva de memoria se calcula como:

```text
0x00400000 + 0x60 = 0x00400060
```

Por tanto, la instrucción carga en `$8` el contenido de memoria ubicado en `0x00400060`.

```text
$8 <- Mem[0x00400060]
```

De forma general, cada instrucción puede dividirse en cinco etapas:

1. **Instruction Fetch (IF)**: búsqueda de la instrucción.
2. **Instruction Decode (ID)**: decodificación de la instrucción y lectura de registros.
3. **Execute (EX)**: ejecución de la operación o cálculo de dirección.
4. **Memory Access (MEM)**: acceso a memoria, si la instrucción lo requiere.
5. **Write Back (WB)**: escritura del resultado en el banco de registros.

<img width="1818" height="700" alt="image" src="https://github.com/user-attachments/assets/8004cbcc-abcc-4664-87ba-1e24c9e08e68" />

## 2. Datapath segmentado o *pipelined datapath*

En una arquitectura MIPS simplificada, todas las instrucciones se representan mediante palabras de 32 bits. Por ello, el contador de programa (**PC**) normalmente se incrementa en 4 después de cada instrucción.

Para implementar segmentación, se agregan registros intermedios entre etapas del datapath. Estos registros permiten conservar información entre ciclos de reloj.

Los registros intermedios típicos son:

| Registro intermedio | Etapas que separa | Función principal |
|---|---|---|
| `IF/ID` | IF e ID | Guarda la instrucción obtenida y el valor actualizado del PC. |
| `ID/EX` | ID y EX | Guarda operandos, inmediato extendido y señales de control. |
| `EX/MEM` | EX y MEM | Guarda resultado de la ALU, datos para memoria y señales de control. |
| `MEM/WB` | MEM y WB | Guarda el dato leído de memoria o el resultado de la ALU para escritura final. |
<img width="2307" height="700" alt="image" src="https://github.com/user-attachments/assets/59d8fb93-c4a3-477d-a9c1-eec15c6422fe" />

La segmentación permite que varias instrucciones estén activas simultáneamente, cada una en una etapa distinta del datapath.

## 3. Ejemplo de instrucción `load word` (`lw`)

Se usa la instrucción `lw` porque permanece activa durante todas las etapas del datapath.

Formato general:

```asm
lw $rt, immed($rs)
```

La instrucción suma el inmediato `immed` al contenido del registro base `$rs` para obtener la dirección efectiva de memoria. Luego, el dato leído desde esa dirección se escribe en el registro destino `$rt`.

Formato de campos:

| Bits | Campo | Descripción |
|---|---|---|
| 31-26 | `opcode` | Código de operación. |
| 25-21 | `rs` | Registro base. |
| 20-16 | `rt` | Registro destino. |
| 15-0 | `immed` | Desplazamiento inmediato. |

### 3.1. Etapa IF: Instruction Fetch

En esta etapa, el procesador usa el valor del **PC** para acceder a la memoria de instrucciones y obtener la instrucción actual. En paralelo, se calcula `PC + 4` para apuntar a la siguiente instrucción.
<img width="2332" height="700" alt="image" src="https://github.com/user-attachments/assets/d405957e-b8e9-4e1e-a737-0a49eb331969" />

### 3.2. Etapa ID: Instruction Decode

En esta etapa, la instrucción se decodifica y se leen los registros indicados por sus campos. Para una instrucción `lw`, se lee el registro base `$rs`. Además, el inmediato de 16 bits se extiende a 32 bits mediante extensión de signo.
<img width="2350" height="700" alt="image" src="https://github.com/user-attachments/assets/3d993421-3468-45fd-9fb1-d772ec6b4ba4" />

### 3.3. Etapa EX: Execute

En esta etapa, la ALU calcula la dirección efectiva de memoria:

```text
Dirección efectiva = contenido($rs) + immed
```

Para `lw`, esta dirección se usará en la etapa MEM para leer la memoria de datos.
<img width="2348" height="700" alt="image" src="https://github.com/user-attachments/assets/d916ce92-3b2d-4b94-bef1-1b68b44b39cd" />

### 3.4. Etapa MEM: Memory Access

La memoria de datos se accede usando la dirección calculada por la ALU. Para `lw`, se realiza una operación de lectura.

```text
Dato leído = Mem[Dirección efectiva]
```
<img width="2355" height="700" alt="image" src="https://github.com/user-attachments/assets/8963e44f-e3e9-4e3c-b2b5-d6c78a2ef738" />

### 3.5. Etapa WB: Write Back

El dato leído desde memoria se escribe en el registro destino `$rt`.

```text
$rt <- Dato leído
```
<img width="2350" height="700" alt="image" src="https://github.com/user-attachments/assets/55b83036-71c6-48df-ab8c-bb246a581a74" />

## 4. Concepto de segmentación en el camino de datos

Una instrucción puede entenderse como una secuencia de pasos. En una implementación no segmentada, podría pensarse que una instrucción debe completar todos sus pasos antes de iniciar la siguiente. En cambio, en un procesador segmentado, diferentes instrucciones pueden ocupar diferentes etapas en el mismo ciclo de reloj.

Este enfoque se conoce como **paralelismo a nivel de instrucción** (*Instruction-Level Parallelism*, ILP).

Una analogía útil es el lavado de ropa. El proceso puede dividirse en etapas:

1. Colocar la ropa sucia en la lavadora.
2. Colocar la ropa limpia y mojada en la secadora.
3. Colocar la ropa seca en la tabla para doblarla.
4. Guardar la ropa en el cajón.

Si una sola carga de ropa realiza todas las etapas antes de comenzar la siguiente, el proceso es secuencial. 
<img width="1775" height="500" alt="image" src="https://github.com/user-attachments/assets/84dbb956-f8ba-4574-bf16-53b662b9a23c" />




Si, por el contrario, mientras una carga se seca otra se lava, se obtiene un comportamiento segmentado.
<img width="1790" height="500" alt="image" src="https://github.com/user-attachments/assets/aa564cee-96c4-4db1-bc91-3d1226bf82d5" />


## 5. Tiempo de ejecución sin pipeline y con pipeline

Considere las siguientes latencias por etapa:

| Clase de instrucción | Instruction fetch | Register read | ALU operation | Data access | Register write | Tiempo total |
|---|---:|---:|---:|---:|---:|---:|
| `lw` | 200 ps | 100 ps | 200 ps | 200 ps | 100 ps | 800 ps |
| `sw` | 200 ps | 100 ps | 200 ps | 200 ps | — | 700 ps |
| R-format (`add`, `sub`, `and`, `or`, `slt`) | 200 ps | 100 ps | 200 ps | — | 100 ps | 600 ps |
| `beq` | 200 ps | 100 ps | 200 ps | — | — | 500 ps |

En una implementación no segmentada, una instrucción debe completar todas sus etapas antes de que la siguiente avance. Por ejemplo, si varias instrucciones `lw` tardan 800 ps cada una, la ejecución secuencial de tres instrucciones tomaría aproximadamente:

```text
3 × 800 ps = 2400 ps
```

En una implementación segmentada ideal, cada etapa puede trabajar sobre una instrucción distinta. Si la etapa más lenta toma 200 ps, una nueva instrucción puede iniciar cada 200 ps.

En condiciones ideales:

```text
Tiempo entre instrucciones segmentado = Tiempo entre instrucciones no segmentado / Número de etapas
```

Sin embargo, en la práctica la ganancia no es exactamente igual al número de etapas porque:

- las etapas pueden estar desequilibradas;
- existen costos adicionales por los registros intermedios;
- pueden aparecer riesgos o *hazards*;
- algunas instrucciones no usan todas las etapas de la misma forma.

Por ello, la segmentación mejora principalmente la **productividad** o *throughput* de instrucciones, no necesariamente el tiempo de ejecución de una instrucción individual.

## 6. Ejemplo de ejecución segmentada

Considere la siguiente secuencia:

```asm
lw  $10, 20($1)
sub $11, $2, $3
add $12, $3, $4
lw  $13, 24($1)
add $14, $5, $6
```

En un pipeline ideal de cinco etapas, las instrucciones se solapan de la siguiente manera:

| Ciclo | `lw $10,20($1)` | `sub $11,$2,$3` | `add $12,$3,$4` | `lw $13,24($1)` | `add $14,$5,$6` |
|---:|---|---|---|---|---|
| CC1 | IF |  |  |  |  |
| CC2 | ID | IF |  |  |  |
| CC3 | EX | ID | IF |  |  |
| CC4 | MEM | EX | ID | IF |  |
| CC5 | WB | MEM | EX | ID | IF |
| CC6 |  | WB | MEM | EX | ID |
| CC7 |  |  | WB | MEM | EX |
| CC8 |  |  |  | WB | MEM |
| CC9 |  |  |  |  | WB |

La conclusión importante es que la segmentación mejora el rendimiento al incrementar la cantidad de instrucciones completadas por unidad de tiempo. Esto es relevante porque los programas reales ejecutan millones o miles de millones de instrucciones.

## 7. Riesgos del pipeline o *hazards*

Existen situaciones en las que no es posible ejecutar la siguiente etapa de una instrucción en el ciclo esperado. Estos problemas se conocen como **riesgos** o **hazards**.

Los principales tipos son:

1. **Riesgos estructurales**.
2. **Riesgos de datos**.
3. **Riesgos de control**.

## 8. Riesgos estructurales

Los riesgos estructurales ocurren cuando el hardware no puede soportar una combinación de instrucciones que desean usar el mismo recurso en el mismo ciclo de reloj.

Por ejemplo, si una instrucción intenta acceder a memoria de datos mientras otra intenta hacer *fetch* de una instrucción, podría existir una colisión si ambas operaciones comparten la misma memoria física o el mismo puerto de acceso.

Una forma de reducir estos riesgos es duplicar recursos o separar memoria de instrucciones y memoria de datos, como ocurre en una organización tipo Harvard.

## 9. Riesgos de datos

Los riesgos de datos ocurren cuando una instrucción depende del resultado de una instrucción anterior que todavía no ha completado su escritura.

Ejemplo:

```asm
add $s0, $s0, $s1
sub $s2, $s0, $s3
```

La instrucción `sub` necesita el nuevo valor de `$s0`, pero este valor puede no estar todavía escrito en el banco de registros cuando `sub` intenta leerlo.

## 10. Soluciones para riesgos de datos

Las soluciones pueden aplicarse en dos niveles:

1. **A nivel de compilador**: reordenamiento de instrucciones para reducir dependencias inmediatas.

### Ejemplo
## 1. Código en alto nivel

Considere el siguiente código en C:

```c
int ejemplo(int *A, int b, int c, int d, int e) {
    int x;
    int y;
    int z;

    x = A[0];
    y = b - c;
    z = x + d;

    return z + y + e;
}
```

La dependencia de datos aparece porque `z` usa el valor de `x`, pero `x` se obtiene desde memoria:

```c
x = A[0];
z = x + d;
```

En un pipeline MIPS clásico, una instrucción de carga (`lw`) no entrega el dato inmediatamente a la siguiente instrucción. Por eso, si una instrucción usa el dato justo después del `lw`, se produce un **load-use hazard**.

---

## 2. Asignación de registros

Para el ejemplo, se usará la siguiente asignación de registros:

```text
$a0 = dirección base del arreglo A
$a1 = b
$a2 = c
$a3 = d
$t4 = e

$t0 = x
$t1 = y
$t2 = z
$v0 = valor de retorno
```

---

## 3. Desensamblaje MIPS sin resolver la dependencia

Una traducción directa del código de alto nivel podría ser:

```asm
lw   $t0, 0($a0)      # x = A[0]
add  $t2, $t0, $a3    # z = x + d
sub  $t1, $a1, $a2    # y = b - c
add  $v0, $t2, $t1    # $v0 = z + y
add  $v0, $v0, $t4    # $v0 = z + y + e
jr   $ra              # retornar
```

El problema está en estas dos instrucciones consecutivas:

```asm
lw   $t0, 0($a0)      # produce $t0
add  $t2, $t0, $a3    # consume $t0 inmediatamente
```

La instrucción `add` necesita el valor de `$t0`, pero ese valor recién está disponible después de la carga desde memoria. Por eso, esta versión puede generar una dependencia de datos.

---

## 4. Visualización del problema en el pipeline

Suponiendo un pipeline clásico de cinco etapas:

```text
IF  = búsqueda de instrucción
ID  = decodificación / lectura de registros
EX  = ejecución
MEM = acceso a memoria
WB  = escritura de resultado
```

La secuencia problemática puede verse así:

```text
Ciclo:       1     2     3     4     5     6
lw $t0       IF    ID    EX    MEM   WB
add $t2            IF    ID    EX    MEM   WB
```

La instrucción `add` intenta usar `$t0` demasiado pronto. El valor cargado por `lw` todavía no está disponible cuando `add` lo necesita.

---

## 5. Solución A: resolver sin reorganizar instrucciones

Si no se desea cambiar el orden de las instrucciones útiles, se puede insertar un `nop` entre la instrucción que produce el dato y la instrucción que lo consume.

```asm
lw   $t0, 0($a0)      # x = A[0]
nop                   # espera por dependencia de datos
add  $t2, $t0, $a3    # z = x + d
sub  $t1, $a1, $a2    # y = b - c
add  $v0, $t2, $t1    # $v0 = z + y
add  $v0, $v0, $t4    # $v0 = z + y + e
jr   $ra              # retornar
```

En esta versión, el `nop` introduce una burbuja en el pipeline:

```text
lw   ->   nop   ->   add
```

El `nop` evita que `add` use `$t0` antes de tiempo. Esta solución es correcta, pero desperdicia un ciclo.

Visualmente:

```text
Ciclo:       1     2     3     4     5     6     7
lw $t0       IF    ID    EX    MEM   WB
nop                IF    ID    EX    MEM   WB
add $t2                  IF    ID    EX    MEM   WB
```

---

## 6. Solución B: resolver reorganizando instrucciones

Una solución más eficiente consiste en mover una instrucción independiente entre `lw` y `add`.

En este caso, la instrucción:

```asm
sub  $t1, $a1, $a2    # y = b - c
```

no depende de `$t0`. Por lo tanto, puede colocarse entre `lw` y `add`.

El código reorganizado queda así:

```asm
lw   $t0, 0($a0)      # x = A[0]
sub  $t1, $a1, $a2    # y = b - c
add  $t2, $t0, $a3    # z = x + d
add  $v0, $t2, $t1    # $v0 = z + y
add  $v0, $v0, $t4    # $v0 = z + y + e
jr   $ra              # retornar
```

En esta versión, la instrucción `sub` ocupa el lugar donde antes estaba el `nop`:

```text
lw   ->   sub   ->   add
```

Así, el procesador ejecuta una instrucción útil mientras el dato cargado por `lw` queda disponible.

Visualmente:

```text
Ciclo:       1     2     3     4     5     6     7
lw $t0       IF    ID    EX    MEM   WB
sub $t1            IF    ID    EX    MEM   WB
add $t2                  IF    ID    EX    MEM   WB
```

---

## 7. Comparación de las tres versiones

| Versión | Código clave | ¿Resuelve la dependencia? | Costo |
|---|---|---:|---|
| Sin resolver | `lw` seguido inmediatamente por `add` | No | Puede producir hazard |
| Resuelta sin reorganizar | `lw`, `nop`, `add` | Sí | Pierde un ciclo |
| Resuelta reorganizando | `lw`, `sub`, `add` | Sí | No desperdicia el ciclo |

---

## 8. Resumen conceptual

Una dependencia de datos ocurre cuando una instrucción necesita un dato producido por una instrucción anterior.

En este ejemplo:

```asm
lw   $t0, 0($a0)
add  $t2, $t0, $a3
```

la instrucción `add` depende del valor cargado por `lw`.

Hay dos formas simples de resolverlo:

```text
Sin reorganizar:
lw  -> nop -> instrucción dependiente

Con reorganización:
lw  -> instrucción independiente -> instrucción dependiente
```

La reorganización solo es válida si la instrucción movida no cambia el resultado del programa. Es decir, la instrucción movida no debe depender del dato cargado ni modificar registros que se necesiten antes de tiempo.


2. **A nivel de procesador**: mecanismos de hardware como *forwarding* y *stalling*.

### 10.1. Reordenamiento de instrucciones

El compilador puede intentar reorganizar las instrucciones para colocar instrucciones independientes entre una instrucción productora y una instrucción consumidora.

Esto reduce la cantidad de ciclos perdidos sin cambiar el resultado lógico del programa.

### 10.2. Forwarding

El *forwarding* consiste en detectar dependencias entre instrucciones consecutivas y crear rutas alternativas para reenviar el resultado directamente desde una etapa avanzada del pipeline hacia una etapa anterior que lo necesita.

La idea clave es que no siempre es necesario esperar hasta la etapa WB. Si el resultado ya fue calculado por la ALU, puede reenviarse directamente a una instrucción posterior.

Ejemplo:

```asm
sub $2, $1, $3
and $12, $2, $5
or  $13, $6, $2
add $14, $2, $2
sw  $15, 100($2)
```

En esta secuencia, varias instrucciones dependen del valor producido en `$2`. Con *forwarding*, el procesador puede reducir esperas al reenviar el resultado desde registros intermedios como `EX/MEM` o `MEM/WB` hacia la entrada de la ALU.

### 10.3. Stalling

Aunque el *forwarding* resuelve muchos casos, no elimina todas las esperas. En particular, después de una instrucción `lw`, el dato recién está disponible después de la etapa MEM.

Ejemplo:

```asm
lw  $2, 20($1)
and $4, $2, $5
or  $8, $2, $6
add $9, $4, $2
slt $1, $6, $7
```

La instrucción `and` necesita el valor cargado por `lw`. Como el dato aún no está listo en el momento en que `and` lo necesita, se debe insertar una burbuja o **stall**.

Un *stall* detiene temporalmente el avance de una o más instrucciones para preservar la corrección del programa.

## 11. Riesgos de control

Los riesgos de control aparecen en instrucciones de salto, especialmente en saltos condicionales.

Ejemplo:

```asm
40 beq $1, $3, 28
44 and $12, $2, $5
48 or  $13, $6, $2
52 add $14, $2, $2
72 lw  $4, 50($7)
```

La instrucción `beq` puede cambiar el valor del PC. El problema es que el procesador no sabe inmediatamente si debe continuar con la siguiente instrucción secuencial o saltar hacia la dirección objetivo.

Para resolver este problema se pueden usar dos estrategias generales:

1. **Detener el pipeline** hasta conocer el resultado de la condición.
2. **Predecir el salto**, es decir, asumir si el salto será tomado o no tomado.

### 11.1. Esperar la resolución del salto

Si el procesador espera hasta saber si el salto se toma, se pierden varios ciclos. Esta estrategia es simple, pero reduce el rendimiento porque introduce burbujas en el pipeline.

### 11.2. Predicción de saltos

La predicción de saltos intenta mantener ocupado el pipeline. El procesador predice si el salto será tomado o no tomado y continúa cargando instrucciones.

Si la predicción es correcta, se evita perder ciclos. Si la predicción es incorrecta, las instrucciones cargadas especulativamente deben descartarse, lo que genera una penalidad.

## 12. Supersegmentación

La **supersegmentación** consiste en dividir las etapas clásicas del pipeline en etapas más pequeñas. Esto puede permitir ciclos de reloj más cortos y mayor frecuencia de operación.

Por ejemplo, en lugar de tener cinco etapas grandes, el procesador podría tener más etapas más pequeñas. Esto aumenta el paralelismo temporal, pero también puede incrementar la penalidad ante riesgos de control o dependencias.

## 13. Superescalaridad

La **superescalaridad** permite ejecutar más de una instrucción por ciclo de reloj. Esto se logra usando múltiples unidades funcionales o múltiples pipelines en paralelo.

En un procesador superescalar, pueden emitirse dos o más instrucciones por ciclo si no existen dependencias o conflictos de recursos.

La superescalaridad exige más hardware, porque se requieren más unidades de ejecución, mayor capacidad de detección de dependencias y más lógica de control.

## 14. Diferencia entre pipeline, supersegmentación y superescalaridad

| Concepto | Idea principal | Tipo de mejora | Limitación principal |
|---|---|---|---|
| Pipeline | Solapar etapas de distintas instrucciones. | Mayor throughput. | Hazards y desbalance de etapas. |
| Supersegmentación | Dividir el pipeline en etapas más pequeñas. | Mayor frecuencia y más solapamiento temporal. | Mayor penalidad ante stalls y saltos. |
| Superescalaridad | Ejecutar varias instrucciones por ciclo. | Paralelismo explícito entre instrucciones. | Más hardware y detección de dependencias. |

## 15. Referencias

1. Patterson, D. A., & Hennessy, J. L. (2016). *Computer Organization and Design: The Hardware/Software Interface*. Morgan Kaufmann.
2. Department of Computer Science, Florida State University. *Lecture 8: Pipelining Datapath and Control*.
3. Department of Computer Science, Florida State University. *Lecture 9: Pipelining Datapath and Control*.
4. MIPS Technologies. *MIPS® Architecture for Programmers Volume II-A: The MIPS32® Instruction Set Manual, Revision 6.06*.  
  https://s3-eu-west-1.amazonaws.com/downloads-mips/documents/MD00086-2B-MIPS32BIS-AFP-6.06.pdf
