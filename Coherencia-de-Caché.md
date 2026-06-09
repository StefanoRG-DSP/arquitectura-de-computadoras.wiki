# Coherencia de caché y false sharing

## Caché privada por núcleo

En una arquitectura multicore, cada núcleo puede tener cachés privadas. Por ejemplo, dos núcleos pueden tener copias de datos de memoria principal en sus propias cachés.

```text
Memoria principal
      |
      +----------------+
      |                |
  Caché núcleo 0   Caché núcleo 1
      |                |
   Núcleo 0         Núcleo 1
```

Si un núcleo lee una variable, una copia de esa zona de memoria puede quedar almacenada en su caché. Si otro núcleo también lee la misma variable, también puede tener una copia en su propia caché.

El problema aparece cuando uno de los núcleos modifica un dato. Si otro núcleo tiene una copia antigua de ese mismo dato, el sistema debe evitar que siga usando un valor desactualizado.

## Coherencia de caché

La **coherencia de caché** es el mecanismo que mantiene consistentes las copias de datos almacenadas en las cachés de diferentes núcleos.

Por ejemplo, si dos núcleos tienen una copia de la variable `x`:

```text
x = 10
```

y el núcleo 0 modifica la variable:

```text
x = 20
```

el núcleo 1 no debe seguir usando indefinidamente su copia antigua de `x = 10`.

La coherencia de caché permite que las escrituras realizadas por un núcleo sean visibles para los demás núcleos de manera controlada.

## Línea de caché

La memoria no se transfiere hacia la caché byte por byte. Normalmente se transfiere en bloques llamados **líneas de caché**.

Una línea de caché suele tener un tamaño típico de 64 bytes, aunque esto depende del procesador.

Si se tiene un arreglo de valores `long long`, y cada `long long` ocupa 8 bytes, entonces una línea de caché de 64 bytes puede contener aproximadamente:

```text
64 bytes / 8 bytes = 8 valores long long
```

Por ejemplo:

```text
Línea de caché
+---------+---------+---------+---------+---------+---------+---------+---------+
| a[0]    | a[1]    | a[2]    | a[3]    | a[4]    | a[5]    | a[6]    | a[7]    |
+---------+---------+---------+---------+---------+---------+---------+---------+
```

Aunque el programa acceda a `a[0]`, el procesador puede cargar en caché toda la línea que contiene también `a[1]`, `a[2]`, etc.

## Protocolo MESI

Un protocolo de coherencia define los estados que puede tener una línea de caché en cada núcleo. Un protocolo clásico es **MESI**.

MESI usa cuatro estados:

| Estado | Nombre | Significado |
|---|---|---|
| M | Modified | La línea fue modificada en esta caché y su valor puede diferir de memoria principal. |
| E | Exclusive | La línea está solo en esta caché y coincide con memoria principal. |
| S | Shared | La línea puede estar en varias cachés y coincide con memoria principal. |
| I | Invalid | La línea no es válida y no debe usarse. |

Si un núcleo escribe en una línea de caché, las copias de esa misma línea en otras cachés pueden pasar al estado **Invalid**. Esto evita que otros núcleos usen datos antiguos.

## False sharing

El **false sharing** ocurre cuando varios hilos modifican variables distintas, pero esas variables están dentro de la misma línea de caché.

Por ejemplo:

```text
contador[0], contador[1], contador[2], contador[3]
```

pueden ser variables diferentes, pero si están cerca en memoria, podrían caer dentro de la misma línea de caché.

```text
Línea de caché
+-------------+-------------+-------------+-------------+
| contador[0] | contador[1] | contador[2] | contador[3] |
+-------------+-------------+-------------+-------------+
```

Si el hilo 0 modifica `contador[0]` y el hilo 1 modifica `contador[1]`, no hay una variable compartida desde el punto de vista del programa. Sin embargo, desde el punto de vista del hardware, ambos hilos están escribiendo sobre la misma línea de caché.

Eso puede provocar invalidaciones repetidas entre cachés.

```text
Hilo 0 escribe contador[0]  -> invalida la línea en otros núcleos
Hilo 1 escribe contador[1]  -> invalida la línea en otros núcleos
Hilo 2 escribe contador[2]  -> invalida la línea en otros núcleos
```

El resultado es una pérdida de rendimiento causada por el tráfico de coherencia de caché.

## Ejemplo: contadores cercanos y contadores separados

El siguiente programa compara dos casos:

1. Contadores cercanos en memoria.
2. Contadores separados en memoria.

En ambos casos, cada hilo modifica su propio contador. La diferencia es la posición que ocupa cada contador en memoria.

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <atomic>
#include <ctime>
#include <cstdlib>

using namespace std;

struct ThreadInfo
{
    int id;
    long long repeticiones;
    int separacion;
    vector<atomic<long long>>* contadores;
};

double calcular_segundos(timespec ti, timespec tf)
{
    return (tf.tv_sec - ti.tv_sec) +
           (tf.tv_nsec - ti.tv_nsec) / 1000000000.0;
}

void incrementar_contador(ThreadInfo* info)
{
    int posicion = info->id * info->separacion;

    for (long long i = 0; i < info->repeticiones; i++)
    {
        (*info->contadores)[posicion].fetch_add(1, memory_order_relaxed);
    }
}

double ejecutar_prueba(int num_hilos,
                       long long repeticiones,
                       int separacion)
{
    vector<atomic<long long>> contadores(num_hilos * separacion);
    vector<thread> hilos;
    vector<ThreadInfo> info(num_hilos);

    hilos.reserve(num_hilos);

    for (int i = 0; i < num_hilos * separacion; i++)
    {
        contadores[i].store(0);
    }

    timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    for (int i = 0; i < num_hilos; i++)
    {
        info[i].id = i;
        info[i].repeticiones = repeticiones;
        info[i].separacion = separacion;
        info[i].contadores = &contadores;

        hilos.push_back(thread(incrementar_contador, &info[i]));
    }

    for (int i = 0; i < num_hilos; i++)
    {
        hilos[i].join();
    }

    clock_gettime(CLOCK_REALTIME, &tf);

    long long total = 0;

    for (int i = 0; i < num_hilos; i++)
    {
        int posicion = i * separacion;
        total += contadores[posicion].load();
    }

    cout << "Total acumulado: " << total << endl;

    return calcular_segundos(ti, tf);
}

int main(int argc, char* argv[])
{
    int num_hilos = 4;
    long long repeticiones = 100000000;

    if (argc >= 2)
    {
        num_hilos = atoi(argv[1]);
    }

    if (argc >= 3)
    {
        repeticiones = atoll(argv[2]);
    }

    if (num_hilos < 1 || repeticiones < 1)
    {
        cout << "Uso: " << argv[0] << " <num_hilos> <repeticiones>" << endl;
        return 1;
    }

    int separacion_cercana = 1;
    int separacion_lejana = 16;

    cout << "Hilos: " << num_hilos << endl;
    cout << "Repeticiones por hilo: " << repeticiones << endl;
    cout << endl;

    cout << "Prueba 1: contadores cercanos en memoria" << endl;
    double tiempo_cercano = ejecutar_prueba(num_hilos,
                                            repeticiones,
                                            separacion_cercana);

    cout << "Tiempo con contadores cercanos: "
         << tiempo_cercano << " segundos" << endl;
    cout << endl;

    cout << "Prueba 2: contadores separados en memoria" << endl;
    double tiempo_lejano = ejecutar_prueba(num_hilos,
                                           repeticiones,
                                           separacion_lejana);

    cout << "Tiempo con contadores separados: "
         << tiempo_lejano << " segundos" << endl;
    cout << endl;

    cout << "Relación cercano / separado: "
         << tiempo_cercano / tiempo_lejano << endl;

    return 0;
}
```

Para compilar:

```bash
g++ -O2 false_sharing.cpp -o false_sharing -pthread
```

Para ejecutar:

```bash
./false_sharing 4 100000000
```

Para probar con diferente número de hilos:

```bash
./false_sharing 1 100000000
./false_sharing 2 100000000
./false_sharing 4 100000000
./false_sharing 8 100000000
```

## Interpretación del código

La estructura:

```cpp
struct ThreadInfo
{
    int id;
    long long repeticiones;
    int separacion;
    vector<atomic<long long>>* contadores;
};
```

guarda la información que necesita cada hilo.

El campo:

```cpp
int id;
```

identifica al hilo.

El campo:

```cpp
long long repeticiones;
```

indica cuántas veces debe incrementar su contador.

El campo:

```cpp
int separacion;
```

indica qué tan separados estarán los contadores en memoria.

El campo:

```cpp
vector<atomic<long long>>* contadores;
```

apunta al arreglo de contadores.

La posición que usa cada hilo se calcula con:

```cpp
int posicion = info->id * info->separacion;
```

Si `separacion = 1`, los contadores están juntos:

```text
contador[0], contador[1], contador[2], contador[3]
```

Si `separacion = 16`, los contadores están más separados:

```text
contador[0], contador[16], contador[32], contador[48]
```

La instrucción:

```cpp
(*info->contadores)[posicion].fetch_add(1, memory_order_relaxed);
```

incrementa el contador correspondiente al hilo.

Se usa `atomic<long long>` para que el incremento sea una operación atómica. En este ejemplo no se busca proteger una variable compartida entre todos los hilos, porque cada hilo modifica una posición distinta. Se usa `atomic` para forzar operaciones de escritura observables sobre memoria y hacer visible el costo asociado a la coherencia de caché.

El argumento:

```cpp
memory_order_relaxed
```

indica que la operación atómica no impone ordenamientos adicionales entre operaciones. Para este ejemplo solo interesa incrementar contadores y medir el efecto de la cercanía en memoria.

## Resultado esperado

Con contadores cercanos, el tiempo puede ser mayor porque varios hilos escriben sobre posiciones que probablemente pertenecen a la misma línea de caché.

Con contadores separados, el tiempo puede ser menor porque cada hilo escribe sobre una línea de caché distinta o con menor probabilidad de coincidir con otros hilos.

```text
Contadores cercanos  -> más tráfico de coherencia
Contadores separados -> menos tráfico de coherencia
```

## Verificación 

Para observar el uso de CPU durante la ejecución:

```bash
htop
```

Para ver los hilos del proceso:

```bash
top -H -p $(pgrep false_sharing)
```

Para medir contadores de rendimiento:

```bash
perf stat ./false_sharing 4 100000000
```

En `perf stat`, revisar especialmente:

```text
seconds time elapsed
context-switches
cycles
instructions
CPUs utilized
```

## Variante con `alignas(64)`

Otra forma de reducir false sharing es alinear cada contador a 64 bytes. Esto puede hacerse con `alignas(64)`.

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <atomic>
#include <ctime>
#include <cstdlib>

using namespace std;

struct ContadorAlineado
{
    alignas(64) atomic<long long> valor;
};

struct ThreadInfo
{
    int id;
    long long repeticiones;
    vector<ContadorAlineado>* contadores;
};

double calcular_segundos(timespec ti, timespec tf)
{
    return (tf.tv_sec - ti.tv_sec) +
           (tf.tv_nsec - ti.tv_nsec) / 1000000000.0;
}

void incrementar_contador(ThreadInfo* info)
{
    for (long long i = 0; i < info->repeticiones; i++)
    {
        (*info->contadores)[info->id].valor.fetch_add(1, memory_order_relaxed);
    }
}

int main(int argc, char* argv[])
{
    int num_hilos = 4;
    long long repeticiones = 100000000;

    if (argc >= 2)
    {
        num_hilos = atoi(argv[1]);
    }

    if (argc >= 3)
    {
        repeticiones = atoll(argv[2]);
    }

    if (num_hilos < 1 || repeticiones < 1)
    {
        cout << "Uso: " << argv[0] << " <num_hilos> <repeticiones>" << endl;
        return 1;
    }

    vector<ContadorAlineado> contadores(num_hilos);
    vector<thread> hilos;
    vector<ThreadInfo> info(num_hilos);

    hilos.reserve(num_hilos);

    for (int i = 0; i < num_hilos; i++)
    {
        contadores[i].valor.store(0);
    }

    timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    for (int i = 0; i < num_hilos; i++)
    {
        info[i].id = i;
        info[i].repeticiones = repeticiones;
        info[i].contadores = &contadores;

        hilos.push_back(thread(incrementar_contador, &info[i]));
    }

    for (int i = 0; i < num_hilos; i++)
    {
        hilos[i].join();
    }

    clock_gettime(CLOCK_REALTIME, &tf);

    long long total = 0;

    for (int i = 0; i < num_hilos; i++)
    {
        total += contadores[i].valor.load();
    }

    cout << "Hilos: " << num_hilos << endl;
    cout << "Repeticiones por hilo: " << repeticiones << endl;
    cout << "Total acumulado: " << total << endl;
    cout << "Tiempo: " << calcular_segundos(ti, tf) << " segundos" << endl;

    return 0;
}
```

Para compilar:

```bash
g++ -O2 false_sharing_alignas.cpp -o false_sharing_alignas -pthread
```

Para ejecutar:

```bash
./false_sharing_alignas 4 100000000
```

## Preguntas de comprobación

a) Explicar qué problema busca resolver la coherencia de caché.

b) Explicar qué es una línea de caché.

c) Explicar por qué dos variables distintas pueden afectar el rendimiento si están en la misma línea de caché.

d) Explicar qué significa el estado **Invalid** en MESI.

e) Comparar el tiempo de contadores cercanos y contadores separados.

f) Explicar por qué `alignas(64)` puede reducir el false sharing.

g) Explicar por qué el false sharing es un problema de rendimiento y no necesariamente un error lógico del programa.
