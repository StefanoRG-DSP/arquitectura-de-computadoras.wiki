# Contenidos

* ## [Introducción](#introducción-1)
    * [Beneficios](#beneficios)
* ## [Medición de tiempo con `clock_gettime`](#medición-de-tiempo-con-clock_gettime)
* ## [Conceptos básicos de hilos en C++](#conceptos-básicos-de-hilos-en-c-1)
    * [Programa secuencial](#programa-secuencial)
    * [Creación de un hilo](#creación-de-un-hilo)
    * [Identificador de un hilo](#identificador-de-un-hilo)
    * [Esperar la finalización de un hilo](#esperar-la-finalización-de-un-hilo)
* ## [Ejemplos](#ejemplos-1)
    * [Suma de vectores](#suma-de-vectores)
    * [Producto punto](#producto-punto)
* ## [Comentarios finales](#comentarios-finales)

# Introducción

Un **hilo de ejecución** o **thread** es un flujo de instrucciones dentro de un proceso. Un proceso puede tener un solo hilo o varios hilos ejecutándose de forma concurrente.

Cada hilo posee su propio contador de programa, registros y pila de ejecución. Sin embargo, los hilos que pertenecen al mismo proceso comparten recursos como el segmento de código, las variables globales, la memoria dinámica y los archivos abiertos.

En una arquitectura **multicore**, varios hilos pueden ejecutarse simultáneamente en diferentes núcleos físicos. Por ello, los hilos son una herramienta importante para aprovechar procesadores modernos con varios núcleos.

En C++ moderno, los hilos pueden crearse usando la clase `std::thread`, disponible en la cabecera:

```cpp
#include <thread>
```

En estos ejemplos se usará C++ para crear hilos, pero la idea general es la misma que en otros modelos de programación con hilos: dividir el trabajo en varias tareas y permitir que avancen de forma concurrente o paralela.

## Beneficios

* **Capacidad de respuesta:**
  un programa con varios hilos puede continuar ejecutándose incluso si una parte está bloqueada o realizando una tarea extensa.

* **Compartir recursos:**
  los hilos de un mismo proceso comparten memoria. Esto permite que varios hilos trabajen sobre los mismos datos, aunque se debe tener cuidado con el acceso concurrente.

* **Menor costo que crear procesos:**
  crear un hilo suele ser menos costoso que crear un proceso completo, porque los hilos comparten el espacio de memoria del proceso.

* **Uso de arquitecturas multicore:**
  si el sistema tiene varios núcleos, el sistema operativo puede planificar diferentes hilos en diferentes núcleos físicos.

# Medición de tiempo con `clock_gettime`

Para comparar un programa secuencial con un programa que usa hilos, es necesario medir el tiempo de ejecución.

En este curso se usará `clock_gettime` con `CLOCK_REALTIME`. Esta función almacena el tiempo actual en una variable de tipo `timespec`.

```cpp
struct timespec ti, tf;

clock_gettime(CLOCK_REALTIME, &ti);

// Código que se desea medir

clock_gettime(CLOCK_REALTIME, &tf);
```

La estructura `timespec` guarda el tiempo en dos partes:

* `tv_sec`: segundos.
* `tv_nsec`: nanosegundos.

Para obtener el tiempo transcurrido en segundos se puede usar la siguiente función:

```cpp
double calcular_segundos(struct timespec ti, struct timespec tf)
{
    double segundos = tf.tv_sec - ti.tv_sec;
    double nanosegundos = tf.tv_nsec - ti.tv_nsec;

    return segundos + nanosegundos / 1000000000.0;
}
```

Esta función se usará en los ejemplos para medir el tiempo total de ejecución y, en algunos casos, el tiempo parcial de cada hilo.

# Conceptos básicos de hilos en C++

Antes de crear hilos, es importante observar qué ocurre en un programa secuencial. Un programa secuencial ejecuta una instrucción después de otra. Si una función tarda mucho o nunca termina, el programa no puede avanzar hacia la siguiente función.

## Programa secuencial

Imagine que se tienen dos funciones que realizan una tarea repetitiva. En este primer ejemplo todavía no se usan hilos. Por eso, el programa ejecuta primero `fun1` y luego `fun2`.

```cpp
#include <iostream>
#include <unistd.h>
#include <time.h>

using namespace std;

double calcular_segundos(struct timespec ti, struct timespec tf)
{
    double segundos = tf.tv_sec - ti.tv_sec;
    double nanosegundos = tf.tv_nsec - ti.tv_nsec;

    return segundos + nanosegundos / 1000000000.0;
}

void fun1()
{
    int i = 0;

    while (i < 5)
    {
        sleep(1);
        cout << "fun1 iteración " << i << endl;
        i++;
    }
}

void fun2()
{
    int i = 0;

    while (i < 5)
    {
        sleep(1);
        cout << "fun2 iteración " << i << endl;
        i++;
    }
}

int main()
{
    struct timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    fun1();
    fun2();

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Tiempo total: " << calcular_segundos(ti, tf)
         << " segundos" << endl;

    return 0;
}
```

Para compilar:

```shell
g++ ejemplo_secuencial.cpp -o ejemplo_secuencial
```

Si se ejecuta este programa, se observará que `fun2` recién empieza cuando `fun1` termina. Como cada función espera aproximadamente cinco segundos en total, el programa completo tarda alrededor de diez segundos.

Este ejemplo muestra una limitación del flujo secuencial: aunque las dos funciones son independientes, no avanzan al mismo tiempo.

Si `fun1` tuviera un ciclo infinito, el programa nunca llegaría a ejecutar `fun2`.

## Creación de un hilo

Para ejecutar una función en un hilo independiente se puede usar `std::thread`.

La forma básica es:

```cpp
std::thread nombre_del_hilo(funcion_a_ejecutar);
```

Por ejemplo:

```cpp
std::thread t1(fun1);
```

Esto crea un hilo llamado `t1` que ejecuta la función `fun1`.

El ejemplo anterior puede modificarse para que `fun1` se ejecute en un hilo, mientras el hilo principal ejecuta `fun2`.

```cpp
#include <iostream>
#include <thread>
#include <unistd.h>
#include <time.h>

using namespace std;

double calcular_segundos(struct timespec ti, struct timespec tf)
{
    double segundos = tf.tv_sec - ti.tv_sec;
    double nanosegundos = tf.tv_nsec - ti.tv_nsec;

    return segundos + nanosegundos / 1000000000.0;
}

void fun1()
{
    int i = 0;

    while (i < 5)
    {
        sleep(1);
        cout << "fun1 iteración " << i << endl;
        i++;
    }
}

void fun2()
{
    int i = 0;

    while (i < 5)
    {
        sleep(1);
        cout << "fun2 iteración " << i << endl;
        i++;
    }
}

int main()
{
    struct timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    thread t1(fun1);

    fun2();

    t1.join();

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Tiempo total: " << calcular_segundos(ti, tf)
         << " segundos" << endl;

    return 0;
}
```

Para compilar:

```shell
g++ ejemplo_thread.cpp -o ejemplo_thread -pthread
```

La opción `-pthread` indica que el programa usará soporte para hilos.

En este programa, `fun1` se ejecuta en el hilo `t1`, mientras que el hilo principal ejecuta `fun2`. Como ambas funciones avanzan al mismo tiempo, el tiempo total debería estar cerca de cinco segundos, no de diez.

La instrucción:

```cpp
t1.join();
```

hace que el hilo principal espere a que `t1` termine antes de finalizar el programa.

## Identificador de un hilo

Cada hilo tiene un identificador. En C++ se puede obtener el identificador del hilo actual usando:

```cpp
std::this_thread::get_id()
```

Por ejemplo:

```cpp
#include <iostream>
#include <thread>
#include <unistd.h>
#include <time.h>

using namespace std;

double calcular_segundos(struct timespec ti, struct timespec tf)
{
    double segundos = tf.tv_sec - ti.tv_sec;
    double nanosegundos = tf.tv_nsec - ti.tv_nsec;

    return segundos + nanosegundos / 1000000000.0;
}

void fun1()
{
    int i = 0;

    while (i < 5)
    {
        sleep(1);

        cout << "Saludos del hilo " << this_thread::get_id()
             << " en su iteración " << i << endl;

        i++;
    }
}

void fun2()
{
    int i = 0;

    while (i < 5)
    {
        sleep(1);

        cout << "Saludos del hilo " << this_thread::get_id()
             << " en fun2, iteración " << i << endl;

        i++;
    }
}

int main()
{
    struct timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    thread t1(fun1);

    fun2();

    t1.join();

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Tiempo total: " << calcular_segundos(ti, tf)
         << " segundos" << endl;

    return 0;
}
```

En este caso, `fun1` y `fun2` imprimen el identificador del hilo que las está ejecutando. Esto permite comprobar que `fun1` y `fun2` no están siendo ejecutadas por el mismo hilo.

## Esperar la finalización de un hilo

Cuando se crea un hilo con `std::thread`, el programa principal debe esperar su finalización usando `join()`.

La idea práctica para estos ejemplos es:

```text
Si se crea un hilo con std::thread, luego se debe llamar a join().
```

Si no se usa `join()`, el programa puede terminar de forma incorrecta o llamar a `std::terminate`, porque el objeto `std::thread` se destruye mientras el hilo todavía está activo.

Por esta razón, todos los ejemplos siguientes crearán hilos y luego esperarán su finalización con `join()`.

# Ejemplos

## Suma de vectores

La suma de vectores es un ejemplo clásico para introducir paralelismo de datos. Si se tienen dos vectores `v1` y `v2`, se desea obtener un tercer vector `v3` tal que:

```text
v3[i] = v1[i] + v2[i]
```

El trabajo puede dividirse entre varios hilos. Cada hilo se encarga de una parte del vector.

En este ejemplo se usa una estructura llamada `ThreadInfo` para guardar la información que necesita cada hilo: su identificador, el rango de índices que debe procesar y los vectores con los que trabajará.

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <cstdlib>
#include <time.h>

using namespace std;

struct ThreadInfo
{
    int id;
    int start;
    int end;
    const vector<float>* v1;
    const vector<float>* v2;
    vector<float>* v3;
};

double calcular_segundos(struct timespec ti, struct timespec tf)
{
    double segundos = tf.tv_sec - ti.tv_sec;
    double nanosegundos = tf.tv_nsec - ti.tv_nsec;

    return segundos + nanosegundos / 1000000000.0;
}

void init_vector(vector<float>& v)
{
    for (int i = 0; i < v.size(); i++)
    {
        v[i] = i;
    }
}

void vector_sum(ThreadInfo info)
{
    struct timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    for (int i = info.start; i < info.end; i++)
    {
        (*info.v3)[i] = (*info.v1)[i] + (*info.v2)[i];
    }

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Hilo " << info.id << ": "
         << calcular_segundos(ti, tf) << " segundos" << endl;
}

void parallel_vector_sum(const vector<float>& v1,
                         const vector<float>& v2,
                         vector<float>& v3,
                         int num_threads)
{
    int tam = v1.size();
    int bloque = tam / num_threads;

    vector<thread> threads;

    for (int i = 0; i < num_threads; i++)
    {
        int start = i * bloque;
        int end;

        if (i == num_threads - 1)
        {
            end = tam;
        }
        else
        {
            end = start + bloque;
        }

        ThreadInfo info;
        info.id = i;
        info.start = start;
        info.end = end;
        info.v1 = &v1;
        info.v2 = &v2;
        info.v3 = &v3;

        threads.push_back(thread(vector_sum, info));
    }

    for (int i = 0; i < num_threads; i++)
    {
        threads[i].join();
    }
}

int main(int argc, char* argv[])
{
    if (argc != 3)
    {
        cout << "Uso: " << argv[0] << " <tam> <num_threads>" << endl;
        return 1;
    }

    int tam = atoi(argv[1]);
    int num_threads = atoi(argv[2]);

    if (tam <= 0 || num_threads <= 0)
    {
        cout << "El tamaño y el número de hilos deben ser positivos." << endl;
        return 1;
    }

    if (num_threads > tam)
    {
        num_threads = tam;
    }

    vector<float> v1(tam);
    vector<float> v2(tam);
    vector<float> v3(tam);

    init_vector(v1);
    init_vector(v2);

    struct timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    parallel_vector_sum(v1, v2, v3, num_threads);

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Tiempo total: " << calcular_segundos(ti, tf)
         << " segundos" << endl;

    return 0;
}
```

Para compilar:

```shell
g++ suma_vectores_threads.cpp -o suma_vectores_threads -pthread
```

Ejemplo de ejecución:

```shell
./suma_vectores_threads 10000000 4
```

En este ejemplo, el vector se divide en bloques. Si se usan cuatro hilos, cada hilo procesa aproximadamente una cuarta parte del vector.

La instrucción:

```cpp
threads.push_back(thread(vector_sum, info));
```

crea un nuevo hilo y le indica que debe ejecutar la función `vector_sum` usando como argumento la variable `info`.

Luego:

```cpp
threads[i].join();
```

hace que el programa principal espere a que cada hilo termine.

## Producto punto

El producto punto de dos vectores se define como:

```text
resultado = v1[0] * v2[0] + v1[1] * v2[1] + ... + v1[n-1] * v2[n-1]
```

Este cálculo también puede dividirse entre varios hilos. Cada hilo calcula una suma parcial y luego el programa principal suma los resultados parciales.

En este ejemplo, cada hilo debe escribir un resultado parcial. Por esa razón, la función `partial_dot_product` recibe un puntero a `ThreadInfo`. Así puede modificar el campo `partial_result` correspondiente a su hilo.

```cpp
#include <iostream>
#include <vector>
#include <thread>
#include <cstdlib>
#include <time.h>

using namespace std;

struct ThreadInfo
{
    int id;
    int start;
    int end;
    const vector<double>* v1;
    const vector<double>* v2;
    double partial_result;
};

double calcular_segundos(struct timespec ti, struct timespec tf)
{
    double segundos = tf.tv_sec - ti.tv_sec;
    double nanosegundos = tf.tv_nsec - ti.tv_nsec;

    return segundos + nanosegundos / 1000000000.0;
}

void init_vector(vector<double>& v)
{
    for (int i = 0; i < v.size(); i++)
    {
        v[i] = i;
    }
}

void partial_dot_product(ThreadInfo* info)
{
    struct timespec ti, tf;
    double suma = 0.0;

    clock_gettime(CLOCK_REALTIME, &ti);

    for (int i = info->start; i < info->end; i++)
    {
        suma += (*(info->v1))[i] * (*(info->v2))[i];
    }

    info->partial_result = suma;

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Hilo " << info->id << ": "
         << calcular_segundos(ti, tf) << " segundos" << endl;
}

double parallel_dot_product(const vector<double>& v1,
                            const vector<double>& v2,
                            int num_threads)
{
    int tam = v1.size();
    int bloque = tam / num_threads;

    vector<thread> threads;
    vector<ThreadInfo> info(num_threads);

    for (int i = 0; i < num_threads; i++)
    {
        int start = i * bloque;
        int end;

        if (i == num_threads - 1)
        {
            end = tam;
        }
        else
        {
            end = start + bloque;
        }

        info[i].id = i;
        info[i].start = start;
        info[i].end = end;
        info[i].v1 = &v1;
        info[i].v2 = &v2;
        info[i].partial_result = 0.0;

        threads.push_back(thread(partial_dot_product, &info[i]));
    }

    for (int i = 0; i < num_threads; i++)
    {
        threads[i].join();
    }

    double resultado = 0.0;

    for (int i = 0; i < num_threads; i++)
    {
        resultado += info[i].partial_result;
    }

    return resultado;
}

int main(int argc, char* argv[])
{
    if (argc != 3)
    {
        cout << "Uso: " << argv[0] << " <tam> <num_threads>" << endl;
        return 1;
    }

    int tam = atoi(argv[1]);
    int num_threads = atoi(argv[2]);

    if (tam <= 0 || num_threads <= 0)
    {
        cout << "El tamaño y el número de hilos deben ser positivos." << endl;
        return 1;
    }

    if (num_threads > tam)
    {
        num_threads = tam;
    }

    vector<double> v1(tam);
    vector<double> v2(tam);

    init_vector(v1);
    init_vector(v2);

    struct timespec ti, tf;

    clock_gettime(CLOCK_REALTIME, &ti);

    double resultado = parallel_dot_product(v1, v2, num_threads);

    clock_gettime(CLOCK_REALTIME, &tf);

    cout << "Resultado: " << resultado << endl;
    cout << "Tiempo total: " << calcular_segundos(ti, tf)
         << " segundos" << endl;

    return 0;
}
```

Para compilar:

```shell
g++ producto_punto_threads.cpp -o producto_punto_threads -pthread
```

Ejemplo de ejecución:

```shell
./producto_punto_threads 10000000 4
```

En este ejemplo, cada hilo calcula una parte del producto punto. El resultado parcial de cada hilo se guarda en el campo `partial_result`. Después de que todos los hilos terminan, el programa principal suma esos resultados parciales.

Este ejemplo es útil para mostrar que no siempre basta con dividir el trabajo. También se necesita una etapa final donde se combinan los resultados calculados por cada hilo.

# Comentarios finales

Los puntos más importantes son:

* un programa secuencial ejecuta una función después de otra;
* si una función no termina, el programa no llega a la siguiente función;
* `std::thread` permite crear un nuevo hilo de ejecución;
* el hilo principal también es un hilo;
* `join()` permite esperar a que un hilo termine;
* los hilos de un mismo proceso comparten memoria;
* si varios hilos modifican datos compartidos, pueden aparecer condiciones de carrera;
* el paralelismo real depende de la cantidad de núcleos disponibles y de cómo el sistema operativo planifique los hilos;
* el tiempo de ejecución puede medirse con `clock_gettime(CLOCK_REALTIME, &ti)` antes y después de la sección de código que se desea analizar.

Para analizar el comportamiento de los programas se recomienda ejecutar los ejemplos con distintos tamaños de vectores y diferente número de hilos. También se pueden usar herramientas de Linux como:

```shell
htop
```

para observar el uso de los núcleos, o:

```shell
time ./suma_vectores_threads 10000000 4
```

para medir el tiempo total de ejecución desde la terminal.
