# Arquitectura de procesadores: tecnologías de paralelismo

## Introducción

El paralelismo en arquitectura de procesadores consiste en ejecutar o solapar múltiples operaciones con el objetivo de mejorar el rendimiento. Este paralelismo puede aparecer en distintos niveles: desde el procesamiento de varios bits en una misma operación hasta la ejecución de múltiples hilos en distintos núcleos.

## 1. Paralelismo a nivel de bit

### Definición
El paralelismo a nivel de bit consiste en procesar varios bits de información en una sola operación de hardware.

### Idea principal
A mayor ancho de palabra del procesador, mayor cantidad de información puede procesarse por instrucción.

### Ejemplo
Una arquitectura de 64 bits puede operar naturalmente con datos de hasta 64 bits en una instrucción básica.

### Limitaciones
Actualmente, el valor típico máximo en arquitecturas de propósito general es 64 bits, aunque existen extensiones vectoriales que permiten operar sobre registros más anchos.

## 2. Paralelismo a nivel de instrucción mediante pipeline

### Definición
El pipeline divide la ejecución de una instrucción en varias etapas, permitiendo que distintas instrucciones estén en diferentes fases al mismo tiempo.

### Idea principal
No se reduce necesariamente el tiempo de ejecución de una instrucción individual, pero sí se aumenta el throughput de instrucciones.

### Etapas típicas
- Búsqueda de instrucción (Instruction Fetch - IF)
- Decodificación (Decode - DE)
- Ejecución (EXE o ALU)
- Acceso a memoria (MEM)
- Escritura de resultados (Write Back - WB)

### Problemas
- Dependencias de datos
- Riesgos estructurales
- Riesgos de control

[Segmentación de Datos a través del Datapath](https://github.com/Stefano1511/arquitectura-de-computadoras/wiki/Segmentaci%C3%B3n-de-Datos-a-trav%C3%A9s-del-Datapah-(Pipeline))

## 3. Paralelismo por múltiples unidades funcionales

El **paralelismo por múltiples unidades funcionales** ocurre cuando un procesador dispone de varias unidades internas de ejecución. Esto permite que instrucciones independientes puedan ejecutarse de forma simultánea o solapada, siempre que usen recursos distintos.

Por ejemplo, un procesador moderno puede contar con:

- ALU entera
- unidad de multiplicación/división
- unidad de carga y almacenamiento
- unidad de punto flotante
- unidad de saltos
- unidad SIMD o vectorial

La idea principal es que no todas las instrucciones usan el mismo hardware. Por ello, si dos instrucciones no dependen entre sí y requieren unidades distintas, el procesador puede aprovechar mejor sus recursos internos.

### Ejemplo en x86

```asm
add  eax, ebx        ; usa una ALU entera
mov  ecx, [rsi]      ; usa una unidad de carga desde memoria
imul edx, edi        ; usa una unidad de multiplicación
```

Cada instrucción usa una unidad funcional diferente:

| Instrucción | Unidad funcional usada |
|---|---|
| `add eax, ebx` | ALU entera |
| `mov ecx, [rsi]` | Unidad de carga / memoria |
| `imul edx, edi` | Unidad de multiplicación |

Si estas instrucciones son independientes, el procesador puede solapar su ejecución o incluso iniciar más de una operación en el mismo ciclo, dependiendo de su arquitectura interna.

### Relación con SIMD

La unidad SIMD o vectorial también puede considerarse una unidad funcional especializada. Sin embargo, SIMD representa un caso particular de paralelismo a nivel de datos, por lo que se explica con mayor detalle en una página separada.

Para una explicación más detallada, revisar la página dedicada a [SIMD](https://github.com/Stefano1511/arquitectura-de-computadoras/wiki/SIMD-(Single-Instruction-Multiple-Data)).


### Limitaciones
Este tipo de paralelismo depende del ILP disponible en el programa y de las dependencias entre instrucciones.

## 4. Paralelismo por procesos o Thread Level Parallelism

### Definición

El *Thread Level Parallelism* consiste en ejecutar varios flujos de ejecución, como procesos o hilos, de forma concurrente o paralela.

### Procesos vs hilos

Un proceso posee su propio espacio de memoria. Un hilo, en cambio, comparte memoria con otros hilos del mismo proceso.

### Idea principal

El programa se divide en tareas que pueden ejecutarse de manera independiente o parcialmente independiente.

### Ejemplo

Una suma de arreglo puede dividirse entre varios hilos:

- Hilo 1: suma la primera mitad del arreglo.
- Hilo 2: suma la segunda mitad del arreglo.
- El programa principal combina los resultados parciales.

### Ventajas

- Mayor aprovechamiento de procesadores multinúcleo.
- Mejor throughput.
- Posibilidad de ocultar latencias largas.

### Desventajas

- Overhead de creación y gestión de hilos.
- Necesidad de sincronización.
- Condiciones de carrera.
- Contención por recursos compartidos.

### Relación con la programación usando hilos

El *Thread Level Parallelism* puede implementarse mediante hilos creados por el programa. En C++, esto puede realizarse usando `std::thread`, que permite ejecutar funciones en paralelo dentro del mismo proceso.

Para revisar ejemplos prácticos con creación de hilos, uso de `join`, medición de tiempo, tareas CPU-bound y tareas memory-bound, revisar: [Hilos en C++ para paralelismo](https://github.com/Stefano1511/arquitectura-de-computadoras/wiki/Hilos-en-Cpp-y-paralelismo-a-nivel-de-tareas).

### Relación con arquitecturas multicore

El *Thread Level Parallelism* se vuelve especialmente importante en arquitecturas multicore. En un procesador con varios núcleos, el sistema operativo puede planificar distintos hilos en distintos núcleos físicos.

Por ejemplo, si un programa crea cuatro hilos y la computadora tiene cuatro núcleos disponibles, cada hilo podría ejecutarse simultáneamente en un núcleo diferente. En ese caso, el programa no solo es concurrente, sino también paralelo.

Sin embargo, crear varios hilos no garantiza automáticamente una mejora de rendimiento. El speedup depende de factores como:

- La cantidad de trabajo realmente paralelizable.
- El overhead de creación y gestión de hilos.
- La sincronización entre tareas.
- La contención por memoria compartida.
- La cantidad de núcleos físicos disponibles.
- La jerarquía de memoria y la [coherencia de caché](https://github.com/Stefano1511/arquitectura-de-computadoras/wiki/Coherencia-de-Cache).


# Métricas para evaluar el nivel de paralelismo

## Ley de Amdahl

## Ley de Gustafson (Gustafson-Barsis)

- Nace como respuesta a la Ley de Amdahl.
- Su definición no está basada en el tiempo de ejecución fijo, sino en cuánto trabajo puede crecer cuando se dispone de más procesadores.
- Esta ley postula que, a medida que aumentamos el tamaño total del problema a resolver, se puede aprovechar de manera efectiva la computación paralela.
- Es útil cuando el tamaño del problema escala con el número de procesadores.

<img width="1177" height="226" alt="image" src="https://github.com/user-attachments/assets/c6eb16cd-8c3a-48e3-90b4-59f038182eb7" />

Figura: (Izquierda) Representación gráfica de la postulación de la Ley de Amdahl. (Derecha) Escalamiento siguiendo la Ley de Gustafson basado en la idea de E. Barsis at Sandia [1].

Definimos:

```text
P = número de procesadores
s = fracción serial
p = fracción paralelizable
s + p = 1
S_G = speedup escalado según Gustafson
E = eficiencia
```

El speedup escalado se define como:

```text
S_G = (Tiempo que tomaría ejecutar el trabajo escalado en un procesador) / (Tiempo que toma ejecutar el trabajo escalado en P procesadores)
```

Si la parte serial no escala, pero la parte paralelizable sí crece con el número de procesadores, entonces:

```text
S_G = (s + Pp) / (s + p)
```

Como:

```text
s + p = 1
```

Entonces:

```text
S_G = s + Pp
```

También puede escribirse como:

```text
S_G = P + (1 - P)s
```

### Ejemplo

Supongamos que un programa tiene:

```text
s = 0.10
p = 0.90
P = 8 procesadores
```

Aplicando la Ley de Gustafson:

```text
S_G = s + Pp
S_G = 0.10 + 8(0.90)
S_G = 0.10 + 7.20
S_G = 7.30
```

También usando la forma equivalente:

```text
S_G = P + (1 - P)s
S_G = 8 + (1 - 8)(0.10)
S_G = 8 - 0.70
S_G = 7.30
```

Por tanto, el speedup escalado es:

```text
S_G = 7.30
```

Esto significa que, bajo el enfoque de Gustafson, si el problema crece junto con el número de procesadores, el programa puede alcanzar un rendimiento cercano al ideal. Para 8 procesadores, el speedup ideal sería 8, pero en este caso se obtiene 7.30 debido a que todavía existe una parte serial del 10%.

La eficiencia sería:

```text
E = S_G / P
E = 7.30 / 8
E = 0.9125
E = 91.25%
```

## Ley de Karp-Flatt

- Es una métrica alternativa para medir el rendimiento de un algoritmo paralelo propuesta por Alan H. Karp y Horace P. Flatt.
- Se introduce el concepto de “fracción serial determinada”, el cual es una medida de la fracción efectiva de la ejecución de un programa paralelo que se comporta como secuencial.
- Por tanto, no calcula propiamente un nuevo speedup, sino que ayuda a interpretar qué tan eficiente está siendo el paralelismo en un programa.
- La diferencia con la Ley de Amdahl es que Karp-Flatt reconoce que la fracción paralelizable no está libre de ser afectada por carga de trabajo, sincronización, comunicación, balance de carga y arquitectura del sistema.

Definimos:

```text
P = número de procesadores
T1 = tiempo de ejecución usando un procesador
TP = tiempo de ejecución usando P procesadores
S = speedup medido
f' = fracción serial efectiva
```

El speedup medido se define como:

```text
S = T1 / TP
```

Idealmente:

```text
S = P
```

En la práctica, sea `f'` la fracción serial efectiva:

```text
TP = f'T1 + (1 - f')T1 / P
```

Entonces, de forma equivalente:

```text
S = 1 / (f' + (1 - f') / P)
```

Despejando la fracción serial efectiva:

```text
f' = (1 / S - 1 / P) / (1 - 1 / P)
```

A diferencia de las leyes anteriores, esta métrica busca estimar la fracción serial efectiva, la cual incluye overhead, sincronización, comunicación, desbalance de carga, contención de memoria, entre otros factores.

### Ejemplo

Supongamos que un programa se ejecuta con los siguientes tiempos:

```text
T1 = 100 s
TP = 20 s
P = 8 procesadores
```

Primero calculamos el speedup medido:

```text
S = T1 / TP
S = 100 / 20
S = 5
```

El speedup ideal con 8 procesadores sería:

```text
S ideal = 8
```

Sin embargo, el speedup real es solo 5. Ahora calculamos la fracción serial efectiva usando Karp-Flatt:

```text
f' = (1 / S - 1 / P) / (1 - 1 / P)
```

Reemplazando:

```text
f' = (1 / 5 - 1 / 8) / (1 - 1 / 8)
f' = (0.20 - 0.125) / 0.875
f' = 0.075 / 0.875
f' = 0.0857
```

Por tanto:

```text
f' ≈ 0.0857
f' ≈ 8.57%
```

Esto significa que, aunque el programa pueda parecer altamente paralelizable, en la ejecución real existe una fracción serial efectiva de aproximadamente 8.57%. Esta fracción no representa solamente código secuencial, sino también efectos prácticos como sincronización, comunicación, overhead, espera entre hilos o procesos, acceso a memoria y desbalance de carga.

Podemos verificar el resultado reconstruyendo el tiempo paralelo:

```text
TP = f'T1 + (1 - f')T1 / P
TP = (0.0857)(100) + (1 - 0.0857)(100) / 8
TP = 8.57 + 0.9143(12.5)
TP = 8.57 + 11.43
TP = 20 s
```

El resultado coincide con el tiempo medido, por lo que el cálculo es consistente.

## Isoeficiencia

- Esta métrica se usa para evaluar la escalabilidad de algoritmos paralelos.
- La idea central es analizar cuánto debe crecer el tamaño del problema cuando aumenta el número de procesadores, manteniendo constante la eficiencia.
- Busca responder la pregunta: ¿cuánto más necesito aumentar el tamaño del problema para mantener la misma eficiencia de un algoritmo paralelo?
- Es una métrica especialmente útil porque no evalúa solamente el speedup, sino la relación entre el crecimiento del problema, el número de procesadores y el overhead paralelo.
- En general, un algoritmo es más escalable si su función de isoeﬁciencia crece lentamente.
- Si la función de isoeﬁciencia crece linealmente con el número de procesadores, el algoritmo suele considerarse altamente escalable.
- Si crece de forma cuadrática, cúbica o exponencial, se necesitará aumentar demasiado el tamaño del problema para conservar la misma eficiencia.

Definimos:

```text
W = tamaño del problema o trabajo total del algoritmo secuencial
P = número de procesadores
T1 = tiempo de ejecución usando un procesador
TP = tiempo de ejecución usando P procesadores
S = speedup
E = eficiencia
To = overhead paralelo
```

El speedup se define como:

```text
S = T1 / TP
```

La eficiencia se define como:

```text
E = S / P
```

Como:

```text
S = T1 / TP
```

Entonces:

```text
E = T1 / (P TP)
```

Si tomamos el trabajo secuencial como:

```text
W = T1
```

Entonces:

```text
E = W / (P TP)
```

En un sistema paralelo real, el tiempo paralelo no solo contiene el trabajo útil dividido entre los procesadores. También contiene overhead.

Por ello, se define el overhead paralelo como:

```text
To = PTP - W
```

Donde:

```text
PTP = costo total paralelo
W = trabajo útil
To = trabajo adicional debido al paralelismo
```

Este overhead puede incluir:

```text
- comunicación
- sincronización
- espera entre procesadores
- desbalance de carga
- trabajo redundante
- planificación de hilos o procesos
- contención de memoria
```

A partir de:

```text
To = PTP - W
```

Despejamos:

```text
PTP = W + To
```

Reemplazando en la eficiencia:

```text
E = W / (PTP)
```

Se obtiene:

```text
E = W / (W + To)
```

Esta expresión muestra que la eficiencia depende de la relación entre el trabajo útil `W` y el overhead paralelo `To`.

Si se desea mantener una eficiencia constante, entonces:

```text
E = W / (W + To)
```

Despejando:

```text
E(W + To) = W
```

```text
EW + ETo = W
```

```text
ETo = W - EW
```

```text
ETo = W(1 - E)
```

```text
W = ETo / (1 - E)
```

Por tanto:

```text
W = KTo
```

Donde:

```text
K = E / (1 - E)
```

Como `E` es constante, `K` también es constante.

Por eso, para mantener una eficiencia constante, el tamaño del problema debe crecer proporcionalmente al overhead paralelo:

```text
W ∝ To
```

La función de isoeﬁciencia se obtiene expresando el tamaño del problema `W` como función del número de procesadores `P`:

```text
W = f(P)
```

Esta función indica cómo debe crecer el tamaño del problema cuando aumenta el número de procesadores para mantener la misma eficiencia.

### Interpretación

Si un algoritmo tiene overhead:

```text
To = P
```

Entonces la función de isoeﬁciencia será aproximadamente:

```text
W = O(P)
```

Esto indica buena escalabilidad, porque el problema solo debe crecer linealmente con el número de procesadores.

Si el overhead es:

```text
To = P^2
```

Entonces:

```text
W = O(P^2)
```

Esto indica menor escalabilidad, porque el problema debe crecer cuadráticamente para mantener la misma eficiencia.

Si el overhead es:

```text
To = 2^P
```

Entonces:

```text
W = O(2^P)
```

Esto indica mala escalabilidad, porque el tamaño del problema tendría que crecer exponencialmente para conservar la misma eficiencia.

### Ejemplo

Supongamos que un algoritmo paralelo tiene un overhead aproximado dado por:

```text
To = P^2
```

Además, queremos mantener una eficiencia constante de:

```text
E = 0.80
```

Primero calculamos:

```text
K = E / (1 - E)
K = 0.80 / (1 - 0.80)
K = 0.80 / 0.20
K = 4
```

Por tanto, para mantener eficiencia constante:

```text
W = KTo
W = 4To
```

Como:

```text
To = P^2
```

Entonces:

```text
W = 4P^2
```

Por tanto, la función de isoeﬁciencia es:

```text
W = O(P^2)
```

Ahora evaluemos algunos casos:

```text
Para P = 4:

To = P^2
To = 4^2
To = 16

W = 4To
W = 4(16)
W = 64
```

```text
Para P = 8:

To = P^2
To = 8^2
To = 64

W = 4To
W = 4(64)
W = 256
```

```text
Para P = 16:

To = P^2
To = 16^2
To = 256

W = 4To
W = 4(256)
W = 1024
```

Esto significa que si duplicamos el número de procesadores, el tamaño del problema debe multiplicarse por 4 para mantener la misma eficiencia.

Verificamos con la fórmula:

```text
E = W / (W + To)
```

Para `P = 8`:

```text
To = 64
W = 256

E = W / (W + To)
E = 256 / (256 + 64)
E = 256 / 320
E = 0.80
```

Por tanto, el tamaño del problema `W = 256` mantiene una eficiencia de 80% cuando se usan 8 procesadores y el overhead es `To = P^2`.

### Comparación de escalabilidad

```text
To = P        -> W = O(P)        -> mejor escalabilidad
To = P log P  -> W = O(P log P)  -> buena escalabilidad
To = P^2      -> W = O(P^2)      -> escalabilidad moderada
To = P^3      -> W = O(P^3)      -> baja escalabilidad
To = 2^P      -> W = O(2^P)      -> mala escalabilidad
```

La isoeﬁciencia permite comparar algoritmos paralelos no solo por su speedup, sino por cuánto debe crecer el problema para que siga siendo eficiente usar más procesadores.

# Ejercicios sobre métricas para evaluar el paralelismo

### Ejercicio 1

Un programa tarda `100 s` en ejecutarse secuencialmente. Se sabe que el `20%` del programa es estrictamente serial y el `80%` puede paralelizarse.

Calcular el speedup esperado y la eficiencia al usar:

- `4` procesadores
- `8` procesadores
- `16` procesadores

Indicar en qué punto el aumento de procesadores deja de producir una mejora significativa.

### Ejercicio 2

Un algoritmo tiene una fracción serial de `12%`. Se desea saber si vale la pena pasar de `8` a `32` procesadores para ejecutar exactamente el mismo problema.

Calcular:

- El speedup esperado con `8` procesadores.
- El speedup esperado con `32` procesadores.
- La mejora relativa al pasar de `8` a `32` procesadores.
- Si el cambio se justifica desde el punto de vista del rendimiento.

### Ejercicio 3

Una simulación científica tiene una fracción serial de `5%`. El tamaño del problema aumenta proporcionalmente al número de procesadores disponibles.

Calcular el speedup escalado y la eficiencia para:

- `P = 8`
- `P = 16`
- `P = 32`

Explicar por qué esta métrica es más apropiada que Amdahl para este caso.

### Ejercicio 4

Un programa de procesamiento de imágenes mantiene fija su etapa de lectura de datos, pero aumenta la cantidad de imágenes procesadas cuando hay más núcleos disponibles. La fracción serial es de `10%`.

Calcular el speedup escalado para `12` procesadores.

Indicar si el programa aprovecha adecuadamente el aumento del tamaño del problema.

### Ejercicio 5

Un programa tarda `80 s` usando un procesador y `14 s` usando `8` procesadores.

Calcular:

- El speedup medido.
- La fracción serial efectiva usando la métrica de Karp-Flatt.
- Si el resultado sugiere que existen overheads importantes de paralelización.

### Ejercicio 6

Un programa tarda `200 s` con un procesador. Al ejecutarlo con diferentes cantidades de procesadores se obtienen los siguientes tiempos:

| Procesadores | Tiempo paralelo |
|---:|---:|
| 4 | 60 s |
| 8 | 35 s |
| 16 | 25 s |

Calcular la fracción serial efectiva para cada caso usando Karp-Flatt.

Determinar si el paralelismo mejora o empeora al aumentar la cantidad de procesadores.

### Ejercicio 7

Un algoritmo paralelo tiene un overhead aproximado:

```text
To = P log2(P)
```

Se desea mantener una eficiencia de `80%`.

Determinar:

- La función de isoeficiencia.
- El tamaño mínimo del problema para `P = 8`.
- El tamaño mínimo del problema para `P = 16`.
- El tamaño mínimo del problema para `P = 32`.

### Ejercicio 8

Se comparan dos algoritmos paralelos:

```text
Algoritmo A: To = P^2
Algoritmo B: To = P log2(P)
```

Para una eficiencia constante de `75%`, determinar cuál algoritmo escala mejor.

Justificar la respuesta usando isoeficiencia.

---


## Ejercicio 9

Un laboratorio debe procesar un lote fijo de imágenes médicas antes de las 8:00 a.m.

Con un solo procesador, el procesamiento completo tarda:

```text
T1 = 12 horas
```

Al analizar el código, se estima que el `12%` del programa no puede paralelizarse. El resto sí puede dividirse entre procesadores.

Se evalúan tres configuraciones en la nube:

```text
8 procesadores
16 procesadores
32 procesadores
```

El costo es S/ 2.00 por procesador-hora y el laboratorio necesita terminar el procesamiento en menos de 2 horas. Durante una prueba real con `16` procesadores, el programa tardó 1.75 horas.

Se le pide decidir:

1. Qué configuración conviene elegir inicialmente según el análisis teórico.
2. Si la medición real cambia la decisión.
3. Si vale la pena pagar por `32` procesadores.
4. Qué métrica usar en cada parte del análisis.

---

## Ejercicio 10

Un grupo de investigación ejecuta una simulación numérica. Con un procesador, una simulación básica tarda 180 minutos.

El programa tiene una etapa de preparación y lectura de datos que no se puede paralelizar. Esa parte representa aproximadamente 10% del tiempo. El resto corresponde al cálculo numérico principal.

El grupo tiene dos objetivos posibles:

```text
Objetivo A: terminar la misma simulación más rápido.
Objetivo B: usar más procesadores para simular una malla más fina en el mismo tiempo aproximado.
```

Las opciones disponibles son:

```text
8 procesadores
16 procesadores
32 procesadores
```

El costo implica S/ 1.50 por procesador-hora. Además, se sabe que el overhead del algoritmo crece aproximadamente como:

```text
To = 0.5 P log2(P)
```

El grupo quiere mantener una eficiencia mínima de:

```text
75%
```

Decidir:

1. Qué modelo conviene usar para el objetivo A.
2. Qué modelo conviene usar para el objetivo B.
3. Cuál configuración usar si se desea aumentar el tamaño efectivo del problema al menos `20` veces.
4. Si la configuración elegida mantiene una eficiencia razonable según el overhead.
5. Qué decisión tomar considerando costo y objetivo científico.

---

## Ejercicio 11

Una universidad procesa trabajos enviados por estudiantes a una plataforma de evaluación automatizada. La versión secuencial del evaluador tarda T1 = 240 minutos

Se tienen dos implementaciones paralelas:

```text
Implementación A:
usa memoria compartida y locks.

Implementación B:
divide los datos por bloques y reduce la sincronización.
```

Se hicieron mediciones reales:

```text
Implementación A con 16 procesadores: 28 min
Implementación A con 32 procesadores: 24 min

Implementación B con 16 procesadores: 34 min
Implementación B con 32 procesadores: 18 min
```

El costo de ejecución es S/ 1.20 por procesador-hora. Además, el overhead estimado de cada implementación es:

```text
A: To = P^2
B: To = 4P log2(P) + P
```

La universidad tiene dos escenarios:

```text
Escenario 1:
procesar el lote actual en menos de 30 minutos.

Escenario 2:
el próximo ciclo habrá tres veces más estudiantes y se desea seguir procesando todo en menos de 60 minutos.
```

Decidir:

1. Qué implementación y número de procesadores conviene para el escenario 1.
2. Qué implementación conviene para el escenario 2.
3. Qué indican las mediciones reales sobre la fracción serial efectiva.
4. Qué implementación escala mejor.
5. Qué ley o métrica se usa en cada decisión.

# Multiprocessing

`multiprocessing` es un módulo de Python que permite ejecutar varias funciones al mismo tiempo usando **procesos independientes**.  
Cada proceso tiene su propia memoria y puede ejecutarse en un **núcleo distinto del CPU**, logrando **paralelismo real**.

Cuando usamos `multiprocessing`:

- El programa principal crea **procesos hijos**.
- Cada proceso hijo ejecuta una función específica.
- Los procesos pueden ejecutarse **en paralelo**, aprovechando varios núcleos.
- Cada proceso tiene su **propio espacio de memoria**, separado del proceso padre.
- Para coordinar la ejecución, se usa:
  - `start()` → iniciar el proceso
  - `join()` → esperar a que termine

## ¿Por qué usar `multiprocessing`?

Se utiliza cuando necesitamos **acelerar tareas CPU-bound**, como:

- Cálculos matemáticos pesados  
- Procesamiento de imágenes o señales  
- Simulaciones numéricas  
- Algoritmos que consumen mucho CPU  

El módulo permite dividir el trabajo en partes y ejecutarlas en paralelo, reduciendo significativamente el tiempo de ejecución cuando hay varios núcleos disponibles.

# Ejemplo

```python
import multiprocessing as mp
import time
import math

# Trabajo pesado (CPU-bound)
def heavy_compute(n):
    s = 0.0
    for i in range(n):
        s += math.sqrt((i * i) % 1000)
    return s

def sin_multiprocessing(num_tareas, trabajo_por_tarea):
    t0 = time.perf_counter()
    resultados = []
    for _ in range(num_tareas):
        resultados.append(heavy_compute(trabajo_por_tarea))
    t1 = time.perf_counter()
    return t1 - t0, resultados

def con_multiprocessing(num_tareas, trabajo_por_tarea):
    t0 = time.perf_counter()
    with mp.Pool(processes=mp.cpu_count()) as pool:
        resultados = pool.map(heavy_compute, [trabajo_por_tarea] * num_tareas)
    t1 = time.perf_counter()
    return t1 - t0, resultados

if __name__ == "__main__":

    NUM_TAREAS = 8
    TRABAJO_POR_TAREA = int(1e6) 

    print(f"Núcleos disponibles: {mp.cpu_count()}")
    print(f"Número de tareas   : {NUM_TAREAS}")
    print(f"Trabajo por tarea  : {TRABAJO_POR_TAREA:,} iteraciones\n")

    # Secuencial
    t_seq, res_seq = sin_multiprocessing(NUM_TAREAS, TRABAJO_POR_TAREA)
    print(sum(res_seq))
    print(f"Tiempo sin multiprocessing : {t_seq:.10f} s")

    # Paralela
    t_par, res_par = con_multiprocessing(NUM_TAREAS, TRABAJO_POR_TAREA)
    print(sum(res_par))
    print(f"Tiempo con multiprocessing : {t_par:.10f} s")

    # Speedup
    print(f"\nSpeedup aproximado: {t_seq / t_par:.2f}")
```

# Ejemplo Matriz-Vector
```python

import time
import numpy as np
from multiprocessing import Pool, cpu_count
from itertools import repeat

# Matriz - Vector

def matvec_python(mat, vec, out):
    for j in range(len(mat)):
        acc = 0
        row = mat[j]
        for i in range(len(vec)):
            acc += row[i] * vec[i]
        out[j] = acc

# vector - vector - para ser usado por multiprocessing
def dot_worker(row, vec):
    s = 0
    for i in range(len(vec)):
        s += row[i] * vec[i]
    return s

# Versión paralela con multiprocessing
def matvec_parallel(mat, vec, num_procs):
    with Pool(processes=num_procs) as p:
        args = zip(mat, repeat(vec))
        result = p.starmap(dot_worker, args)
    return result


if __name__ == "__main__":
    M = 2048
    N = 2048

    # Matriz y vector 
    A = np.random.randint(9, size=(M, N))
    x = np.random.randint(9, size=(N,))
    out_python = np.zeros_like(x)

    # 1. NumPy (baseline)
    t0 = time.perf_counter()
    y_numpy = A.dot(x)
    t1 = time.perf_counter()

    # 2. Secuencial Python
    t2 = time.perf_counter()
    matvec_python(A, x, out_python)
    t3 = time.perf_counter()

    # 3. Paralelo Python (multiprocessing)
    NUM_PROCS = cpu_count()       # usa todos los cores disponibles
    t4 = time.perf_counter()
    y_parallel = matvec_parallel(A, x, NUM_PROCS)
    t5 = time.perf_counter()

    # -------------------------
    # Resultados
    # -------------------------
    print("\n=== Tiempos (en segundos) ===")
    print(f"NumPy dot            : {t1 - t0:.4f} s")
    print(f"Secuencial Python    : {t3 - t2:.4f} s")
    print(f"Paralelo ({NUM_PROCS} procesos): {t5 - t4:.4f} s")

    # Validación
    diff_seq = np.max(np.abs(out_python - y_numpy))
    diff_par = np.max(np.abs(np.array(y_parallel) - y_numpy))

    print("\n=== Validación numérica ===")
    print("Max diferencia secuencial :", diff_seq)
    print("Max diferencia paralelo   :", diff_par)
```
# Ejercicios

## Ejercicio 1:

Implementar un programa en Python que procese una carpeta con varios archivos `.txt` y compare el tiempo de ejecución de una versión **serial** contra una versión usando **`multiprocessing`**.

La carpeta de entrada será:

```text
datos/
```

Cada archivo debe procesarse de forma independiente.

Para cada archivo, el programa debe calcular:

```text
1. Número total de líneas.
2. Número total de palabras.
3. Número total de caracteres.
4. Cantidad de vocales: a, e, i, o, u.
5. Un puntaje_cpu artificialmente costoso.
```

El `puntaje_cpu` debe calcularse recorriendo varias veces el contenido del archivo. Para cada carácter del texto, se debe realizar una operación numérica simple basada en su código ASCII usando `ord()`.

La cantidad de repeticiones de este cálculo debe controlarse con una variable:

```text
R
```

Mientras mayor sea `R`, mayor será la carga de CPU por archivo.

---

### Versión 1: implementación serial

Procesar los archivos uno por uno usando un solo proceso.

```text
archivo_1.txt → procesar
archivo_2.txt → procesar
archivo_3.txt → procesar
...
```

Medir el tiempo total de ejecución.

---

### Versión 2: implementación con multiprocessing

Procesar varios archivos en paralelo usando `multiprocessing`.

Cada proceso debe encargarse de procesar uno o más archivos.

Se debe medir el tiempo total usando diferentes cantidades de procesos:

```text
2 procesos
4 procesos
8 procesos
```

---

### Opciones permitidas explícitamente

Se permite usar únicamente:

```text
multiprocessing
os.listdir()
os.path.join()
time.perf_counter()
open()
with open(...) as archivo
ord()
len()
split()
```

No usar otras librerías.

---

No se debe compartir una lista global modificable entre procesos.

Cada función de procesamiento debe recibir como entrada la ruta de un archivo y devolver los resultados calculados para ese archivo.

---

### Variables para modificar la carga

El programa debe permitir modificar:

```text
R
num_procesos
```

Además, se deben cambiar manualmente la cantidad de archivos en datos/ y el tamaño de los archivos

---

### Resultados que se deben mostrar

El programa debe imprimir una tabla similar a:

```text
Modo              Procesos      Tiempo(s)      Speedup
Serial            1             ...            1.00
Multiprocessing   2             ...            ...
Multiprocessing   4             ...            ...
Multiprocessing   8             ...            ...
```

### Incisos

1. ¿La versión con `multiprocessing` fue siempre más rápida que la versión serial?

2. ¿Qué ocurrió al aumentar de `2` a `4` procesos?

3. ¿Qué ocurrió al aumentar de `4` a `8` procesos?

4. ¿En qué caso el uso de `multiprocessing` puede ser más lento que la versión serial?

5. ¿El problema se comporta más como CPU-bound o I/O-bound? Justifique usando los tiempos obtenidos.

6. ¿Qué ocurre cuando `R` aumenta?

7. ¿Qué ocurre cuando los archivos son pequeños?

8. ¿Por qué no conviene que los procesos compartan una estructura global modificable?


## Ejercicio 2: búsqueda exhaustiva controlada de un código numérico

Implementar un programa en Python que busque un código numérico dentro de un rango de candidatos y compare el tiempo de ejecución de una versión **serial** contra una versión usando **`multiprocessing`**.

Este ejercicio debe trabajarse como una búsqueda exhaustiva **controlada y académica**. No se deben usar contraseñas reales, hashes reales ni archivos externos. El código objetivo debe generarse dentro del mismo programa mediante una función artificial.

El código tendrá una longitud fija:

```text
longitud_codigo = 6
```

Por ejemplo, el espacio de búsqueda será:

```text
000000
000001
000002
...
999999
```

El programa debe encontrar qué código produce un valor objetivo según una función de verificación artificial.

---

### Función de verificación artificial

Definir una función llamada, por ejemplo:

```text
calcular_puntaje(codigo, R)
```

La función debe recibir un código como cadena y calcular un puntaje numérico usando operaciones simples con `ord()`.

El cálculo debe repetirse `R` veces para aumentar la carga de CPU.

Ejemplo conceptual de lo que debe hacer la función:

```text
Para cada repetición:
    Para cada carácter del código:
        actualizar un acumulador usando ord(caracter)
```

El resultado final debe compararse contra un valor objetivo previamente calculado a partir de un código conocido dentro del programa.

No se debe usar `hashlib` ni ninguna librería criptográfica.

---

### Versión 1: implementación serial

La versión serial debe recorrer todos los candidatos desde el inicio hasta el final del rango.

```text
000000 → evaluar
000001 → evaluar
000002 → evaluar
...
```

Cuando encuentre el código correcto, debe detener la búsqueda y reportar:

```text
código encontrado
cantidad de candidatos evaluados
tiempo total
```

---

### Versión 2: implementación con multiprocessing

La versión con `multiprocessing` debe dividir el rango de búsqueda entre varios procesos.

Por ejemplo, para `4` procesos:

```text
proceso 1 → candidatos desde 000000 hasta 249999
proceso 2 → candidatos desde 250000 hasta 499999
proceso 3 → candidatos desde 500000 hasta 749999
proceso 4 → candidatos desde 750000 hasta 999999
```

Cada proceso debe buscar dentro de su propio rango.

Se debe medir el tiempo total usando diferentes cantidades de procesos:

```text
2 procesos
4 procesos
8 procesos
```

---

### Opciones permitidas explícitamente

Se permite usar únicamente:

```text
multiprocessing
time.perf_counter()
str()
zfill()
range()
ord()
len()
```

No usar otras librerías.

---

No se debe buscar ni procesar contraseñas reales.

No se debe recibir un hash externo como entrada.

No se debe leer una lista de contraseñas desde un archivo.

Cada proceso debe recibir un rango de números y devolver si encontró o no el código objetivo.

---

### Variables para modificar la carga

El programa debe permitir modificar:

```text
longitud_codigo
R
num_procesos
codigo_objetivo
```

Donde:

```text
longitud_codigo  → cantidad de dígitos del código
R                → repeticiones del cálculo artificial
num_procesos     → cantidad de procesos usados
codigo_objetivo  → código conocido usado para generar el valor objetivo
```

---

### Resultados que se deben mostrar

El programa debe imprimir una tabla similar a:

```text
Modo              Procesos      Tiempo(s)      Speedup      Código encontrado
Serial            1             ...            1.00         ...
Multiprocessing   2             ...            ...          ...
Multiprocessing   4             ...            ...          ...
Multiprocessing   8             ...            ...          ...
```

El speedup debe calcularse como:

```text
speedup = tiempo_serial / tiempo_paralelo
```

---

### Preguntas para responder

1. ¿La versión con `multiprocessing` fue más rápida que la versión serial?

2. ¿La mejora fue proporcional al número de procesos usados?

3. ¿Qué ocurre si el código objetivo está cerca del inicio del rango?

4. ¿Qué ocurre si el código objetivo está cerca del final del rango?

5. ¿Qué ocurre cuando aumenta `R`?

6. ¿Por qué este problema puede comportarse como CPU-bound?

7. ¿Por qué no sería una buena idea crear un proceso por cada candidato?

8. ¿Qué overhead aparece al dividir el rango entre varios procesos?

