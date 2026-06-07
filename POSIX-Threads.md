# Contenidos

* ## [Introducción](#introducción-1)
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

[↑](#contenidos)

## Beneficios

* **Capacidad de respuesta:**
  un programa con varios hilos puede continuar ejecutándose incluso si una parte está bloqueada o realizando una tarea extensa.

* **Compartir recursos:**
  los hilos de un mismo proceso comparten memoria. Esto permite que varios hilos trabajen sobre los mismos datos, aunque se debe tener cuidado con el acceso concurrente.

* **Menor costo que crear procesos:**
  crear un hilo suele ser menos costoso que crear un proceso completo, porque los hilos comparten el espacio de memoria del proceso.

* **Uso de arquitecturas multicore:**
  si el sistema tiene varios núcleos, el sistema operativo puede planificar diferentes hilos en diferentes núcleos físicos.

# Conceptos básicos de hilos en C++

Antes de crear hilos, es importante observar qué ocurre en un programa secuencial. Un programa secuencial ejecuta una instrucción después de otra. Si una función nunca termina, el programa nunca llega a la siguiente función.

## Programa secuencial

Imagine que se tienen dos funciones que realizan una tarea de forma permanente.

```cpp
#include <iostream>
#include <unistd.h>

void fun1()
{
    int i = 0;

    while (true)
    {
        sleep(1);
        std::cout << "fun1 iteración " << i << std::endl;
        i++;
    }
}

void fun2()
{
    int i = 0;

    while (true)
    {
        sleep(1);
        std::cout << "fun2 iteración " << i << std::endl;
        i++;
    }
}

int main()
{
    fun1();
    fun2();

    return 0;
}
```

Para compilar:

```shell
g++ ejemplo_secuencial.cpp -o ejemplo_secuencial
```

Si se ejecuta este programa, se observará que `fun2` nunca se ejecuta. Esto ocurre porque `fun1` contiene un ciclo infinito. Como el programa es secuencial, primero intenta ejecutar `fun1`. Como `fun1` nunca termina, el programa nunca llega a la llamada de `fun2`.

Este ejemplo muestra la necesidad de tener más de un flujo de ejecución cuando se quiere que dos tareas avancen al mismo tiempo.

[↑](#contenidos)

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

El ejemplo anterior puede modificarse de la siguiente manera:

```cpp
#include <iostream>
#include <thread>
#include <chrono>

void fun1()
{
    int i = 0;

    while (true)
    {
        std::this_thread::sleep_for(std::chrono::seconds(1));
        std::cout << "fun1 iteración " << i << std::endl;
        i++;
    }
}

void fun2()
{
    int i = 0;

    while (true)
    {
        std::this_thread::sleep_for(std::chrono::seconds(2));
        std::cout << "fun2 iteración " << i << std::endl;
        i++;
    }
}

int main()
{
    std::thread t1(fun1);

    fun2();

    return 0;
}
```

Para compilar:

```shell
g++ ejemplo_thread.cpp -o ejemplo_thread -pthread
```

En este programa, `fun1` se ejecuta en el hilo `t1`, mientras que el hilo principal ejecuta `fun2`.

La opción `-pthread` indica que el programa usará soporte para hilos.

En este segundo ejemplo aparece también:

```cpp
std::this_thread::sleep_for(std::chrono::seconds(1));
```

Esta instrucción detiene temporalmente el hilo actual durante un segundo. Se usa aquí solo para que la salida en pantalla sea más fácil de observar.

[↑](#contenidos)

## Identificador de un hilo

Cada hilo tiene un identificador. En C++ se puede obtener el identificador del hilo actual usando:

```cpp
std::this_thread::get_id()
```

Por ejemplo:

```cpp
#include <iostream>
#include <thread>
#include <chrono>

void fun1()
{
    int i = 0;

    while (true)
    {
        std::this_thread::sleep_for(std::chrono::seconds(1));

        std::cout << "Saludos del hilo "
                  << std::this_thread::get_id()
                  << " en su iteración " << i << std::endl;

        i++;
    }
}

void fun2()
{
    int i = 0;

    while (true)
    {
        std::this_thread::sleep_for(std::chrono::seconds(2));
        std::cout << "fun2 iteración " << i << std::endl;
        i++;
    }
}

int main()
{
    std::thread t1(fun1);

    fun2();

    return 0;
}
```

En este caso, `fun1` imprime el identificador del hilo que la está ejecutando. Esto permite comprobar que esa función no está siendo ejecutada por el hilo principal, sino por otro hilo.

[↑](#contenidos)

## Esperar la finalización de un hilo

Los ejemplos anteriores usan ciclos infinitos. Para estudiar la finalización de un hilo, conviene modificar las funciones para que terminen después de cierto número de iteraciones.

```cpp
#include <iostream>
#include <thread>
#include <chrono>

void fun1()
{
    int i = 0;

    while (i < 10)
    {
        std::this_thread::sleep_for(std::chrono::seconds(1));

        std::cout << "Saludos del hilo "
                  << std::this_thread::get_id()
                  << " en su iteración " << i << std::endl;

        i++;
    }
}

void fun2()
{
    int i = 0;

    while (i < 2)
    {
        std::this_thread::sleep_for(std::chrono::seconds(2));
        std::cout << "fun2 iteración " << i << std::endl;
        i++;
    }
}

int main()
{
    std::thread t1(fun1);

    fun2();

    t1.join();

    return 0;
}
```

Para compilar:

```shell
g++ ejemplo_join.cpp -o ejemplo_join -pthread
```

La instrucción:

```cpp
t1.join();
```

hace que el hilo principal espere hasta que el hilo `t1` termine. En este caso, el programa principal ejecuta `fun2`, y luego espera a que `fun1` termine sus diez iteraciones.

Si un hilo fue creado con `std::thread` y todavía está activo, debe ser esperado con `join()` antes de que el objeto `std::thread` sea destruido. Para estos ejemplos introductorios, la regla práctica es:

```text
Si se crea un hilo con std::thread, luego se debe llamar a join().
```

[↑](#contenidos)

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
#include <chrono>
#include <cstdlib>

struct ThreadInfo
{
    int id;
    int start;
    int end;
    const std::vector<float>* v1;
    const std::vector<float>* v2;
    std::vector<float>* v3;
};

void init_vector(std::vector<float>& v)
{
    for (int i = 0; i < static_cast<int>(v.size()); i++)
    {
        v[i] = static_cast<float>(i);
    }
}

void vector_sum(ThreadInfo info)
{
    auto inicio = std::chrono::high_resolution_clock::now();

    for (int i = info.start; i < info.end; i++)
    {
        (*info.v3)[i] = (*info.v1)[i] + (*info.v2)[i];
    }

    auto fin = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> tiempo = fin - inicio;

    std::cout << "Hilo " << info.id
              << ": " << tiempo.count() << " segundos" << std::endl;
}

void parallel_vector_sum(const std::vector<float>& v1,
                         const std::vector<float>& v2,
                         std::vector<float>& v3,
                         int num_threads)
{
    int tam = static_cast<int>(v1.size());
    int bloque = tam / num_threads;

    std::vector<std::thread> threads;

    for (int i = 0; i < num_threads; i++)
    {
        int start = i * bloque;
        int end = (i == num_threads - 1) ? tam : start + bloque;

        ThreadInfo info;
        info.id = i;
        info.start = start;
        info.end = end;
        info.v1 = &v1;
        info.v2 = &v2;
        info.v3 = &v3;

        threads.push_back(std::thread(vector_sum, info));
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
        std::cout << "Uso: " << argv[0] << " <tam> <num_threads>" << std::endl;
        return 1;
    }

    int tam = std::atoi(argv[1]);
    int num_threads = std::atoi(argv[2]);

    if (tam <= 0 || num_threads <= 0)
    {
        std::cout << "El tamaño y el número de hilos deben ser positivos." << std::endl;
        return 1;
    }

    if (num_threads > tam)
    {
        num_threads = tam;
    }

    std::vector<float> v1(tam);
    std::vector<float> v2(tam);
    std::vector<float> v3(tam);

    init_vector(v1);
    init_vector(v2);

    auto inicio = std::chrono::high_resolution_clock::now();

    parallel_vector_sum(v1, v2, v3, num_threads);

    auto fin = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> tiempo = fin - inicio;

    std::cout << "Tiempo total: " << tiempo.count() << " segundos" << std::endl;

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
threads.push_back(std::thread(vector_sum, info));
```

crea un nuevo hilo y le indica que debe ejecutar la función `vector_sum` usando como argumento la variable `info`.

Luego:

```cpp
threads[i].join();
```

hace que el programa principal espere a que cada hilo termine.

[↑](#contenidos)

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
#include <chrono>
#include <cstdlib>

struct ThreadInfo
{
    int id;
    int start;
    int end;
    const std::vector<double>* v1;
    const std::vector<double>* v2;
    double partial_result;
};

void init_vector(std::vector<double>& v)
{
    for (int i = 0; i < static_cast<int>(v.size()); i++)
    {
        v[i] = static_cast<double>(i);
    }
}

void partial_dot_product(ThreadInfo* info)
{
    auto inicio = std::chrono::high_resolution_clock::now();

    double suma = 0.0;

    for (int i = info->start; i < info->end; i++)
    {
        suma += (*(info->v1))[i] * (*(info->v2))[i];
    }

    info->partial_result = suma;

    auto fin = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> tiempo = fin - inicio;

    std::cout << "Hilo " << info->id
              << ": " << tiempo.count() << " segundos" << std::endl;
}

double parallel_dot_product(const std::vector<double>& v1,
                            const std::vector<double>& v2,
                            int num_threads)
{
    int tam = static_cast<int>(v1.size());
    int bloque = tam / num_threads;

    std::vector<std::thread> threads;
    std::vector<ThreadInfo> info(num_threads);

    for (int i = 0; i < num_threads; i++)
    {
        int start = i * bloque;
        int end = (i == num_threads - 1) ? tam : start + bloque;

        info[i].id = i;
        info[i].start = start;
        info[i].end = end;
        info[i].v1 = &v1;
        info[i].v2 = &v2;
        info[i].partial_result = 0.0;

        threads.push_back(std::thread(partial_dot_product, &info[i]));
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
        std::cout << "Uso: " << argv[0] << " <tam> <num_threads>" << std::endl;
        return 1;
    }

    int tam = std::atoi(argv[1]);
    int num_threads = std::atoi(argv[2]);

    if (tam <= 0 || num_threads <= 0)
    {
        std::cout << "El tamaño y el número de hilos deben ser positivos." << std::endl;
        return 1;
    }

    if (num_threads > tam)
    {
        num_threads = tam;
    }

    std::vector<double> v1(tam);
    std::vector<double> v2(tam);

    init_vector(v1);
    init_vector(v2);

    auto inicio = std::chrono::high_resolution_clock::now();

    double resultado = parallel_dot_product(v1, v2, num_threads);

    auto fin = std::chrono::high_resolution_clock::now();
    std::chrono::duration<double> tiempo = fin - inicio;

    std::cout << "Resultado: " << resultado << std::endl;
    std::cout << "Tiempo total: " << tiempo.count() << " segundos" << std::endl;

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

[↑](#contenidos)

# Comentarios finales

Los puntos más importantes son:

* un programa secuencial ejecuta una función después de otra;
* si una función no termina, el programa no llega a la siguiente función;
* `std::thread` permite crear un nuevo hilo de ejecución;
* el hilo principal también es un hilo;
* `join()` permite esperar a que un hilo termine;
* los hilos de un mismo proceso comparten memoria;
* si varios hilos modifican datos compartidos, pueden aparecer condiciones de carrera;
* el paralelismo real depende de la cantidad de núcleos disponibles y de cómo el sistema operativo planifique los hilos.

Para analizar el comportamiento de los programas se recomienda ejecutar los ejemplos con distintos tamaños de vectores y diferente número de hilos. También se pueden usar herramientas de Linux como:

```shell
htop
```

para observar el uso de los núcleos, o:

```shell
time ./suma_vectores_threads 10000000 4
```

para medir el tiempo total de ejecución.

