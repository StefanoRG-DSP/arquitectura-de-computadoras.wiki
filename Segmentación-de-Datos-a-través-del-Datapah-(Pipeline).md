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

| Instrucción | CC1 | CC2 | CC3 | CC4 | CC5 | CC6 | CC7 | CC8 | CC9 |
|---|---|---|---|---|---|---|---|---|---|
| `lw $10,20($1)` | IF | ID | EX | MEM | WB |  |  |  |  |
| `sub $11,$2,$3` |  | IF | ID | EX | MEM | WB |  |  |  |
| `add $12,$3,$4` |  |  | IF | ID | EX | MEM | WB |  |  |
| `lw $13,24($1)` |  |  |  | IF | ID | EX | MEM | WB |  |
| `add $14,$5,$6` |  |  |  |  | IF | ID | EX | MEM | WB |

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

### 10.1. **A nivel de compilador**: reordenamiento de instrucciones para reducir dependencias inmediatas.

Ejemplo

#### a. Código en alto nivel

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

#### b. Asignación de registros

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

### c. Desensamblaje MIPS sin resolver las dependencias

Consideremos un procesador MIPS con un pipeline clásico de cinco etapas:

1. **IF (Instruction Fetch):** búsqueda de la instrucción.
2. **ID (Instruction Decode):** decodificación y lectura de registros.
3. **EX (Execute):** ejecución de la operación.
4. **MEM (Memory Access):** acceso a memoria.
5. **WB (Write Back):** escritura del resultado en el banco de registros.

Inicialmente, supondremos que el procesador **no cuenta con forwarding**. Además, asumiremos que los registros pueden escribirse en WB y leerse en ID durante el mismo ciclo, siempre que la escritura ocurra antes de la lectura.

Una traducción directa a ensamblador MIPS podría ser:

```mips
lw   $t0, 0($a0)      # x = A[0]
add  $t2, $t0, $a3    # z = x + d
sub  $t1, $a1, $a2    # y = b - c
add  $v0, $t2, $t1    # v0 = z + y
add  $v0, $v0, $t4    # v0 = z + y + e
jr   $ra              # retornar
```

Este código presenta varios **riesgos de datos de tipo RAW (Read After Write)**, porque algunas instrucciones necesitan utilizar resultados de instrucciones anteriores que todavía no han llegado a la etapa WB.

Por ejemplo, la primera instrucción `add` necesita el registro `$t0`, cuyo valor es producido por la instrucción `lw`.

### d. Visualización del problema

Consideremos solamente las dos primeras instrucciones:

```mips
lw   $t0, 0($a0)
add  $t2, $t0, $a3
```

Su ejecución en el pipeline sería:

| Instrucción | CC1 | CC2 | CC3 | CC4 | CC5 | CC6 |
|-------------|-----|-----|-----|-----|-----|-----|
| lw          | IF  | ID  | EX  | MEM | WB  |     |
| add         |     | IF  | ID  | EX  | MEM | WB  |

La instrucción `add` intenta leer `$t0` en el ciclo 3 (ID), pero `lw` recién escribe ese registro en el ciclo 5 (WB).

Por lo tanto, existe un riesgo RAW: `add` podría utilizar un valor anterior de `$t0` si el procesador no dispone de mecanismos que resuelvan automáticamente esta dependencia.

Para evitarlo mediante instrucciones `nop`, debemos retrasar la etapa ID de `add` hasta que el dato esté disponible.

### e. Solución A: resolver sin reorganizar instrucciones

Una primera alternativa consiste en insertar instrucciones `nop` (No Operation) para retrasar la ejecución de aquellas instrucciones que dependen de resultados anteriores.

El código corregido sería:

```mips
lw   $t0, 0($a0)      # x = A[0]
nop
nop
add  $t2, $t0, $a3    # z = x + d
sub  $t1, $a1, $a2    # y = b - c
nop
nop
add  $v0, $t2, $t1    # v0 = z + y
nop
nop
add  $v0, $v0, $t4    # v0 = z + y + e
jr   $ra              # retornar
```

En esta versión se insertaron **seis instrucciones `nop`** para resolver las dependencias RAW.

Para entender por qué se necesitan dos `nop` después de `lw`, observemos las primeras instrucciones del pipeline:

| Instrucción | CC1 | CC2 | CC3 | CC4 | CC5 | CC6 | CC7 | CC8 |
|-------------|-----|-----|-----|-----|-----|-----|-----|-----|
| lw          | IF  | ID  | EX  | MEM | WB  |     |     |     |
| nop         |     | IF  | ID  | EX  | MEM | WB  |     |     |
| nop         |     |     | IF  | ID  | EX  | MEM | WB  |     |
| add         |     |     |     | IF  | ID  | EX  | MEM | WB  |

Ahora `add` llega a la etapa ID en el ciclo 5, precisamente cuando `lw` escribe el valor de `$t0` en WB.

Los otros cuatro `nop` permiten resolver las dependencias posteriores:

- La instrucción `add $v0, $t2, $t1` debe esperar hasta que estén disponibles los valores de `$t2` y `$t1`.
- La última instrucción `add $v0, $v0, $t4` debe esperar hasta que la instrucción anterior escriba el nuevo valor de `$v0`.

Esta solución elimina los riesgos RAW mediante esperas explícitas, aunque incrementa el número de ciclos necesarios para ejecutar el programa.

### f. Solución B: resolver reorganizando instrucciones

Una solución más eficiente consiste en reorganizar las instrucciones independientes para ocupar parte de los ciclos que, de otra manera, corresponderían a instrucciones `nop`.

Por ejemplo:

```mips
sub  $t1, $a1, $a2    # y = b - c
```

Esta instrucción no depende del valor producido por `lw`. Por lo tanto, podemos ejecutarla inmediatamente después de la carga sin modificar el resultado del programa.

El código reorganizado sería:

```mips
lw   $t0, 0($a0)      # x = A[0]
sub  $t1, $a1, $a2    # y = b - c
nop
add  $t2, $t0, $a3    # z = x + d
nop
nop
add  $v0, $t2, $t1    # v0 = z + y
nop
nop
add  $v0, $v0, $t4    # v0 = z + y + e
jr   $ra              # retornar
```

Visualicemos las primeras instrucciones:

| Instrucción | CC1 | CC2 | CC3 | CC4 | CC5 | CC6 | CC7 | CC8 |
|-------------|-----|-----|-----|-----|-----|-----|-----|-----|
| lw          | IF  | ID  | EX  | MEM | WB  |     |     |     |
| sub         |     | IF  | ID  | EX  | MEM | WB  |     |     |
| nop         |     |     | IF  | ID  | EX  | MEM | WB  |     |
| add         |     |     |     | IF  | ID  | EX  | MEM | WB  |

La instrucción `sub` permite aprovechar uno de los ciclos de espera entre `lw` y `add`.

Sin embargo, todavía se necesita un `nop`, porque `add` debe esperar hasta el ciclo 5 para leer el valor actualizado de `$t0`.

De este modo, se reduce la cantidad total de instrucciones `nop` de seis a cinco.

Esta reorganización aprovecha una instrucción independiente para realizar una operación útil mientras se espera que el resultado de `lw` esté disponible.

Es importante señalar que **reorganizar instrucciones no significa ejecutarlas arbitrariamente**. El compilador debe preservar las dependencias de datos y garantizar que el resultado final del programa no cambie.

### g. Comparación de las soluciones

| Versión | NOP insertados | ¿Resuelve los riesgos RAW? |
|---------|----------------|----------------------------|
| Sin resolver | 0 | No |
| Solución A: sin reorganizar | 6 | Sí |
| Solución B: reorganizando | 5 | Sí |

La principal ventaja del reordenamiento es que el compilador puede aprovechar ciclos que inicialmente se perderían esperando resultados.

Sin embargo, no siempre es posible eliminar todas las instrucciones `nop`, porque pueden no existir suficientes instrucciones independientes para ocupar los ciclos de espera.


---
### 10.2. **A nivel de procesador**: mecanismos de hardware como *forwarding* y *stalling*.

#### 10.2.1 Forwarding

El *forwarding* consiste en detectar dependencias entre instrucciones consecutivas y crear rutas alternativas para reenviar el resultado directamente desde una etapa avanzada del pipeline hacia una etapa anterior que lo necesita.

<img width="2308" height="500" alt="image" src="https://github.com/user-attachments/assets/7c808544-96dc-45e2-a54a-684c529626c9" />


La idea clave es que no siempre es necesario esperar hasta la etapa WB. Si el resultado ya fue calculado por la ALU, puede reenviarse directamente a una instrucción posterior.

### Ejemplo:

Consideremos el siguiente código MIPS:

```mips
sub $2, $1, $3
and $12, $2, $5
or  $13, $6, $2
add $14, $2, $2
sw  $15, 100($2)
```

La primera instrucción calcula un resultado y lo almacena en el registro `$2`. Las cuatro instrucciones siguientes utilizan ese mismo registro, por lo que existen dependencias de datos de tipo **RAW (Read After Write)**.

Supondremos un pipeline MIPS de cinco etapas (IF, ID, EX, MEM y WB), con **forwarding desde EX/MEM y MEM/WB hacia EX**. Además, la escritura en WB ocurre antes de la lectura en ID cuando ambas coinciden en el mismo ciclo.

#### a. Identificación de dependencias

| Instrucción | Dependencia | Registro |
|-------------|-------------|----------|
| `sub $2, $1, $3` | Produce el resultado | `$2` |
| `and $12, $2, $5` | Depende de `sub` | `$2` |
| `or $13, $6, $2` | Depende de `sub` | `$2` |
| `add $14, $2, $2` | Depende de `sub` | `$2` |
| `sw $15, 100($2)` | Depende de `sub` | `$2` |

Todas las dependencias se originan porque `sub` modifica `$2`, cuyo valor es utilizado posteriormente.

#### b. Ejecución del pipeline con forwarding

| Instrucción | CC1 | CC2 | CC3 | CC4 | CC5 | CC6 | CC7 | CC8 |
|-------------|-----|-----|-----|-----|-----|-----|-----|-----|
| sub         | IF  | ID  | EX  | MEM | WB  |     |     |     |
| and         |     | IF  | ID  | EX  | MEM | WB  |     |     |
| or          |     |     | IF  | ID  | EX  | MEM | WB  |     |
| add         |     |     |     | IF  | ID  | EX  | MEM | WB  |
| sw          |     |     |     |     | IF  | ID  | EX  | MEM |

Observemos cómo se resuelven las dependencias:

**Dependencia 1: `sub` → `and`**

- `sub` calcula el resultado en EX durante el ciclo 3.
- `and` necesita ese resultado en EX durante el ciclo 4.
- El valor se transmite mediante **forwarding desde EX/MEM hacia EX**.
- No es necesario insertar un `nop`.

**Dependencia 2: `sub` → `or`**

- `or` lee inicialmente los registros durante ID en el ciclo 4.
- En ese momento, el nuevo valor de `$2` todavía no está escrito en el banco de registros.
- Sin embargo, `or` necesita utilizarlo en EX durante el ciclo 5.
- El valor se transmite mediante **forwarding desde MEM/WB hacia EX**.
- Tampoco se necesita un `nop`.

**Dependencia 3: `sub` → `add`**

- `sub` escribe el resultado en `$2` durante WB en el ciclo 5.
- `add` lee los registros durante ID en ese mismo ciclo.
- Como suponemos que WB escribe antes de que ID lea, `add` obtiene directamente el valor actualizado de `$2`.
- No se necesita forwarding adicional ni insertar un `nop`.

**Dependencia 4: `sub` → `sw`**

- La instrucción `sw` utiliza `$2` como registro base para calcular la dirección de memoria.
- `sw` lee `$2` durante ID en el ciclo 6.
- El resultado de `sub` ya fue escrito en WB durante el ciclo 5.
- Por lo tanto, `sw` obtiene el valor actualizado directamente del banco de registros.
- No se necesita forwarding adicional ni insertar un `nop`.

#### c. Código final

Gracias al forwarding y a la disponibilidad oportuna de los resultados en el banco de registros, el código puede ejecutarse sin insertar instrucciones `nop`:

```mips
sub $2, $1, $3
and $12, $2, $5
or  $13, $6, $2
add $14, $2, $2
sw  $15, 100($2)
```

En este ejemplo, el pipeline ejecuta las cinco instrucciones sin introducir ciclos de espera. La última instrucción, `sw`, completa su operación en MEM durante el ciclo 8, ya que no necesita la etapa WB.

Esto demuestra que **la existencia de una dependencia RAW no implica necesariamente que deban insertarse instrucciones `nop`**. Lo importante es determinar en qué ciclo se produce el resultado y en qué ciclo lo necesita la instrucción dependiente.

En esta secuencia, varias instrucciones dependen del valor producido en `$2`. Con *forwarding*, el procesador puede reducir esperas al reenviar el resultado desde registros intermedios como `EX/MEM` o `MEM/WB` hacia la entrada de la ALU.

#### 10.2.2 Stalling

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

Un *stall* o burbuja no siempre es un `nop` escrito en el código. Si el compilador o el programador inserta una espera explícita, esta suele aparecer como una instrucción `nop`. En cambio, si el procesador detecta el riesgo automáticamente, puede insertar una burbuja interna en el pipeline sin que exista un `nop` visible en el programa. En ambos casos, el efecto es similar: se pierde un ciclo en el que no se realiza trabajo útil.

## 11. Riesgos de control

Los **riesgos de control** (*control hazards*) ocurren cuando el flujo de ejecución del programa depende del resultado de una instrucción de salto, especialmente de una instrucción de salto condicional.

En un procesador segmentado, el problema aparece porque el procesador continúa trayendo instrucciones al pipeline antes de saber con certeza cuál será la siguiente instrucción correcta.

Por ejemplo, en una ejecución secuencial normal, después de una instrucción ubicada en la dirección `40`, el procesador continuaría con la instrucción ubicada en la dirección `44`. Sin embargo, si la instrucción en la dirección `40` es un salto condicional, el siguiente valor del PC podría ser `44` o una dirección completamente distinta.

Considere el siguiente ejemplo:

```asm
40  beq $1, $3, 28
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
72  lw  $4, 50($7)
```

La instrucción:

```asm
beq $1, $3, 28
```

compara los registros `$1` y `$3`. Si ambos registros son iguales, el salto se toma y el programa continúa en la dirección objetivo. En este caso, la dirección objetivo es `72`.

Si el salto **no se toma**, el programa continúa normalmente con las instrucciones siguientes:

```asm
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
```

Si el salto **sí se toma**, esas instrucciones no deberían ejecutarse y el programa debería continuar en:

```asm
72  lw $4, 50($7)
```

El problema es que, mientras el procesador evalúa si `$1 == $3`, el pipeline puede haber empezado a cargar instrucciones posteriores, como `and`, `or` y `add`. Si luego se descubre que el salto debía tomarse, esas instrucciones fueron cargadas incorrectamente y deben eliminarse del pipeline.

A este proceso de eliminación de instrucciones incorrectas se le suele llamar **flush** o vaciado del pipeline.

---

### Caso 1: esperar hasta resolver el salto

Una solución sencilla consiste en detener el pipeline hasta saber si el salto se toma o no. Esta estrategia evita ejecutar instrucciones incorrectas, pero desperdicia ciclos.

Por ejemplo:

```asm
40  beq $1, $3, 28
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
72  lw  $4, 50($7)
```

Si el procesador espera hasta resolver el `beq`, el pipeline podría comportarse así:

| Instrucción | Ciclo 1 | Ciclo 2 | Ciclo 3 | Ciclo 4 | Ciclo 5 |
|---|---|---|---|---|---|
| `beq $1,$3,28` | IF | ID | EX | MEM | WB |
| `and $12,$2,$5` |  |  |  |  | IF |
| `or $13,$6,$2` |  |  |  |  |  |
| `add $14,$2,$2` |  |  |  |  |  |
| `lw $4,50($7)` |  |  |  |  |  |

En este caso, el procesador no trae nuevas instrucciones hasta conocer el resultado del salto. La ventaja es que no se cargan instrucciones incorrectas. La desventaja es que el pipeline queda parcialmente vacío durante varios ciclos.

Esta solución es correcta, pero poco eficiente.

---

### Caso 2: predecir que el salto no se toma

Otra alternativa es asumir que el salto **no será tomado**. Entonces, después del `beq`, el procesador continúa trayendo las instrucciones secuenciales:

```asm
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
```

El pipeline podría avanzar así:

| Instrucción | Ciclo 1 | Ciclo 2 | Ciclo 3 | Ciclo 4 | Ciclo 5 | Ciclo 6 | Ciclo 7 | Ciclo 8 |
|---|---|---|---|---|---|---|---|---|
| `beq $1,$3,28` | IF | ID | EX | MEM | WB |  |  |  |
| `and $12,$2,$5` |  | IF | ID | EX | MEM | WB |  |  |
| `or $13,$6,$2` |  |  | IF | ID | EX | MEM | WB |  |
| `add $14,$2,$2` |  |  |  | IF | ID | EX | MEM | WB |

Si el salto efectivamente **no se toma**, la predicción fue correcta. En ese caso, el procesador aprovechó los ciclos y no perdió rendimiento.

Sin embargo, si el salto **sí se toma**, entonces las instrucciones `and`, `or` y `add` no debían ejecutarse. Por tanto, deben descartarse del pipeline.

En ese caso, el procesador debe corregir el PC y cargar la instrucción correcta:

```asm
72  lw $4, 50($7)
```

La penalidad aparece porque se invirtieron ciclos en traer y decodificar instrucciones que finalmente no eran válidas.

Una forma de representar el error de predicción sería la siguiente:

| Instrucción | Ciclo 1 | Ciclo 2 | Ciclo 3 | Ciclo 4 | Ciclo 5 | Ciclo 6 | Ciclo 7 | Ciclo 8 |
|---|---|---|---|---|---|---|---|---|
| `beq $1,$3,28` | IF | ID | EX | MEM | WB |  |  |  |
| `and $12,$2,$5` |  | IF | ID | flush |  |  |  |  |
| `or $13,$6,$2` |  |  | IF | flush |  |  |  |  |
| `add $14,$2,$2` |  |  |  | flush |  |  |  |  |
| `lw $4,50($7)` |  |  |  |  | IF | ID | EX | MEM |

En esta tabla, el procesador predijo inicialmente que el salto no se tomaría y comenzó a traer las instrucciones ubicadas en las direcciones `44`, `48` y `52`. Cuando se confirma que el salto sí debía tomarse, esas instrucciones se eliminan y se empieza a cargar la instrucción correcta ubicada en la dirección `72`.

---

### Caso 3: predecir que el salto se toma

También se puede asumir que el salto **sí será tomado**. En ese caso, el procesador intenta continuar desde la dirección objetivo del salto.

Para el ejemplo:

```asm
40  beq $1, $3, 28
```

si el salto se toma, el procesador debería continuar en:

```asm
72  lw $4, 50($7)
```

Si la predicción fue correcta, se evita cargar instrucciones secuenciales innecesarias como:

```asm
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
```

El comportamiento ideal, asumiendo que se conoce rápidamente la dirección objetivo, podría representarse así:

| Instrucción | Ciclo 1 | Ciclo 2 | Ciclo 3 | Ciclo 4 | Ciclo 5 | Ciclo 6 | Ciclo 7 | Ciclo 8 |
|---|---|---|---|---|---|---|---|---|
| `beq $1,$3,28` | IF | ID | EX | MEM | WB |  |  |  |
| `lw $4,50($7)` |  | IF | ID | EX | MEM | WB |  |  |

Sin embargo, si la predicción fue incorrecta y el salto no debía tomarse, entonces el procesador tendrá que descartar las instrucciones traídas desde la dirección objetivo y regresar al flujo secuencial.

En ese caso, la ejecución correcta debería continuar con:

```asm
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
```

---

### Comparación entre salto tomado y no tomado

Para una instrucción condicional como:

```asm
beq $1, $3, 28
```

hay dos posibilidades:

| Situación | Condición | Siguiente instrucción correcta |
|---|---|---|
| Salto no tomado | `$1 != $3` | Dirección `44` |
| Salto tomado | `$1 == $3` | Dirección `72` |

Por tanto, el riesgo de control aparece porque el procesador debe decidir qué valor tendrá el PC antes de conocer completamente el resultado de la comparación.

---

### Penalidad por predicción incorrecta

Cuando el procesador predice incorrectamente el resultado de un salto, ocurre una penalidad. Esta penalidad corresponde a los ciclos perdidos por haber cargado instrucciones que no pertenecen al camino correcto de ejecución.

Por ejemplo, si el procesador predice que el salto no se toma, puede cargar:

```asm
44  and $12, $2, $5
48  or  $13, $6, $2
52  add $14, $2, $2
```

Pero si luego se confirma que el salto sí debía tomarse, esas instrucciones deben eliminarse y reemplazarse por:

```asm
72  lw $4, 50($7)
```

Mientras más profundo sea el pipeline, mayor puede ser la penalidad de una predicción incorrecta, porque habrá más instrucciones parcialmente ejecutadas que deberán descartarse.

---

### Estrategias para reducir riesgos de control

Existen varias estrategias para reducir el impacto de los riesgos de control:

1. **Detener el pipeline hasta resolver el salto**

   Es la estrategia más simple. El procesador espera hasta saber si el salto se toma o no. Evita errores, pero desperdicia ciclos.

2. **Predicción estática de saltos**

   El procesador usa una regla fija. Por ejemplo:

   - asumir siempre que el salto no se toma;
   - asumir siempre que el salto se toma;
   - asumir que los saltos hacia atrás se toman, como ocurre frecuentemente en bucles.

3. **Predicción dinámica de saltos**

   El procesador usa información del comportamiento pasado de los saltos. Si un salto se tomó muchas veces antes, puede predecirse que volverá a tomarse.

4. **Flush del pipeline**

   Si se detecta que la predicción fue incorrecta, las instrucciones cargadas erróneamente se eliminan del pipeline.

5. **Branch target buffer**

   Algunos procesadores almacenan direcciones objetivo de saltos recientes para conocer rápidamente hacia dónde continuar si se predice que el salto será tomado.

---

### Ejemplo con un bucle

Los riesgos de control son especialmente importantes en bucles. Considere:

```asm
loop:
    add $2, $2, $3
    sub $4, $4, $5
    bne $4, $0, loop
```

La instrucción:

```asm
bne $4, $0, loop
```

salta nuevamente a `loop` si `$4` es distinto de cero.

En un bucle, lo más frecuente es que el salto se tome muchas veces y solo deje de tomarse al final. Por eso, en este tipo de casos, predecir que el salto será tomado suele ser una buena estrategia.

Por ejemplo, si el bucle se ejecuta 100 veces, el salto podría tomarse 99 veces y no tomarse solo una vez. Una predicción que asuma “tomado” acertaría la mayoría de las veces.

Una representación simplificada sería:

| Iteración | Resultado del `bne` | Predicción “tomado” | ¿Predicción correcta? |
|---:|---|---|---|
| 1 | Tomado | Tomado | Sí |
| 2 | Tomado | Tomado | Sí |
| ... | ... | ... | ... |
| 99 | Tomado | Tomado | Sí |
| 100 | No tomado | Tomado | No |

Esto muestra por qué muchos procesadores favorecen mecanismos de predicción dinámica: el comportamiento histórico de un salto puede ser útil para anticipar su resultado futuro.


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

## Ejercicio: Tiempo de ejecución con y sin pipeline


Se tiene el siguiente fragmento de código en ensamblador MIPS:

```asm
	addi $2, $0, 1      # $2 = 1
	addi $3, $0, 3      # $3 = 3

	add $1, $1, $2      # $1 = $1 + 1
	addi $2, $2, 1      # $2 = 2

	add $1, $1, $2      # $1 = $1 + 2
	addi $2, $2, 1      # $2 = 3

done:
	sb $2, 0($8)        # guarda 3
	sb $3, 4($8)        # guarda 3
	sb $0, 8($8)        # guarda 0
```

El objetivo es calcular el tiempo total de ejecución considerando tres escenarios:

a) Ejecución sin pipeline.
b) Ejecución con pipeline sin forwarding, pero permitiendo stalling.
c) Ejecución con pipeline con forwarding, pero permitiendo stalling cuando sea necesario.

## Referencias

1. Patterson, D. A., & Hennessy, J. L. (2016). *Computer Organization and Design: The Hardware/Software Interface*. Morgan Kaufmann.
2. MIPS Technologies. *MIPS® Architecture for Programmers Volume II-A: The MIPS32® Instruction Set Manual, Revision 6.06*.  
  https://s3-eu-west-1.amazonaws.com/downloads-mips/documents/MD00086-2B-MIPS32BIS-AFP-6.06.pdf
