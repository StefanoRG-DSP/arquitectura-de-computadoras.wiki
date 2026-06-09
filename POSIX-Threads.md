# Hilos en C++ y paralelismo a nivel de tareas

## Contenidos

- [Introducción](#introducción)
- [Beneficios](#beneficios)
- [Programa secuencial](#programa-secuencial)
- [Primer programa con `std::thread`](#primer-programa-con-stdthread)
- [La función `join`](#la-función-join)
- [CPU-bound y memory-bound](#cpu-bound-y-memory-bound)
- [Ejemplo CPU-bound: conteo de números primos](#ejemplo-cpu-bound-conteo-de-números-primos)
- [Ejemplo memory-bound: suma de vectores](#ejemplo-memory-bound-suma-de-vectores)
- [Conclusiones](#conclusiones)

# Introducción

Un **hilo** o *thread* es un flujo de ejecución dentro de un programa. Un programa tradicional tiene un solo flujo de ejecución: ejecuta una instrucción después de otra siguiendo el orden definido por el código. Sin embargo, en muchos casos es posible dividir el trabajo en varias tareas que pueden ejecutarse de forma concurrente o paralela.

En C++, la biblioteca estándar incluye la clase `std::thread`, que permite crear hilos de forma más directa que usando directamente la biblioteca POSIX Threads. En Linux, internamente, estos hilos se apoyan en los mecanismos del sistema operativo. Por ello, al compilar programas con `std::thread`, normalmente se usa la opción `-pthread`.

Un hilo tiene su propio flujo de ejecución, pero comparte memoria con los demás hilos del mismo proceso. Esto significa que varios hilos pueden acceder a las mismas variables globales, al mismo heap y a los mismos vectores creados por el programa principal.

Esta característica permite dividir un trabajo grande entre varios hilos, pero también introduce problemas que deben considerarse, como sincronización, condiciones de carrera, contención por recursos compartidos y competencia por memoria.

# Beneficios

El uso de hilos puede aportar varios beneficios:

- **Capacidad de respuesta**: un programa puede continuar ejecutándose aunque una parte esté esperando una operación lenta.
- **Aprovechamiento de procesadores multinúcleo**: varios hilos pueden ejecutarse en distintos núcleos físicos.
- **Mejor throughput**: se pueden completar más tareas en un intervalo de tiempo.
- **División de trabajo**: un problema grande puede dividirse en partes más pequeñas.

Sin embargo, usar hilos no garantiza automáticamente que un programa sea más rápido. Crear hilos tiene un costo, y además los hilos pueden competir por memoria, caché u otros recursos.

# Programa secuencial

Antes de crear hilos, conviene observar qué ocurre en un programa puramente secuencial. En el siguiente ejemplo existen dos funciones: `fun1` y `fun2`. Cada una imprime un mensaje varias veces. Sin embargo, como el programa no usa hilos, primero se ejecuta completamente `fun1` y recién después se ejecuta `fun2`.

```cpp
#include <iostream>
#include <unistd.h>
#include <ctime>

using namespace std;

double calcular_segundos(timespec ti, timespec tf)
{
    return (tf.tv_sec - ti.tv_sec) +
           (tf.tv_nsec - ti.tv_nsec) / 1000000000.0;
}

void fun1()
{
    for (int i = 0; i < 5; i++)
    {
        sleep(1);
        cout << "fun1 iteración " << i << endl;
    }
}

void fun2()
{
    for (int i = 0; i < 5; i++)
    {
        sleep(1);
        cout << "fun2 iteración " << i << endl;
    }
}

int main()
{
    timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    fun1();
    fun2();

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Tiempo total: " << calcular_segundos(ti, tf) << " segundos" << endl;

    return 0;
}
```

Para compilar y ejecutar:

```bash
g++ ejemplo_secuencial.cpp -o ejemplo_secuencial && ./ejemplo_secuencial
```


En este caso, el tiempo total será cercano a 10 segundos, porque `fun1` tarda aproximadamente 5 segundos y luego `fun2` tarda aproximadamente otros 5 segundos.

# Primer programa con `std::thread`

Para que dos funciones puedan ejecutarse de forma concurrente, se pueden crear hilos. En C++, esto se puede hacer con `std::thread`.

```cpp
#include <iostream>
#include <thread>
#include <unistd.h>
#include <ctime>

using namespace std;

double calcular_segundos(timespec ti, timespec tf)
{
    return (tf.tv_sec - ti.tv_sec) +
           (tf.tv_nsec - ti.tv_nsec) / 1000000000.0;
}

void fun1()
{
    for (int i = 0; i < 5; i++)
    {
        sleep(1);
        cout << "fun1 iteración " << i << endl;
    }
}

void fun2()
{
    for (int i = 0; i < 5; i++)
    {
        sleep(1);
        cout << "fun2 iteración " << i << endl;
    }
}

int main()
{
    timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    thread h1(fun1);
    thread h2(fun2);

    h1.join();
    h2.join();

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Tiempo total: " << calcular_segundos(ti, tf) << " segundos" << endl;

    return 0;
}
```

Para compilar y ejecutar:

```bash
g++ ejemplo_thread.cpp -o ejemplo_thread -pthread && ./ejemplo_thread
```

Ahora el tiempo total será cercano a 5 segundos, porque `fun1` y `fun2` se ejecutan de forma concurrente.

La línea:

```cpp
thread h1(fun1);
```

crea un hilo llamado `h1` que ejecuta la función `fun1`.

La línea:

```cpp
thread h2(fun2);
```

crea otro hilo llamado `h2` que ejecuta la función `fun2`.

# La función `join`

Cuando se crea un hilo, el programa principal puede continuar su ejecución. Sin embargo, muchas veces se necesita esperar a que el hilo termine antes de finalizar el programa. Para eso se usa `join()`.

```cpp
h1.join();
h2.join();
```

La función `join()` indica que el programa principal debe esperar a que el hilo correspondiente termine su trabajo.

Si se omite `join()`, el programa puede terminar antes de que los hilos completen su ejecución. Por ello, en los ejemplos básicos, todo hilo creado debe tener su respectivo `join()`.

# CPU-bound y memory-bound

No todos los programas se benefician de la misma manera al usar hilos. Para entender esto, es útil distinguir entre tareas **CPU-bound** y tareas **memory-bound**.

Una tarea es **CPU-bound** cuando el tiempo de ejecución está dominado por operaciones de cálculo realizadas por el procesador. Por ejemplo, verificar si muchos números son primos requiere divisiones, comparaciones y muchos ciclos de CPU.

Una tarea es **memory-bound** cuando el tiempo de ejecución está dominado por accesos a memoria. Por ejemplo, sumar dos vectores grandes puede requerir más tiempo leyendo y escribiendo datos en memoria que realizando operaciones aritméticas.

En general:

- Las tareas **CPU-bound** suelen beneficiarse más del uso de varios hilos.
- Las tareas **memory-bound** pueden mejorar poco o incluso empeorar, porque varios hilos compiten por el acceso a memoria.

Por ello, en los siguientes ejemplos se observarán dos casos:

1. Un ejemplo CPU-bound, donde se espera una mejora más clara al usar varios hilos.
2. Un ejemplo memory-bound, donde la mejora no está garantizada.

# Ejemplo CPU-bound: conteo de números primos

En este ejemplo se cuenta cuántos números primos existen entre `1` y `N`. Esta tarea es CPU-bound porque verificar si un número es primo requiere varias operaciones aritméticas.

La versión secuencial revisa todos los números usando un solo flujo de ejecución. La versión paralela divide el rango entre varios hilos. Cada hilo cuenta los primos en una parte del rango y luego el programa principal suma los resultados parciales.

## Código completo

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <ctime>
#include <cstdlib>

using namespace std;

struct ThreadInfo
{
    int id;
    long long start;
    long long end;
    long long count;
    double seconds;
};

double calcular_segundos(timespec ti, timespec tf)
{
    return (tf.tv_sec - ti.tv_sec) +
           (tf.tv_nsec - ti.tv_nsec) / 1000000000.0;
}

bool es_primo(long long n)
{
    if (n < 2)
    {
        return false;
    }

    if (n == 2)
    {
        return true;
    }

    if (n % 2 == 0)
    {
        return false;
    }

    for (long long d = 3; d <= n / d; d += 2)
    {
        if (n % d == 0)
        {
            return false;
        }
    }

    return true;
}

long long contar_primos_secuencial(long long N)
{
    long long total = 0;

    for (long long i = 1; i <= N; i++)
    {
        if (es_primo(i))
        {
            total++;
        }
    }

    return total;
}

void contar_primos_parte(ThreadInfo* info)
{
    timespec ti, tf;
    clock_gettime(CLOCK_REALTIME, &ti);

    long long total = 0;

    for (long long i = info->start; i <= info->end; i++)
    {
        if (es_primo(i))
        {
            total++;
        }
    }

    clock_gettime(CLOCK_REALTIME, &tf);

    info->count = total;
    info->seconds = calcular_segundos(ti, tf);

    cout << "Hilo " << info->id
         << " rango [" << info->start << ", " << info->end << "]"
         << " terminó en " << info->seconds << " segundos" << endl;
}

long long contar_primos_paralelo(long long N, int num_hilos)
{
    vector<thread> hilos;
    vector<ThreadInfo> info(num_hilos);

    long long bloque = N / num_hilos;

    for (int i = 0; i < num_hilos; i++)
    {
        info[i].id = i;
        info[i].start = i * bloque + 1;

        if (i == num_hilos - 1)
        {
            info[i].end = N;
        }
        else
        {
            info[i].end = (i + 1) * bloque;
        }

        info[i].count = 0;
        info[i].seconds = 0.0;

        hilos.push_back(thread(contar_primos_parte, &info[i]));
    }

    for (int i = 0; i < num_hilos; i++)
    {
        hilos[i].join();
    }

    long long total = 0;

    for (int i = 0; i < num_hilos; i++)
    {
        total += info[i].count;
    }

    return total;
}

int main(int argc, char* argv[])
{
    long long N = 5000000;
    int num_hilos = 4;

    if (argc >= 2)
    {
        N = atoll(argv[1]);
    }

    if (argc >= 3)
    {
        num_hilos = atoi(argv[2]);
    }

    timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);
    long long total_sec = contar_primos_secuencial(N);
    clock_gettime(CLOCK_REALTIME, &tf);
    double tiempo_sec = calcular_segundos(ti, tf);

    clock_gettime(CLOCK_REALTIME, &ti);
    long long total_par = contar_primos_paralelo(N, num_hilos);
    clock_gettime(CLOCK_REALTIME, &tf);
    double tiempo_par = calcular_segundos(ti, tf);

    cout << endl;
    cout << "N: " << N << endl;
    cout << "Hilos: " << num_hilos << endl;
    cout << "Primos secuencial: " << total_sec << endl;
    cout << "Tiempo secuencial: " << tiempo_sec << " segundos" << endl;
    cout << "Primos paralelo: " << total_par << endl;
    cout << "Tiempo paralelo: " << tiempo_par << " segundos" << endl;
    cout << "Speedup: " << tiempo_sec / tiempo_par << endl;

    return 0;
}
```

Para compilar:

```bash
g++ primos_threads.cpp -o primos_threads -pthread -O2
```

Para ejecutar:

```bash
./primos_threads 5000000 4
```

También puede probarse con distinto número de hilos:

```bash
./primos_threads 5000000 1
./primos_threads 5000000 2
./primos_threads 5000000 4
./primos_threads 5000000 8
```

El speedup se calcula como:

```text
Speedup = tiempo secuencial / tiempo paralelo
```

Para valores suficientemente grandes de `N`, la versión paralela debería mostrar una mejora más clara, porque cada hilo realiza una cantidad considerable de cálculo.

# Ejemplo memory-bound: suma de vectores

En este ejemplo se suman dos vectores elemento a elemento:

```cpp
v3[i] = v1[i] + v2[i];
```

Aunque el trabajo puede dividirse entre varios hilos, esta tarea realiza muy poco cálculo por cada elemento. Para cada posición del vector, se leen dos valores y se escribe un resultado. Por ello, el tiempo puede estar dominado por accesos a memoria.

Este ejemplo es útil porque muestra que usar hilos no siempre mejora el tiempo de ejecución. Si el tamaño del vector no es suficientemente grande, o si el acceso a memoria se vuelve el cuello de botella, la versión paralela puede mejorar poco o incluso ser más lenta.

## Código completo

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <ctime>
#include <cstdlib>

using namespace std;

struct ThreadInfo
{
    int id;
    int start;
    int end;
    const vector<float>* v1;
    const vector<float>* v2;
    vector<float>* v3;
    double seconds;
};

double calcular_segundos(timespec ti, timespec tf)
{
    return (tf.tv_sec - ti.tv_sec) +
           (tf.tv_nsec - ti.tv_nsec) / 1000000000.0;
}

void inicializar_vector(vector<float>& v)
{
    for (int i = 0; i < (int)v.size(); i++)
    {
        v[i] = (float)i;
    }
}

void suma_secuencial(const vector<float>& v1,
                     const vector<float>& v2,
                     vector<float>& v3)
{
    for (int i = 0; i < (int)v1.size(); i++)
    {
        v3[i] = v1[i] + v2[i];
    }
}

void sumar_parte(ThreadInfo* info)
{
    timespec ti, tf;
    clock_gettime(CLOCK_REALTIME, &ti);

    for (int i = info->start; i < info->end; i++)
    {
        (*info->v3)[i] = (*info->v1)[i] + (*info->v2)[i];
    }

    clock_gettime(CLOCK_REALTIME, &tf);

    info->seconds = calcular_segundos(ti, tf);

    cout << "Hilo " << info->id
         << " rango [" << info->start << ", " << info->end << ")"
         << " terminó en " << info->seconds << " segundos" << endl;
}

void suma_paralela(const vector<float>& v1,
                   const vector<float>& v2,
                   vector<float>& v3,
                   int num_hilos)
{
    vector<thread> hilos;
    vector<ThreadInfo> info(num_hilos);

    int N = v1.size();
    int bloque = N / num_hilos;

    for (int i = 0; i < num_hilos; i++)
    {
        info[i].id = i;
        info[i].start = i * bloque;

        if (i == num_hilos - 1)
        {
            info[i].end = N;
        }
        else
        {
            info[i].end = (i + 1) * bloque;
        }

        info[i].v1 = &v1;
        info[i].v2 = &v2;
        info[i].v3 = &v3;
        info[i].seconds = 0.0;

        hilos.push_back(thread(sumar_parte, &info[i]));
    }

    for (int i = 0; i < num_hilos; i++)
    {
        hilos[i].join();
    }
}

int main(int argc, char* argv[])
{
    int N = 50000000;
    int num_hilos = 4;

    if (argc >= 2)
    {
        N = atoi(argv[1]);
    }

    if (argc >= 3)
    {
        num_hilos = atoi(argv[2]);
    }

    vector<float> v1(N);
    vector<float> v2(N);
    vector<float> v3_sec(N);
    vector<float> v3_par(N);

    inicializar_vector(v1);
    inicializar_vector(v2);

    timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);
    suma_secuencial(v1, v2, v3_sec);
    clock_gettime(CLOCK_REALTIME, &tf);
    double tiempo_sec = calcular_segundos(ti, tf);

    clock_gettime(CLOCK_REALTIME, &ti);
    suma_paralela(v1, v2, v3_par, num_hilos);
    clock_gettime(CLOCK_REALTIME, &tf);
    double tiempo_par = calcular_segundos(ti, tf);

    cout << endl;
    cout << "N: " << N << endl;
    cout << "Hilos: " << num_hilos << endl;
    cout << "Resultado secuencial v3[N-1]: " << v3_sec[N - 1] << endl;
    cout << "Resultado paralelo v3[N-1]: " << v3_par[N - 1] << endl;
    cout << "Tiempo secuencial: " << tiempo_sec << " segundos" << endl;
    cout << "Tiempo paralelo: " << tiempo_par << " segundos" << endl;
    cout << "Speedup: " << tiempo_sec / tiempo_par << endl;

    return 0;
}
```

Para compilar:

```bash
g++ suma_vectores_threads.cpp -o suma_vectores_threads -pthread -O2
```

Para ejecutar:

```bash
./suma_vectores_threads 50000000 4
```

También puede probarse con distinto número de hilos:

```bash
./suma_vectores_threads 50000000 1
./suma_vectores_threads 50000000 2
./suma_vectores_threads 50000000 4
./suma_vectores_threads 50000000 8
```

Si la versión paralela no mejora respecto a la versión secuencial, eso no significa necesariamente que el código esté mal. La suma de vectores realiza poco cálculo por dato y mucho acceso a memoria. En ese caso, el overhead de crear hilos y la competencia por ancho de banda de memoria pueden reducir o eliminar el beneficio del paralelismo.

# Conclusiones

Los hilos permiten dividir un programa en varios flujos de ejecución. En una arquitectura multinúcleo, esos hilos pueden ejecutarse en distintos núcleos físicos y reducir el tiempo total de algunas tareas.

Sin embargo, el paralelismo no garantiza una mejora automática. El resultado depende de varios factores:

- La cantidad de trabajo paralelizable.
- El tamaño del problema.
- El overhead de crear y gestionar hilos.
- El número de núcleos físicos disponibles.
- La competencia por memoria.
- La sincronización entre hilos.

El ejemplo de conteo de primos muestra un caso CPU-bound, donde el paralelismo suele ser más efectivo. El ejemplo de suma de vectores muestra un caso memory-bound, donde el beneficio puede ser menor o incluso negativo.

Por ello, al usar hilos no basta con paralelizar el código. También es necesario medir el tiempo de ejecución y analizar si el tipo de problema realmente se beneficia del paralelismo.

# Ejercicios

## Ejercicio 1: Estimación de π mediante Monte Carlo

Codificar un programa en C++ que estime el valor de π usando el método de Monte Carlo.

Generar puntos aleatorios dentro del cuadrado:

```text
-1 <= x <= 1
-1 <= y <= 1
```

Un punto pertenece al círculo unitario si cumple:

```text
x² + y² <= 1
```

Como el área del cuadrado es `4` y el área del círculo unitario es `π`, estimar π mediante:

```text
π ≈ 4 * puntos_dentro / puntos_totales
```

a) Identificar si el problema es principalmente **CPU-bound** o **memory-bound**. Justificar la respuesta.

b) Implementar una función secuencial que resuelva lo requerido:

```cpp
double estimar_pi_secuencial(long long puntos_totales);
```

c) Implementar una función paralela usando `std::thread` que resuelva lo requerido:

```cpp
double estimar_pi_paralelo(long long puntos_totales, int num_hilos);
```

d) Usar un `struct` para guardar la información que necesita cada hilo. Por ejemplo:

```cpp
struct ThreadInfo
{
    int id;
    long long puntos;
    long long puntos_dentro;
};
```

e) Hacer que cada hilo genere su propia cantidad de puntos y guarde su resultado parcial en `puntos_dentro`.

f) Comparar los tiempos de ejecución en cada versión y calcular el speedup. Considerar diferente cantidad de hilos como 1, 2, 4 y 8.

g) Analizar si el speedup aumenta de forma proporcional al número de hilos.

h) Explicar si es que conviene que todos los hilos actualicen directamente una misma variable global `puntos_dentro`.

---

## Ejercicio 2: Evaluación de una función matemática sobre un arreglo

Codificar un programa en C++ que evalúe la siguiente función para cada elemento de un arreglo:

```text
y[i] = sin(x[i]) + cos(x[i]) + sqrt(x[i])
```

para:

```text
i = 0, 1, 2, ..., N-1
```

Inicializar el arreglo `x` con valores positivos.

### Incisos

a) Identificar si el problema es principalmente **CPU-bound** o **memory-bound**. Justificar la respuesta.

b) Implementar una versión secuencial que resuelve el problema.

c) Implementar una versión paralela usando `std::thread`que resuelve el problema.

d) Usar un `struct` para indicar qué parte del arreglo debe procesar cada hilo. Por ejemplo:

```cpp
struct ThreadInfo
{
    int id;
    int start;
    int end;
    const vector<double>* x;
    vector<double>* y;
};
```

e) Hacer que cada hilo calcule la función solo para el rango de índices que le corresponde y medir el tiempo de ejecución de ambas versiones para calcular el speedup para `1`, `2`, `4` y `8` hilos.

f) Verificar que la versión secuencial y la versión paralela produzcan resultados equivalentes.

g) Explicar si para este ejemplo debería beneficiarse más del paralelismo que una operación simple como:

```text
y[i] = x[i] + 1
```

h) Analizar qué ocurre cuando `N` es pequeño y cuando `N` es muy grande.

---

## Ejercicio 3: Integración numérica usando la regla del trapecio

Codificar un programa en C++ que aproxime la integral definida de una función usando la regla del trapecio.

Usar la función:

```text
f(x) = 4 / (1 + x²)
```

en el intervalo:

```text
0 <= x <= 1
```

La integral exacta de esta función en ese intervalo es π:

```text
∫₀¹ 4 / (1 + x²) dx = π
```

Aproximar la integral usando:

```text
h = (b - a) / N
```

```text
integral ≈ h * [ (f(a) + f(b)) / 2 + f(a+h) + f(a+2h) + ... + f(a+(N-1)h) ]
```

### Incisos

a) Identificar si el problema es principalmente **CPU-bound** o **memory-bound**. Justificar la respuesta.

b) Implementar la función:

```cpp
double f(double x);
```

c) Implementar una versión secuencial:

```cpp
double integrar_secuencial(double a, double b, long long N);
```

d) Implementar una versión paralela:

```cpp
double integrar_paralelo(double a, double b, long long N, int num_hilos);
```

e) Usar un `struct` para guardar la información de cada hilo. Por ejemplo:

```cpp
struct ThreadInfo
{
    int id;
    long long start;
    long long end;
    double a;
    double h;
    double suma_parcial;
};
```

f) Hacer que cada hilo calcule una suma parcial de la integral.

g) Sumar los resultados parciales en el programa principal.

h) Medir el tiempo secuencial y paralelo usando:

```cpp
clock_gettime(CLOCK_REALTIME, &ti);
```

i) Calcular el speedup para `1`, `2`, `4` y `8` hilos.

j) Comparar el valor aproximado obtenido con el valor de π.

k) Analizar si el problema escala mejor que una tarea dominada por accesos a memoria.

---

## Ejercicio 4: Experimento de false sharing con contadores

Codificar un programa en C++ que mida el efecto de tener varios contadores cercanos en memoria.

Cada hilo debe incrementar su propio contador muchas veces. Implementar dos casos:

Caso 1: contadores cercanos en memoria.

```cpp
vector<long long> contadores(num_hilos, 0);
```

Cada hilo debe modificar:

```cpp
contadores[id_hilo]
```

Caso 2: contadores separados en memoria.

```cpp
vector<long long> contadores(num_hilos * separacion, 0);
```

Cada hilo debe modificar:

```cpp
contadores[id_hilo * separacion]
```

Usar, por ejemplo:

```cpp
separacion = 16;
```

Si `long long` ocupa 8 bytes, una separación de 16 posiciones equivale aproximadamente a 128 bytes.

### Incisos

a) Identificar si el problema es principalmente **CPU-bound**, **memory-bound** o si está dominado por efectos de coherencia de caché. Justificar la respuesta.

b) Implementar una función que incremente un contador muchas veces:

```cpp
void incrementar_contador(long long* contador, long long repeticiones);
```

c) Implementar una prueba para contadores cercanos en memoria.

d) Implementar una prueba para contadores separados en memoria.

e) Usar un `struct` para guardar la información de cada hilo. Por ejemplo:

```cpp
struct ThreadInfo
{
    int id;
    long long repeticiones;
    vector<long long>* contadores;
    int separacion;
};
```

f) Medir el tiempo de ambas pruebas usando:

```cpp
clock_gettime(CLOCK_REALTIME, &ti);
```

g) Probar con `1`, `2`, `4` y `8` hilos.

h) Comparar los tiempos obtenidos con contadores cercanos y contadores separados.

i) Explicar por qué puede haber diferencia de tiempo si cada hilo modifica un contador distinto.

j) Relacionar los resultados con los conceptos de línea de caché, coherencia de caché y *false sharing*.

---

## Entregable

Entregar:

a) Código fuente en C++ para cada ejercicio.

b) Clasificación de cada problema como **CPU-bound**, **memory-bound** o dominado por coherencia de caché.

c) Justificación de la clasificación realizada.

d) Tabla de tiempos para `1`, `2`, `4` y `8` hilos.

e) Cálculo de speedup.

f) Análisis breve de los resultados obtenidos.

g) Conclusión respondiendo:

```text
¿Cuándo el uso de hilos mejora claramente el tiempo de ejecución y cuándo sus beneficios pueden verse limitados?
```
