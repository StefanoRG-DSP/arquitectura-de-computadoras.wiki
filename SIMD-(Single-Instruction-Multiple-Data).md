# Unidad SIMD

Anteriormente se presentó brevemente el concepto **SIMD (Single Instruction, Multiple Data)** y el uso de los registros **XMM** para operaciones con números en punto flotante. En esta guía se revisarán instrucciones SIMD de la familia x86-64 y se mostrará su uso tanto desde lenguaje ensamblador como mediante **intrínsecas de C/C++**.

La idea central de SIMD es aplicar una misma operación sobre varios datos en paralelo. Por ejemplo, una suma escalar procesa un elemento por instrucción:

```cpp
c[i] = a[i] + b[i];
```

mientras que una instrucción SIMD puede sumar varios elementos almacenados en un registro vectorial mediante una sola instrucción.

> **Nota:** SIMD describe una forma de procesamiento de datos. SSE, AVX, AVX2 y AVX-512 son extensiones de la ISA x86-64 que proporcionan instrucciones y registros para realizar este tipo de operaciones.

# Registros SIMD

La arquitectura x86-64 dispone de registros vectoriales que permiten almacenar varios datos en un mismo registro. El número de elementos que puede almacenarse depende del ancho del registro y del tipo de dato.

| Extensión | Registros | Ancho | `float` de 32 bits | `double` de 64 bits |
|---|---|---:|---:|---:|
| SSE | XMM | 128 bits | 4 | 2 |
| AVX / AVX2 | YMM | 256 bits | 8 | 4 |
| AVX-512 | ZMM | 512 bits | 16 | 8 |

Por ejemplo, un registro **XMM** de 128 bits puede almacenar cuatro valores de tipo `float` o dos valores de tipo `double`.

```text
xmm0 (128 bits)

┌────────────┬────────────┬────────────┬────────────┐
│ float [3]  │ float [2]  │ float [1]  │ float [0]  │
└────────────┴────────────┴────────────┴────────────┘
       32           32           32           32 bits
```

Los registros XMM, YMM y ZMM pueden entenderse como vistas de distinto ancho del estado vectorial. Los 128 bits inferiores de `ymm0` corresponden a `xmm0`, y los 256 bits inferiores de `zmm0` corresponden a `ymm0`. Por ello, una operación sobre `xmm0` modifica también la parte inferior correspondiente de `ymm0` y `zmm0`, pero no implica modificar todos sus bits superiores.

# Instrucciones SIMD con SSE

La presentación de las instrucciones será breve. Se cubrirán las operaciones más comunes para vectores de números en punto flotante:

* Instrucciones de transferencia.
* Instrucciones aritméticas.
* Instrucciones de comparación.
* Instrucciones de reordenamiento (*shuffle*).
* Instrucciones lógicas.

Para una referencia detallada de las instrucciones x86 se puede revisar el siguiente [enlace](https://www.felixcloutier.com/x86/index.html).

> **Alineamiento:** instrucciones como `movaps` y `movapd` requieren que la dirección de memoria esté alineada a **16 bytes (128 bits)**. Cuando no se conoce o no se garantiza dicho alineamiento, pueden emplearse variantes no alineadas como `movups` y `movupd`.

## Instrucciones de transferencia para vectores de elementos en punto flotante

Estas instrucciones permiten transferir múltiples datos entre memoria y registros SIMD, o entre registros SIMD. La cantidad de datos transferidos depende del tipo de dato y del ancho del registro.

```asm
    movaps xmm0, [a]    ; cargar 4 floats desde a hacia xmm0
    movapd xmm1, [b]    ; cargar 2 doubles desde b hacia xmm1
    movaps xmm2, xmm0   ; copiar los 128 bits de xmm0 hacia xmm2
```

También pueden almacenarse los valores de un registro en memoria:

```asm
    movaps [c], xmm0    ; almacenar 4 floats desde xmm0 hacia c
```

## Instrucciones aritméticas para vectores de elementos en punto flotante

Estas instrucciones realizan una misma operación aritmética sobre varios elementos de forma paralela.

```asm
    movapd xmm0, [a]    ; cargar a[0] y a[1]
    movapd xmm1, [b]    ; cargar b[0] y b[1]
    addpd  xmm1, xmm0   ; xmm1 = {b[0] + a[0], b[1] + a[1]}
```

Algunas instrucciones frecuentes son:

```asm
    ; addps : suma de vectores de floats
    ; addpd : suma de vectores de doubles
    ; subps : resta de vectores de floats
    ; subpd : resta de vectores de doubles
    ; mulps : producto de vectores de floats
    ; mulpd : producto de vectores de doubles
    ; divps : división de vectores de floats
    ; divpd : división de vectores de doubles
```

El sufijo `ps` significa **packed single-precision** y el sufijo `pd` significa **packed double-precision**.

## Instrucciones de comparación para vectores de elementos en punto flotante

Las comparaciones SIMD se realizan elemento a elemento y producen máscaras que posteriormente pueden utilizarse en otras operaciones.

```asm
    ; cmpps : compara vectores de floats elemento a elemento
    ; cmppd : compara vectores de doubles elemento a elemento
```

## Instrucciones para reordenar vectores de elementos en punto flotante

Las instrucciones de tipo *shuffle* permiten seleccionar y reordenar elementos de los operandos de entrada utilizando un operando inmediato que actúa como máscara de selección.

```asm
    ; shufps : reordenamiento para vectores de floats
    ; shufpd : reordenamiento para vectores de doubles
```

Ejemplo gráfico:

![shufps_ejemplo](https://github.com/alexandrojim/iee240-learning-material/blob/master/imgsWiki/simd/reg_xmm.jpeg)

A partir de este caso pueden analizarse los siguientes ejemplos.

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 contiene u y xmm2 contiene v
    shufps xmm1, xmm2, 11001100b
    ; el nuevo contenido de xmm1 será el resultado del reordenamiento
```

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 contiene u y xmm2 contiene v
    shufps xmm1, xmm2, 01111001b
```

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 contiene u y xmm2 contiene v
    shufps xmm2, xmm1, 01111001b
```

```asm
    ; Reordenamiento utilizando el mismo registro como ambos operandos
    shufps xmm1, xmm1, 10001100b
```

> **Nota:** para interpretar exactamente el resultado de `shufps` se debe considerar el orden de los campos de 2 bits del operando inmediato y el orden de los elementos dentro del registro. Para evitar confusiones, conviene verificar los patrones de selección con la documentación de la instrucción.

## Instrucciones lógicas para vectores de elementos en punto flotante

Estas instrucciones realizan operaciones booleanas bit a bit sobre el contenido de los registros SIMD.

```asm
    ; andps : AND bit a bit para vectores de floats
    ; andpd : AND bit a bit para vectores de doubles
    ; orps  : OR bit a bit para vectores de floats
    ; orpd  : OR bit a bit para vectores de doubles
    ; xorps : XOR bit a bit para vectores de floats
    ; xorpd : XOR bit a bit para vectores de doubles
```

# Ejemplo 1: suma de vectores con XMM, YMM y ZMM en ensamblador

El siguiente ejemplo implementa la misma suma de vectores de `float` utilizando tres anchos SIMD diferentes:

| Implementación | Registro | Ancho | `float` procesados por iteración |
|---|---|---:|---:|
| SSE | XMM | 128 bits | 4 |
| AVX | YMM | 256 bits | 8 |
| AVX-512 | ZMM | 512 bits | 16 |

La operación que se desea realizar es:

```cpp
v3[i] = v1[i] + v2[i];
```

En todos los casos se utiliza la convención de llamadas **System V AMD64 ABI**, empleada normalmente en Linux x86-64. Los argumentos se reciben en:

```text
rdi -> v1
rsi -> v2
rdx -> v3
rcx -> N
```

Para simplificar el ejemplo se utilizarán instrucciones de transferencia no alineadas (`movups` y `vmovups`). De esta forma, los arreglos no necesitan estar alineados específicamente a 16, 32 o 64 bytes.

> **Importante:** las tres funciones asumen que `N` es múltiplo de 16. De esta manera, el mismo valor de `N` también es múltiplo de 8 y de 4.

El archivo `vector_sum_simd.asm` contiene las tres implementaciones.

## Versión SSE con registros XMM

```asm
global asmVecSumXMM
global asmVecSumYMM
global asmVecSumZMM

section .text

asmVecSumXMM:
    cmp     rcx, 0
    je      .done

.loop:
    movups  xmm0, [rdi]       ; cargar 4 floats de v1
    movups  xmm1, [rsi]       ; cargar 4 floats de v2
    addps   xmm0, xmm1        ; sumar 4 floats en paralelo
    movups  [rdx], xmm0       ; guardar 4 resultados en v3

    add     rdi, 16           ; 4 floats * 4 bytes
    add     rsi, 16
    add     rdx, 16
    sub     rcx, 4
    jnz     .loop

.done:
    ret
```

En cada iteración se procesan cuatro valores `float`:

```text
xmm0 -> 128 bits -> 4 floats
```

## Versión AVX con registros YMM

```asm
asmVecSumYMM:
    cmp     rcx, 0
    je      .done

.loop:
    vmovups ymm0, [rdi]       ; cargar 8 floats de v1
    vmovups ymm1, [rsi]       ; cargar 8 floats de v2
    vaddps  ymm0, ymm0, ymm1  ; sumar 8 floats en paralelo
    vmovups [rdx], ymm0       ; guardar 8 resultados en v3

    add     rdi, 32           ; 8 floats * 4 bytes
    add     rsi, 32
    add     rdx, 32
    sub     rcx, 8
    jnz     .loop

.done:
    ret
```

En cada iteración se procesan ocho valores `float`:

```text
ymm0 -> 256 bits -> 8 floats
```

Observe que las instrucciones AVX utilizan, en este caso, el prefijo `v`. Además, `vaddps` permite indicar explícitamente dos operandos de entrada y un operando de salida.

## Versión AVX-512 con registros ZMM

```asm
asmVecSumZMM:
    cmp     rcx, 0
    je      .done

.loop:
    vmovups zmm0, [rdi]       ; cargar 16 floats de v1
    vmovups zmm1, [rsi]       ; cargar 16 floats de v2
    vaddps  zmm0, zmm0, zmm1  ; sumar 16 floats en paralelo
    vmovups [rdx], zmm0       ; guardar 16 resultados en v3

    add     rdi, 64           ; 16 floats * 4 bytes
    add     rsi, 64
    add     rdx, 64
    sub     rcx, 16
    jnz     .loop

.done:
    ret
```

En cada iteración se procesan dieciséis valores `float`:

```text
zmm0 -> 512 bits -> 16 floats
```

La comparación directa permite observar que el algoritmo no cambia conceptualmente; lo que cambia es el ancho del registro y, por tanto, la cantidad de datos procesados por iteración.

```text
XMM :  4 floats por iteración
YMM :  8 floats por iteración
ZMM : 16 floats por iteración
```

Para ensamblar:

```shell
nasm -f elf64 vector_sum_simd.asm -o vector_sum_simd.o
```

> **Compatibilidad:** AVX y AVX-512 no están disponibles en todos los procesadores. Antes de ejecutar las versiones YMM o ZMM se debe verificar el soporte del procesador. En Linux puede utilizarse `lscpu` o revisar las banderas de `/proc/cpuinfo`.

## Comparación de resultados y tiempos de ejecución

El archivo `vector_sum_compare.cpp` compara la versión serial en C++ con las tres versiones en ensamblador.

```cpp
#include <iostream>
#include <cmath>
#include <chrono>
#include <iomanip>

extern "C" void asmVecSumXMM(float *v1, float *v2, float *v3, long N);
extern "C" void asmVecSumYMM(float *v1, float *v2, float *v3, long N);
extern "C" void asmVecSumZMM(float *v1, float *v2, float *v3, long N);

void cppVecSum(const float *v1, const float *v2, float *v3, long N);
bool comparar(const float *v1, const float *v2, long N);

int main()
{
    const long N = 1 << 24; // 2^24 elementos; es múltiplo de 16

    float *v1 = new float[N];
    float *v2 = new float[N];
    float *vCpp = new float[N];
    float *vSimd = new float[N];

    // En C se podría reservar memoria con malloc:
    // float *v1 = (float *)malloc(N * sizeof(float));

    for (long i = 0; i < N; ++i)
    {
        v1[i] = (float)i;          // En C++ moderno también puede usarse static_cast<float>(i)
        v2[i] = (float)(2 * i);
        vCpp[i] = 0.0f;
        vSimd[i] = 0.0f;
    }

    auto inicio = std::chrono::high_resolution_clock::now();

    cppVecSum(v1, v2, vCpp, N);

    auto fin = std::chrono::high_resolution_clock::now();

    double tiempoCpp =
        std::chrono::duration<double, std::milli>(fin - inicio).count();

    inicio = std::chrono::high_resolution_clock::now();

    asmVecSumXMM(v1, v2, vSimd, N);

    fin = std::chrono::high_resolution_clock::now();

    double tiempoXMM =
        std::chrono::duration<double, std::milli>(fin - inicio).count();

    bool correctoXMM = comparar(vCpp, vSimd, N);

    double tiempoYMM = 0.0;
    double tiempoZMM = 0.0;
    bool correctoYMM = false;
    bool correctoZMM = false;

    if (__builtin_cpu_supports("avx"))
    {
        inicio = std::chrono::high_resolution_clock::now();

        asmVecSumYMM(v1, v2, vSimd, N);

        fin = std::chrono::high_resolution_clock::now();

        tiempoYMM =
            std::chrono::duration<double, std::milli>(fin - inicio).count();

        correctoYMM = comparar(vCpp, vSimd, N);
    }

    if (__builtin_cpu_supports("avx512f"))
    {
        inicio = std::chrono::high_resolution_clock::now();

        asmVecSumZMM(v1, v2, vSimd, N);

        fin = std::chrono::high_resolution_clock::now();

        tiempoZMM =
            std::chrono::duration<double, std::milli>(fin - inicio).count();

        correctoZMM = comparar(vCpp, vSimd, N);
    }

    std::cout << std::fixed << std::setprecision(3);

    std::cout << "C++ serial: " << tiempoCpp << " ms\n";

    std::cout << "XMM: "
              << tiempoXMM << " ms | speedup = "
              << tiempoCpp / tiempoXMM << "x | "
              << (correctoXMM ? "resultado correcto" : "resultado incorrecto")
              << "\n";

    if (__builtin_cpu_supports("avx"))
    {
        std::cout << "YMM: "
                  << tiempoYMM << " ms | speedup = "
                  << tiempoCpp / tiempoYMM << "x | "
                  << (correctoYMM ? "resultado correcto" : "resultado incorrecto")
                  << "\n";
    }
    else
    {
        std::cout << "YMM: AVX no soportado por el procesador\n";
    }

    if (__builtin_cpu_supports("avx512f"))
    {
        std::cout << "ZMM: "
                  << tiempoZMM << " ms | speedup = "
                  << tiempoCpp / tiempoZMM << "x | "
                  << (correctoZMM ? "resultado correcto" : "resultado incorrecto")
                  << "\n";
    }
    else
    {
        std::cout << "ZMM: AVX-512 no soportado por el procesador\n";
    }

    delete[] v1;
    delete[] v2;
    delete[] vCpp;
    delete[] vSimd;

    return 0;
}

void cppVecSum(const float *v1, const float *v2, float *v3, long N)
{
    for (long i = 0; i < N; ++i)
    {
        v3[i] = v1[i] + v2[i];

        // Equivalencia con notación de punteros:
        // *(v3 + i) = *(v1 + i) + *(v2 + i);
    }
}

bool comparar(const float *v1, const float *v2, long N)
{
    for (long i = 0; i < N; ++i)
    {
        if (std::fabs(v1[i] - v2[i]) > 1e-5f)
            return false;
    }

    return true;
}
```

En este ejemplo, `new[]` se utiliza para mantener sencilla la reserva de memoria. En C, una reserva equivalente podría realizarse con `malloc`, mientras que en C++ moderno también pueden utilizarse contenedores como `std::vector`.

La palabra clave `auto` se utiliza únicamente en las mediciones para evitar escribir el tipo completo retornado por `std::chrono::high_resolution_clock::now()`.

La comprobación `__builtin_cpu_supports(...)` permite evitar la ejecución de instrucciones AVX o AVX-512 cuando el procesador no las soporta. Este mecanismo es propio de compiladores como GCC y Clang sobre x86.

Para generar el ejecutable:

```shell
g++ vector_sum_compare.cpp vector_sum_simd.o -O2 -fno-tree-vectorize -o vector_sum_compare
```

La opción `-fno-tree-vectorize` se utiliza en esta comparación para evitar que el compilador vectorice automáticamente la función serial `cppVecSum`. De esta forma, la comparación permite distinguir con mayor claridad la versión escalar de las versiones SIMD escritas explícitamente en ensamblador.

> **Importante:** utilizar un registro dos o cuatro veces más ancho no implica necesariamente obtener un tiempo dos o cuatro veces menor. La suma de vectores realiza muchas transferencias de memoria, por lo que el rendimiento puede estar limitado por el ancho de banda de memoria, la jerarquía de caché y las características del procesador. Además, algunas arquitecturas pueden modificar su frecuencia de operación al ejecutar instrucciones vectoriales de mayor ancho.

Se recomienda ejecutar cada implementación varias veces y comparar tiempos promedio, ya que una única medición puede verse afectada por procesos del sistema operativo, caché y otros factores.

# Intrínsecas SIMD en C/C++

Las **intrínsecas** (*intrinsics*) son funciones proporcionadas por el compilador que permiten expresar operaciones SIMD desde C o C++ sin escribir directamente cada instrucción en ensamblador.

Las intrínsecas ofrecen un nivel de abstracción intermedio:

```text
C/C++ escalar
      ↓
Vectorización automática del compilador
      ↓
Intrínsecas SIMD
      ↓
Instrucciones SSE / AVX / AVX2 / AVX-512
```

Para utilizar intrínsecas de la familia x86 normalmente se incluye:

```cpp
#include <immintrin.h>
```

Una intrínseca suele corresponder de forma cercana a una operación de la ISA, aunque el compilador conserva libertad para seleccionar las instrucciones finales y, en algunos casos, una intrínseca puede traducirse en más de una instrucción.

## Ejemplo 2: suma de vectores utilizando intrínsecas SSE

La siguiente función realiza la misma operación del ejemplo anterior, pero utiliza intrínsecas SSE en C++:

```cpp
#include <immintrin.h>

void sseVecSum(const float *v1, const float *v2, float *v3, long N)
{
    long i = 0;

    for (; i + 3 < N; i += 4)
    {
        __m128 a = _mm_loadu_ps(v1 + i); // v1 + i equivale a &v1[i]
        __m128 b = _mm_loadu_ps(v2 + i); // v2 + i equivale a &v2[i]
        __m128 c = _mm_add_ps(a, b);
        _mm_storeu_ps(v3 + i, c); // v3 + i equivale a &v3[i]
    }

    // Procesar los elementos restantes cuando N no sea múltiplo de 4.
    for (; i < N; ++i)
    {
        v3[i] = v1[i] + v2[i];
    }
}
```

En este código:

| Intrínseca | Operación | Datos procesados |
|---|---|---:|
| `_mm_loadu_ps` | cargar datos en un registro XMM | 4 `float` |
| `_mm_add_ps` | sumar dos registros XMM | 4 `float` |
| `_mm_storeu_ps` | almacenar un registro XMM | 4 `float` |

El sufijo `u` de `_mm_loadu_ps` y `_mm_storeu_ps` indica que la dirección de memoria puede estar **no alineada**. Esto facilita su uso con arreglos o contenedores cuya alineación no se controla explícitamente.

Por ejemplo:

```cpp
__m128 a = _mm_loadu_ps(v1 + i);
```

es conceptualmente equivalente a cargar:

```cpp
v1[i]
v1[i + 1]
v1[i + 2]
v1[i + 3]
```

en un único registro XMM.

# Extensiones SIMD de la arquitectura x86-64

La ISA x86-64 ha sido ampliada progresivamente mediante extensiones que incorporan nuevos registros e instrucciones SIMD.

| Extensión | Registros principales | Ancho | `float` procesados por registro |
|---|---|---:|---:|
| SSE | XMM | 128 bits | 4 |
| AVX | YMM | 256 bits | 8 |
| AVX2 | YMM | 256 bits | 8 |
| AVX-512 | ZMM | 512 bits | 16 |

AVX2 mantiene registros YMM de 256 bits. Su principal aporte respecto de AVX es ampliar de manera importante las operaciones SIMD disponibles para datos enteros. Para la suma de vectores de `float` mostrada en esta guía, AVX es suficiente.

## De SSE a AVX mediante intrínsecas

Una ventaja de las intrínsecas es que permiten observar con claridad la transición entre distintos anchos SIMD.

Con SSE:

```cpp
__m128 a = _mm_loadu_ps(v1 + i);
__m128 b = _mm_loadu_ps(v2 + i);
__m128 c = _mm_add_ps(a, b);
_mm_storeu_ps(v3 + i, c);
```

se procesan cuatro valores `float` simultáneamente.

Con AVX:

```cpp
__m256 a = _mm256_loadu_ps(v1 + i);
__m256 b = _mm256_loadu_ps(v2 + i);
__m256 c = _mm256_add_ps(a, b);
_mm256_storeu_ps(v3 + i, c);
```

se procesan ocho valores `float` simultáneamente.

Con AVX-512:

```cpp
__m512 a = _mm512_loadu_ps(v1 + i);
__m512 b = _mm512_loadu_ps(v2 + i);
__m512 c = _mm512_add_ps(a, b);
_mm512_storeu_ps(v3 + i, c);
```

se procesan dieciséis valores `float` simultáneamente.

La estructura del código es prácticamente la misma:

```text
SSE      -> __m128 ->  4 floats
AVX      -> __m256 ->  8 floats
AVX-512  -> __m512 -> 16 floats
```

## Ejemplo 3: suma de vectores utilizando intrínsecas AVX

```cpp
#include <immintrin.h>

void avxVecSum(const float *v1, const float *v2, float *v3, long N)
{
    long i = 0;

    for (; i + 7 < N; i += 8)
    {
        __m256 a = _mm256_loadu_ps(v1 + i);
        __m256 b = _mm256_loadu_ps(v2 + i);
        __m256 c = _mm256_add_ps(a, b);
        _mm256_storeu_ps(v3 + i, c);
    }

    // Procesar de forma escalar los elementos restantes.
    for (; i < N; ++i)
    {
        v3[i] = v1[i] + v2[i];
    }
}
```

Para compilar código que utiliza intrínsecas AVX:

```shell
g++ vector_sum_avx.cpp -O2 -mavx -o vector_sum_avx
```

## AVX-512

AVX-512 amplía el ancho vectorial hasta 512 bits mediante registros ZMM. Una función equivalente puede escribirse como:

```cpp
#include <immintrin.h>

void avx512VecSum(const float *v1, const float *v2, float *v3, long N)
{
    long i = 0;

    for (; i + 15 < N; i += 16)
    {
        __m512 a = _mm512_loadu_ps(v1 + i);
        __m512 b = _mm512_loadu_ps(v2 + i);
        __m512 c = _mm512_add_ps(a, b);
        _mm512_storeu_ps(v3 + i, c);
    }

    // Procesar de forma escalar los elementos restantes.
    for (; i < N; ++i)
    {
        v3[i] = v1[i] + v2[i];
    }
}
```

Para compilar:

```shell
g++ vector_sum_avx512.cpp -O2 -mavx512f -o vector_sum_avx512
```

> **Importante:** AVX-512 no está disponible en todos los procesadores x86-64. El código debe ejecutarse únicamente si el procesador reporta soporte para AVX-512F.

En Linux pueden revisarse las extensiones disponibles con:

```shell
lscpu
```

o:

```shell
grep -m1 flags /proc/cpuinfo
```

# Vectorización automática del compilador

El uso explícito de intrínsecas no es la única forma de aprovechar SIMD. Los compiladores modernos pueden **vectorizar automáticamente** determinados bucles cuando las condiciones lo permiten.

Por ejemplo:

```cpp
void cppVecSum(const float *v1, const float *v2, float *v3, long N)
{
    for (long i = 0; i < N; ++i)
    {
        v3[i] = v1[i] + v2[i];
    }
}
```

puede ser transformado por el compilador en instrucciones SIMD al utilizar niveles de optimización apropiados.

Por ejemplo:

```shell
g++ vector_sum.cpp -O3 -march=native -o vector_sum
```

`-O3` habilita optimizaciones agresivas y `-march=native` permite utilizar extensiones disponibles en el procesador donde se realiza la compilación.

> **Portabilidad:** un ejecutable generado con `-march=native` puede utilizar instrucciones que no estén disponibles en otro procesador. Por ello, mayor especialización para una CPU puede implicar menor portabilidad del binario.

Para inspeccionar el código generado puede utilizarse:

```shell
objdump -d -M intel vector_sum
```

De esta manera puede compararse:

```text
C++ serial
   ↓
compilador
   ↓
SSE / AVX / AVX2, si el compilador logra vectorizar el código
```

con el uso explícito de intrínsecas, donde el programador controla directamente las operaciones vectoriales principales.

# Problemas para aplicar SIMD en C++

En los siguientes problemas se recomienda implementar primero una versión serial y luego una versión SIMD utilizando **intrínsecas SSE o AVX**. Cuando se utilice SSE, un registro XMM procesa cuatro valores `float`; con AVX, un registro YMM procesa ocho.

Para las mediciones de tiempo en C++ puede utilizarse `std::chrono`.

## Problema 1: producto punto y decisión por umbral

Se tienen dos arreglos `A` y `B` de tipo `float`, ambos de tamaño `N`. Se desea calcular el producto punto entre ambos vectores y decidir si el resultado supera un umbral dado.

```cpp
resultado = A[0]*B[0] + A[1]*B[1] + ... + A[N-1]*B[N-1];
```

Equivalencia utilizando aritmética de punteros:

```cpp
A[i] == *(A + i)
B[i] == *(B + i)
```

Usar:

```cpp
const long N = 1 << 24;
const float umbral = 1.0e8f;
```

### Incisos

a) Implementar una función serial en C++ que reciba `A`, `B` y `N`, y retorne el producto punto.

b) Implementar una función utilizando intrínsecas SIMD que calcule el mismo producto punto procesando varios elementos por iteración.

c) Considerar el caso en que `N` no sea múltiplo exacto del número de elementos procesados por el registro SIMD. Implementar el tratamiento escalar de los elementos restantes.

d) Comparar el resultado de la versión serial y la versión SIMD. Considerar una tolerancia numérica debido al distinto orden de las operaciones de suma.

e) Medir el tiempo de ejecución de ambas versiones y calcular el *speedup*:

```cpp
speedup = tiempo_serial / tiempo_simd;
```

f) Repetir la implementación SIMD utilizando AVX y, si el procesador lo soporta, AVX-512. Comparar los tiempos obtenidos con la versión SSE.

g) Usar el resultado para decidir si:

```cpp
resultado >= umbral
```

h) Implementar una versión equivalente en Python y comparar sus resultados y tiempos de ejecución con las versiones codificadas en C++ serial y SIMD. Calcular el *speedup* correspondiente.

---

## Problema 2: filtro de promedio móvil

Se tiene una señal discreta almacenada en un arreglo `x` de tipo `float` y tamaño `N`. Se desea aplicar un filtro de promedio móvil de 4 muestras:

```cpp
y[i] = 0.25f*x[i] + 0.25f*x[i+1] + 0.25f*x[i+2] + 0.25f*x[i+3];
```

La salida `y` tendrá tamaño `N - 3`.

Usar:

```cpp
const long N = 1 << 24;
```

### Incisos

a) Implementar una versión serial en C++ que calcule todos los valores de `y`.

b) Implementar una versión utilizando intrínsecas SIMD que calcule varios valores de `y` por iteración.

c) Inicializar la señal `x` con valores conocidos, por ejemplo:

```cpp
x[i] = (float)(i % 100);
```

En C++ moderno también puede escribirse la conversión de forma explícita como:

```cpp
x[i] = static_cast<float>(i % 100);
```

Ambas formas producen, para este caso, la conversión del resultado entero a `float`.

d) Verificar que ambas versiones produzcan resultados equivalentes dentro de una tolerancia numérica apropiada.

e) Medir el tiempo de ejecución de la versión serial en C++ y de la versión SIMD, y calcular el *speedup* obtenido.

f) Inspeccionar el código generado por el compilador para la versión serial compilada con `-O3` y determinar si se produjo vectorización automática.

g) Modificar el tamaño de la ventana a 8 muestras:

```cpp
y[i] = (x[i] + x[i+1] + ... + x[i+7]) / 8.0f;
```

h) Analizar si al aumentar el tamaño de la ventana mejora, empeora o se mantiene el beneficio de SIMD.

i) Implementar una versión equivalente en Python y comparar sus resultados y tiempos de ejecución con las versiones codificadas en C++ serial y SIMD. Calcular el *speedup* correspondiente.

---

## Problema 3: búsqueda del punto 2D más cercano

Se tiene un conjunto de `N` puntos en 2D almacenados en dos arreglos separados:

```cpp
x[i]
y[i]
```

También se tiene un punto de referencia:

```cpp
const float x0 = 50.0f;
const float y0 = 50.0f;
```

Se desea encontrar el índice del punto más cercano al punto de referencia. Para evitar calcular raíces cuadradas, utilizar la distancia al cuadrado:

```cpp
distancia[i] = (x[i] - x0)*(x[i] - x0)
             + (y[i] - y0)*(y[i] - y0);
```

> En C/C++, el operador `^` no representa potencia; corresponde a la operación XOR bit a bit. Por ello, el cuadrado debe escribirse mediante multiplicación o utilizando una función apropiada.

Usar:

```cpp
const long N = 1 << 24;
```

### Incisos

a) Implementar una versión serial en C++ que recorra todos los puntos y encuentre la menor distancia.

b) Hacer que la función permita obtener tanto la menor distancia encontrada como el índice del punto correspondiente. Puede utilizarse una estructura sencilla o parámetros por referencia.

c) Implementar una versión utilizando intrínsecas SIMD para calcular varias distancias al cuadrado por iteración.

d) En la versión SIMD, mantener mínimos parciales y posteriormente realizar una reducción para obtener el mínimo global.

e) Considerar el caso en que `N` no sea múltiplo exacto del número de elementos procesados por SIMD.

f) Comparar el índice y la distancia obtenidos por la versión serial y la versión SIMD.

g) Medir el tiempo de ejecución de ambas versiones y calcular el *speedup*.

h) Implementar una versión equivalente en Python y comparar sus resultados y tiempos de ejecución con las versiones codificadas en C++ serial y SIMD. Calcular el *speedup* correspondiente.
