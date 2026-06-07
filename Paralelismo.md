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

El *Thread Level Parallelism* consiste en ejecutar varios flujos de ejecución de forma concurrente o paralela. Estos flujos pueden ser procesos o hilos, dependiendo del modelo de programación utilizado.

A diferencia del paralelismo por instrucciones o del paralelismo SIMD, donde el paralelismo ocurre principalmente dentro del procesador, en el *Thread Level Parallelism* el programa se divide en tareas que pueden ejecutarse en paralelo sobre uno o más núcleos.

### Procesos vs hilos

Un proceso posee su propio espacio de memoria. Esto significa que, en general, las variables de un proceso no son directamente accesibles desde otro proceso.

Un hilo, en cambio, pertenece a un proceso y comparte memoria con otros hilos del mismo proceso. Por ello, varios hilos pueden acceder a las mismas variables globales, al heap y a otros recursos compartidos.

Esta diferencia es importante porque define la forma en que las tareas se comunican:

- En un modelo basado en hilos, la comunicación puede realizarse mediante memoria compartida.
- En un modelo basado en procesos, la comunicación requiere mecanismos adicionales, como archivos, tuberías, sockets o paso de mensajes.

### Idea principal

La idea principal es dividir un programa en varias tareas que puedan ejecutarse de manera independiente o parcialmente independiente.

Por ejemplo, si se desea sumar un arreglo grande, el trabajo puede dividirse entre varios hilos:

- Hilo 1: suma la primera parte del arreglo.
- Hilo 2: suma la segunda parte del arreglo.
- Hilo 3: suma la tercera parte del arreglo.
- El programa principal combina los resultados parciales.

Este modelo permite aprovechar procesadores multinúcleo, donde distintos hilos pueden ejecutarse simultáneamente en diferentes núcleos físicos.

### Relación con POSIX Threads

Una forma clásica de implementar *Thread Level Parallelism* en sistemas Unix/Linux es mediante POSIX Threads, también conocido como `pthreads`.

POSIX Threads permite crear varios hilos dentro de un mismo proceso. Estos hilos comparten el mismo espacio de memoria, por lo que pueden cooperar en una tarea común. Sin embargo, al compartir memoria también aparecen problemas como condiciones de carrera, necesidad de sincronización y contención por recursos compartidos.

Para revisar la creación básica de hilos, espera de finalización y sincronización mediante POSIX Threads, ver: [POSIX Threads](https://github.com/Stefano1511/arquitectura-de-computadoras/wiki/POSIX-Threads).

### Relación con arquitecturas multicore

El *Thread Level Parallelism* se vuelve especialmente importante en arquitecturas multicore. En un procesador con varios núcleos, el sistema operativo puede planificar distintos hilos en distintos núcleos físicos.

Por ejemplo, si un programa crea cuatro hilos y la computadora tiene cuatro núcleos disponibles, cada hilo podría ejecutarse simultáneamente en un núcleo diferente. En ese caso, el programa no solo es concurrente, sino también paralelo.

Sin embargo, crear varios hilos no garantiza automáticamente una mejora de rendimiento. El speedup depende de factores como:

- La cantidad de trabajo realmente paralelizable.
- El overhead de creación y gestión de hilos.
- La sincronización entre tareas.
- La contención por memoria compartida.
- La cantidad de núcleos físicos disponibles.
- La jerarquía de memoria y la coherencia de caché.

### Relación con MPI

El modelo basado en hilos no es la única forma de programar en paralelo. Otra alternativa es usar procesos que se comunican mediante el paso de mensajes.

[MPI, *Message Passing Interface*](https://github.com/Stefano1511/arquitectura-de-computadoras/wiki/MPI-(Message-Passing-Interface)), es un estándar usado para programación paralela con memoria distribuida. A diferencia de POSIX Threads, donde varios hilos comparten memoria dentro de un mismo proceso, en MPI varios procesos cooperan enviando y recibiendo mensajes.

Por ello, puede distinguirse entre dos modelos principales:

| Modelo | Unidad de ejecución | Memoria | Comunicación |
|---|---|---|---|
| POSIX Threads | Hilos dentro de un proceso | Compartida | Variables compartidas, mutex, barreras |
| MPI | Procesos independientes | Distribuida | Envío y recepción de mensajes |

En una computadora multicore, POSIX Threads permite aprovechar varios núcleos dentro de una misma máquina. En cambio, MPI permite escalar hacia varios procesos, que pueden ejecutarse en una misma computadora o en varias computadoras conectadas en red.

### Ventajas

- Mayor aprovechamiento de procesadores multinúcleo.
- Mejor throughput.
- Posibilidad de dividir problemas grandes en tareas más pequeñas.
- Posibilidad de ocultar latencias largas.
- Base para entender programación paralela en memoria compartida y distribuida.

### Desventajas

- Overhead de creación y gestión de hilos o procesos.
- Necesidad de sincronización.
- Condiciones de carrera.
- Contención por recursos compartidos.
- Posibles problemas de balance de carga.
- Rendimiento limitado por la parte serial del programa.

## 5. Paralelismo por múltiples núcleos

### Definición
Consiste en integrar varios núcleos completos dentro de un mismo chip.

### Idea principal
Cada núcleo puede ejecutar su propio flujo de instrucciones, lo que permite verdadero paralelismo entre hilos o procesos.

### Características
- Cada núcleo tiene su propio pipeline.
- Cada núcleo posee unidades funcionales propias.
- Puede existir memoria caché privada y compartida.
- Se requiere coherencia de caché.

### Ejemplo
En una CPU de 4 núcleos, cuatro hilos pueden ejecutarse físicamente al mismo tiempo, siempre que el sistema operativo los planifique en núcleos distintos.

### Conceptos asociados
- CMP
- Multicore
- SMT / Hyper-Threading
- Coherencia de caché
- Protocolos MESI/MOESI
# Consideraciones
Las formas de paralelismo previamente mencionadas asumen un control de flujo single sequential por el compilador. Esto determina el orden de
ejecución.
- Desde el punto de vista del programador tiene la ventaja de programación secuencial y ejecución de instrucciones en paralelo.
- Límites alcanzados - Ley de Moore → incrementar el tamaño de la memoria caché (más transistores en el integrado de Si)
- ¿Problema? Penalización por mayores tiempos de acceso.

# Métricas para evaluar el nivel de paralelismo

## Ley de Amdalh

## Ley de Gustafson (Gustafson-Barsis)
- Nace como respuesta a la Ley de Amdahl.
- Su definición no está basada en el tiempo de ejecución sino en la cantidad de trabajo que se puede ahorrar ante el procesamiento paralelo.
- Esta ley postula que a medida que aumentamos el tamaño total de los problemas a resolver, se aprovecha de manera efectiva la computación paralela.
<img width="1177" height="226" alt="image" src="https://github.com/user-attachments/assets/c6eb16cd-8c3a-48e3-90b4-59f038182eb7" />
Figura: (Izquierda) Representación gráfica de la postulación de la Ley de Amdahl. (Derecha) Escalamiento siguiendo la Ley de Gustafson basado en la idea de E. Barsis at Sandia [1]


Scaled SUP = (Tiempo que toma el trabajo a realizar) / (Tiempo que toma el trabajo usando N procesadores)

Scaled SUP = (s + Np) / (s+p) = (s + Np) = Ns + N(1-s) + Np = N + (1-N)s


## Ley de Karp-Flat

- Es una métrica alternativa para medir el rendimiento de un algoritmo paralelo propuesto por Alan H. Karp y Horace P. Flatt
- Se introduce el concepto de “fracción serial determinada”, el cual es una medida de la fracción de la ejecución de un programa paralelo que es
inherentemente secuencial. Por tanto, no se calcula propiamente un SUP pero sí ayuda a entender la eficiencia del paralelismo en un programa.
- La diferencia con la ley de Amdahl es que Karp-Flatt reconoce que la fracción paralelizable no está libre de ser afectada por carga de trabajo y arquitectura del sistema. 

Ts: Tiempo sin mejora

Tm: Tiempo con mejora

SUP = Ts / Tm

Idealmente: SUP = N

En la práctica, sea f' la fracción serial: Tm = (f')(Ts) + (1-f') Ts / N

Por Amdahl: SUP = 1 / (f' + (1-f’) / N)

Despejando: f’ = (1 / SUP - 1 / N) / (1 - 1 / N)

A diferencia de las leyes anteriores, esta ley busca predecir la fracción serial efectiva, la cual incluye overhead, sincronización, comunicación, entre otros.

<!-- ## Isoeficiencia
- Esta métrica está propuesta para evaluar la escalabilidad de algoritmos paralelos.
- La idea es evaluar el aumento de tamaño del problema y el número de procesadores mientras se mantiene una eficiencia constante.
- Busca responder la pregunta ¿cuánto más necesito aumentar el tamaño del problema para mantener la misma eficiencia de un algoritmo paralelo?-->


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
    for j in range(len(vec)):
        acc = 0
        for i in range(len(vec)):
            acc += mat[j, i] * vec[i]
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
