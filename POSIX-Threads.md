# Contenidos

* ## [Introducción](#introducción-1)
    * [Beneficios](#beneficios)
* ## [Funciones y conceptos básicos en C++](#funciones-y-conceptos-básicos-en-c-1)
* ## [Ejemplos](#ejemplos-1)
    * [Suma de vectores](#suma-de-vectores)
    * [Producto punto](#producto-punto)

# Introducción

Los **threads**, o **hilos de ejecución**, permiten que un programa tenga múltiples flujos de trabajo ejecutándose de forma concurrente o paralela. Un _thread_ se compone de un identificador, un contador de programa, un conjunto de registros y una pila o _stack_. 

Los hilos que pertenecen a un mismo proceso comparten varios recursos, como el segmento de código, las variables globales, la memoria dinámica y los archivos abiertos. Sin embargo, cada hilo tiene su propia pila de ejecución. Por lo tanto, cada hilo puede ejecutar una función distinta, pero también puede acceder a datos compartidos del programa.

En C++, la forma estándar de crear hilos es mediante la clase `std::thread`, disponible en la cabecera `<thread>`. Esta clase permite ejecutar una función en un hilo independiente del flujo principal del programa.

[↑](#contenidos)

## Beneficios

* **Capacidad de respuesta:**
  usar varios hilos permite que un programa continúe ejecutándose incluso si una parte está bloqueada o realizando una operación extensa.

* **Compartir recursos:**
  los hilos de un mismo proceso comparten memoria y otros recursos. Esto permite que varios hilos trabajen sobre los mismos datos, aunque se debe tener cuidado con el acceso concurrente.

* **Menor costo que crear procesos:**
  crear un proceso completo suele ser más costoso que crear un hilo, porque cada proceso tiene su propio espacio de memoria.

* **Uso de arquitecturas multicore:**
  en procesadores con varios núcleos, diferentes hilos pueden ejecutarse simultáneamente en distintos núcleos físicos.

[↑](#contenidos)

# Funciones y conceptos básicos en C++

En C++ moderno, los hilos se manejan principalmente con la cabecera:

```cpp
#include <thread>
```

También se suele usar:

```cpp
#include <chrono>
```

para manejar pausas de tiempo, y:

```cpp
#include <iostream>
```

para mostrar mensajes en pantalla.

## 1. Programa secuencial

Imagine que se tienen dos funciones que deben ejecutar una tarea de forma permanente.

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
        std::this_thread::sleep_for(std::chrono::seconds(1));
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

Si se compila y ejecuta este programa, se observará que `fun2` nunca se ejecuta. Esto ocurre porque `fun1` tiene un ciclo infinito. El programa queda atrapado ejecutando `fun1` y nunca llega a la llamada de `fun2`.

Para compilar:

```shell
g++ ejemplo_secuencial.cpp -o ejemplo_secuencial
```

[↑](#contenidos)

## 2. Crear un hilo con `std::thread`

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

En este caso, `fun1` se ejecuta en un hilo independiente, mientras que el hilo principal ejecuta `fun2`.

Para compilar:

```shell
g++ ejemplo_thread.cpp -o ejemplo_thread -pthread
```

La opción `-pthread` indica al compilador y al enlazador que el programa usará soporte para hilos.

[↑](#contenidos)

## 3. Identificar un hilo con `std::this_thread::get_id()`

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

En este programa, `fun1` muestra el identificador del hilo que la está ejecutando.

[↑](#contenidos)

## 4. Esperar un hilo con `join()`

Cuando un programa crea un hilo, el programa principal puede terminar antes de que ese hilo termine su trabajo. Para evitar eso se usa `join()`.

La función:

```cpp
t1.join();
```

hace que el programa espere hasta que el hilo `t1` termine.

El siguiente ejemplo muestra qué ocurre cuando no se usa `join()` de forma adecuada.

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

En este caso, el hilo principal ejecuta `fun2`. Luego, mediante `t1.join()`, espera a que el hilo `t1` termine la ejecución de `fun1`.

Para compilar:

```shell
g++ ejemplo_join.cpp -o ejemplo_join -pthread
```

[↑](#contenidos)

## 5. Finalización de un hilo

En C++, una función ejecutada por un hilo termina cuando llega al final de la función o cuando ejecuta un `return`.

Por ejemplo:

```cpp
void tarea()
{
    std::cout << "Inicio de la tarea" << std::endl;
    std::cout << "Fin de la tarea" << std::endl;
}
```

Si esta función se ejecuta en un hilo, el hilo termina cuando la función `tarea` termina. Por eso, para los primeros ejemplos no es necesario usar una función especial de finalización.

[↑](#contenidos)

# Ejemplos

## Suma de vectores

La suma de vectores es un ejemplo clásico para introducir paralelismo. Si se tienen dos vectores `v1` y `v2`, se desea obtener un tercer vector `v3` tal que:

```text
v3[i] = v1[i] + v2[i]
```

El trabajo puede dividirse entre varios hilos. Cada hilo se encarga de una parte del vector.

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

        threads.emplace_back(vector_sum, info);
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
threads.emplace_back(vector_sum, info);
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

        threads.emplace_back(partial_dot_product, &info[i]);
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

En estos ejemplos se ha usado `std::thread` porque permite introducir programación con hilos en C++ sin depender directamente de la sintaxis de POSIX Threads. Internamente, en sistemas Linux, la implementación puede apoyarse en mecanismos del sistema operativo para crear y planificar hilos, pero para el estudiante el uso de `std::thread` resulta más directo.

Los puntos más importantes son:

* un programa secuencial ejecuta una función después de otra;
* un programa con hilos puede ejecutar varias funciones de forma concurrente;
* `std::thread` permite crear un hilo;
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

[↑](#contenidos)
