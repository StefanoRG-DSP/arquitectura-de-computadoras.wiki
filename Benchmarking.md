# Rendimiento (Performance)
El rendimiento de una computadora se puede definir como cuánto tiempo toma realizar una acción o cuántas cosas pueda hacer en un determinado tiempo. En ambos casos, el indicador principal con el cual se parte es el tiempo de ejecución de un programa. Hennessy & Patterson mencionan que la frase "X es más rápido que Y" responde a la caracterización numérica de brindar una relación entre X e Y. Entonces, la relación entre los tiempos de ejecución de X e Y se da por la siguiente ecuación:

$$
N = \frac{TiempoEjecucion_Y}{TiempoEjecucion_X}
$$

En concreto, Hennessy & Patterson plantean que la mejor forma de medir el performance es el tiempo de ejecución de programas reales. Estos programas incluyen actividades como almacenamiento, acceso a memoria, actividades de I/O, overhead por el sistema operativo, entre otros.

La motivación principal de evaluar el rendimiento es la comparación entre computadoras para evaluar una nueva. Esto permite al usuario entender una perspectiva global sobre qué tan bueno es un nuevo sistema utilizando programas que ya involucran diferentes características de una computadora. Estos programas se conocen como "Benchmarks"

# Benchmarks
Son programas que tiene como fin brindar información acerca del rendimiento acerca de diferentes sistemas de cómputo. Los benchmarks son codificados en lenguajes como C o C++. Cada benchmark está diseñado para evaluar puntos clave de un sistema de cómputo por lo que típicamente se utiliza un conjunto de benchmarks para evaluar particularidades del sistema. Actualmente, SPEC (Standard Performance Evaluation Corporation) ha trabajado un conjunto de becnhmarks para brindar las mejores referencias en el uso de aplicaciones de sistemas de cómputo (www.spec.org). La idea principal es tener una referencia para uniformizar qué tanto es mejor una computadora en comparación con otra a través de un ratio (o división de tiempos de ejecución) cómo se vió en la ecuación anterior. 

Si consideramos que diferentes benchmarks pueden brindar información sobre el desempeño de diferentes elementos del sistema, el análisis por benchmarks podría ser un poco más complicado. Por ejemplo, un benchmark se puede enfocar directamente en evaluar la respuesta de operaciones I/O con el procesador mientras que otro puede enfocarse en el tiempo invertido en accesos a memoria caché/memoria principal. Esto incluso podría ser más retador si es que se trabajan con diferentes sistemas operativos. En ese sentido, la propuesta es analizarlo a través de un ratio que generalice el rendimiento total a través del cálculo de la media geométrica. Por tanto:

$$
R = (\prod_{i=1}^n r_i)^{\frac{1}{n}}
$$

Siendo $n$, $r_i$ y $R$ el número de benchmarks, el ratio de cada benchmark y el ratio total, respectivamente.

## Ejemplo

Se requiere hacer la adquisición de un nuevo sistema de cómputo. Para ello, se han medido los tiempos de ejecución de los benchmarks `test_cache`, `image_visualization` y `storage_latency` en el sistema que se desea reemplazar. Entre las opciones de adquisición se cuenta con las computadoras A y B, en las cuales también se han medido los tiempos de ejecución de los benchmarks. Los resultados se muestran en la siguiente tabla:

| Benchmark           | Tiempo de referencia (μs) | Tiempo PC A (μs) | Tiempo PC B (μs) |
| ------------------- | :------------------------: | :--------------: | :--------------: |
| test_cache          |            7.02            |       4.12       |       5.97       |
| image_visualization |            6.62            |       3.72       |       2.70       |
| storage_latency     |            4.72            |       3.91       |       1.81       |

Se pide evaluar qué computadora sería la más conveniente para reemplazar al sistema actual.

### Solución

Primero, se calcula el ratio de rendimiento para cada benchmark:

$$
r_i = \frac{T_{\text{referencia},i}}{T_{\text{PC},i}}
$$

| Benchmark           | Ratio PC A ($r_i$) | Ratio PC B ($r_i$) |
| ------------------- | :----------------: | :----------------: |
| test_cache          |        1.70        |        1.18        |
| image_visualization |        1.78        |        2.45        |
| storage_latency     |        1.21        |        2.61        |

Aplicando la media geométrica para hallar el ratio general de cada computadora:

$$
R_A = (1.70 \times 1.78 \times 1.21)^{\frac{1}{3}} = 1.54
$$

$$
R_B = (1.18 \times 2.45 \times 2.61)^{\frac{1}{3}} = 1.96
$$

Por lo tanto, la **PC B** sería la opción más conveniente, pues presenta un ratio general de rendimiento de **1.96**, superior al **1.54** obtenido por la PC A.

La computadora A es, en promedio, 1.53 más rápida que el sistema actual, mientras que la computadora B es, en promedio, 2.90 más rápida que la referencia. Por tanto, para este caso particular, la computadora B sería la más adecuada.

## Variaciones del tiempo de ejecución
De forma práctica, el tiempo de ejecución no suele ser estable sobretodo cuando el sistema operativo tiene más componentes de hardware y softwares complejos que utilizar. Analicemos el siguiente ejemplo:

Se le brinda un código en Python que calcula el factorial de forma iterativa. La implementación de este código está diseñado específicamente para ser de alta carga computacional y no se encuentra optimizado. El código ejecutará la función 50 veces y se mostrará el tiempo de ejecución de todas las iteraciones: 

```python
import time
import matplotlib.pyplot as plt

# Definimos la función para calcular factorial de manera iterativa
def factorial_iterative(n):
    result = 1
    for i in range(1, n + 1):
        result *= i
    return result

# Número para el cual calcularemos el factorial
n = 500

# Listas para guardar los tiempos de ejecución
times_iterative = []

# Realizamos 50 ejecuciones
for _ in range(50):
    # Medir tiempo para el método iterativo
    tic = time.perf_counter()
    factorial_iterative(n)
    toc = time.perf_counter()
    times_iterative.append(1e6*(toc - tic))

# Generar gráfica
plt.figure(figsize=(10, 5))
plt.plot(times_iterative, label='Factorial Iterativo')
plt.xlabel('Ejecución #')
plt.ylabel('Tiempo (us)')
plt.title('Tiempos de Ejecución de Factorial')
plt.grid()
plt.legend()
plt.show()
plt.close()
```

Al ejecutar este código en Google Colab, se obtendrá el siguiente resultado:
![image](https://github.com/stefano-sosac/arquitectura-de-computadoras/assets/25858803/041172c2-ed43-4f4d-8db1-4a50a6a176c0)

Tal como se observa, los tiempos de ejecución no son muy estables; por tanto, es necesario utilizar un único que valor que sea lo suficientemente representativo del tiempo de ejecución del sistema de cómputo.

Linda Null menciona que ante diferentes tiempos de ejecución se suele tomar la mediana, otros autores sugieren el uso de la media armónica. Para fines prácticos, ambos dan resultados que minimizan el impacto de los valores atípicos por lo que son válidos para calcular el tiempo de ejecución.

Ahora se le invita a realizar los siguientes ejercicios:

# Ejercicios
# Ejercicio 1
A continuación, se le brinda un conjunto de Benchmarks:
```python
import numpy as np

def benchmark_float_operations(size=1000000):
    a = np.random.rand(size)
    b = np.random.rand(size)
    return a * b
```
```python
def benchmark_integer_operations(count=1000000):
    result = 0
    for i in range(count):
        result += i
    return result

```
```python
import os

def benchmark_disk_io():
    data = 'a' * 1024 * 1024  # 1 MB de datos
    with open('test_file.txt', 'w') as f:
        for _ in range(10):  # Escribe 10 MB de datos
            f.write(data)
    os.remove('test_file.txt')


```

Se le pide:
1. Identificar qué componente del sistema de cómputo se está evaluando en cada benchmark
2. Ejecutar y extraer los tiempos de ejecución característicos de la función en Google Colab. Puede utilizar 50 iteraciones y extraer la mediana.
3. Ejecutar y extraer los tiempos de ejecución característicos de la función en dos computadoras distintas
4. Hacer un análisis basado en los ratios relativos y generales para hallar en qué computadora se ejecuta mejor cada benchmark y qué computadora es mejor (o peor) tomando como referencia lo ejecutado en Google Colab.

# Ejercicio 2

Dado un entero positivo \( n \), calcular:

<img width="263" height="104" alt="image" src="https://github.com/user-attachments/assets/7b07b30f-a352-48c4-b2a9-5a9e3cdeb534" />

1. Implementar un programa en Python que calcule la fórmula expresada
2. Implementar una función en C/C++ utilizando como tipo de dato enteros de 8 bytes sin signos. 
3. Evaluar el rendimiento de ambas funciones ejecutando 50 iteraciones y un N = 1e9. Generar un gráfico en donde se visibilice si se preserva el tiempo de ejecución. 
4. Evaluar un caso en donde se produzca overflow. Demostrar el resultado y el tiempo de ejecución en cada función.

# Ejercicio 3

Dada la siguiente integral:


<img width="213" height="95" alt="image" src="https://github.com/user-attachments/assets/1bd1fc01-b810-43f4-b101-93cd05b5cd0d" />

Evaluar su exactitud haciendo uso de la regla del trapecio para n particiones. Para ello, se le pide:
1. Implementar un programa en Python que calcule el valor con n particiones 
2. Implementar una función en C/C++ que calcule el valor con n particiones. 
3. Evaluar la resolución de cada función utilizando como referencia el valor de pi de la librería math
4. Evaluar los tiempos de ejecución para diferentes N utilizando 15 iteraciones. Considerar también si la precisión cambia al aumentar el N.

# Ejercicio 4: 

Dado un arreglo de caracteres, implementar el algoritmo **Run-Length Encoding**:

### Entrada
```text
['a','a','a','b','b','c','c','c','c']
```

### Salida esperada
```text
['a',3,'b',2, 'c',4]
```

1. Implementar un programa en Python que genere el arreglo de salida.
2. Implementar una función en C/C++ que genere el arreglo de salida. 
3. Evaluar el rendimiento temporal del algoritmo a través de arreglos de diferentes tamaños. 

# Ejercicio 5:

Dado un arreglo de números flotantes de tamaño n y una ventana de tamaño k, generar un arreglo de salida que contenga el promedio móvil de los elementos.

Por ejemplo, si el arreglo de entrada es:

[1.0, 2.0, 3.0, 4.0, 5.0]

y k = 3, el arreglo de salida debe ser:

[2.0, 3.0, 4.0]

ya que:

(1.0 + 2.0 + 3.0) / 3 = 2.0
(2.0 + 3.0 + 4.0) / 3 = 3.0
(3.0 + 4.0 + 5.0) / 3 = 4.0
---

## Preguntas

1. Implementar un programa en Python que genere el arreglo de salida.

2. Implementar una función en C/C++ que genere el arreglo de salida.

3. Evaluar el rendimiento temporal del algoritmo a través de arreglos de diferentes tamaños.