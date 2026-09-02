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

Los registros YMM y ZMM amplían el estado vectorial disponible. En particular, los 128 bits inferiores de un registro YMM corresponden al estado XMM asociado, y los 256 bits inferiores de un registro ZMM corresponden al estado YMM asociado.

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

# Ejemplo 1: suma de vectores con SSE en ensamblador

El siguiente ejemplo suma dos vectores de `float` utilizando registros XMM. Cada iteración procesa cuatro elementos, ya que un registro XMM puede almacenar cuatro `float` de 32 bits.

El archivo `vector_sum_sse.asm` contiene:

```asm
global asmVecSum
section .text

asmVecSum:
    cmp     rcx, 0
    je      done

next:
    movaps  xmm0, [rdi]    ; xmm0 = {v1[i], ..., v1[i+3]}
    movaps  xmm1, [rsi]    ; xmm1 = {v2[i], ..., v2[i+3]}
    addps   xmm0, xmm1     ; sumar 4 floats en paralelo
    movaps  [rdx], xmm0    ; guardar 4 resultados

    add     rdi, 16        ; avanzar 4 floats: 4 * 4 bytes
    add     rsi, 16
    add     rdx, 16
    sub     rcx, 4
    jnz     next

done:
    ret
```

El código utiliza la convención de llamadas **System V AMD64 ABI**, empleada normalmente en Linux x86-64. Los argumentos se reciben en:

```text
rdi -> v1
rsi -> v2
rdx -> v3
rcx -> N
```

> **Importante:** este ejemplo asume que `N` es múltiplo de 4 y que `v1`, `v2` y `v3` están alineados a 16 bytes, porque se utiliza `movaps`.

Para ensamblar:

```shell
nasm -f elf64 vector_sum_sse.asm -o vector_sum_sse.o
```

El archivo `vector_sum.cpp` puede utilizarse para comparar una versión serial en C++ con la versión SIMD en ensamblador:

```cpp
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <iomanip>
#include <cstddef>

extern "C" void asmVecSum(float *v1, float *v2, float *v3, long N);

void cppVecSum(const float *v1, const float *v2, float *v3, long N);

int main()
{
    constexpr long N = 1024; // debe ser múltiplo de 4 para este ejemplo ASM

    float *v1   = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));
    float *v2   = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));
    float *vCpp = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));
    float *vAsm = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));

    if (v1 == nullptr || v2 == nullptr || vCpp == nullptr || vAsm == nullptr)
    {
        std::cerr << "Error reservando memoria\n";
        std::free(v1);
        std::free(v2);
        std::free(vCpp);
        std::free(vAsm);
        return 1;
    }

    for (long i = 0; i < N; ++i)
    {
        v1[i] = static_cast<float>(i);
        v2[i] = static_cast<float>(2 * i);
        vCpp[i] = 0.0f;
        vAsm[i] = 0.0f;

        // En C y C++, v1[i] es equivalente a *(v1 + i).
        // Por ejemplo:
        // v1[i] = 5.0f;
        // *(v1 + i) = 5.0f;
    }

    cppVecSum(v1, v2, vCpp, N);
    asmVecSum(v1, v2, vAsm, N);

    bool correcto = true;

    for (long i = 0; i < N; ++i)
    {
        if (std::fabs(vCpp[i] - vAsm[i]) > 1e-5f)
        {
            correcto = false;
            std::cout << "Diferencia en i = " << i << "\n";
            std::cout << "C++: " << vCpp[i] << "\n";
            std::cout << "ASM: " << vAsm[i] << "\n";
            break;
        }
    }

    std::cout << std::fixed << std::setprecision(2);
    std::cout << "Primeros resultados:\n";

    for (int i = 0; i < 8; ++i)
    {
        std::cout << "i = " << i
                  << " | C++ = " << vCpp[i]
                  << " | ASM = " << vAsm[i]
                  << "\n";
    }

    if (correcto)
        std::cout << "\nLos resultados coinciden.\n";
    else
        std::cout << "\nLos resultados NO coinciden.\n";

    std::free(v1);
    std::free(v2);
    std::free(vCpp);
    std::free(vAsm);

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
```

Para generar el ejecutable:

```shell
g++ vector_sum_sse.o vector_sum.cpp -O2 -o vector_sum
```

> **C++ moderno:** en aplicaciones generales suele preferirse `std::vector`, `std::array` o contenedores con administración automática de memoria frente al uso manual de `malloc`/`free`. En este ejemplo se utiliza `std::aligned_alloc` porque interesa controlar explícitamente el alineamiento requerido por `movaps`.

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
        __m128 a = _mm_loadu_ps(v1 + i);
        __m128 b = _mm_loadu_ps(v2 + i);
        __m128 c = _mm_add_ps(a, b);
        _mm_storeu_ps(v3 + i, c);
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

La ISA x86-64 ha sido ampliada progresivamente mediante extensiones que incorporan nuevos registros e instrucciones SIMD manteniendo compatibilidad con software anterior.

| Extensión | Registros principales | Ancho | `float` procesados por registro |
|---|---|---:|---:|
| SSE | XMM | 128 bits | 4 |
| AVX | YMM | 256 bits | 8 |
| AVX2 | YMM | 256 bits | 8 |
| AVX-512 | ZMM | 512 bits | 16 |

## De SSE a AVX

Una ventaja pedagógica de las intrínsecas es que permiten observar con claridad la transición entre distintas extensiones SIMD.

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

La estructura del algoritmo es prácticamente la misma; cambia principalmente el ancho del registro y la familia de intrínsecas utilizada.

## Ejemplo 3: suma de vectores utilizando AVX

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

    // Procesar los elementos restantes de forma escalar.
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

Para AVX2 puede utilizarse:

```shell
g++ vector_sum_avx2.cpp -O2 -mavx2 -o vector_sum_avx2
```

> **AVX vs AVX2:** AVX introduce, entre otras características, registros YMM de 256 bits y operaciones vectoriales de punto flotante de 256 bits. AVX2 amplía de forma importante las operaciones SIMD de enteros sobre registros YMM.

## AVX-512

AVX-512 amplía el ancho vectorial hasta 512 bits mediante registros ZMM. Un registro ZMM puede contener dieciséis valores `float` de 32 bits.

Una suma puede expresarse con intrínsecas de forma similar:

```cpp
__m512 a = _mm512_loadu_ps(v1 + i);
__m512 b = _mm512_loadu_ps(v2 + i);
__m512 c = _mm512_add_ps(a, b);
_mm512_storeu_ps(v3 + i, c);
```

Además del mayor ancho de los registros, AVX-512 incorpora registros de máscara y otras operaciones avanzadas.

> **Importante:** AVX-512 no está disponible en todos los procesadores x86-64. Por ello, en esta guía se presenta principalmente como una extensión conceptual. Para los ejercicios prácticos se recomienda utilizar SSE o AVX/AVX2 y verificar previamente las extensiones disponibles en el procesador.

En Linux pueden revisarse las extensiones reportadas por el procesador con:

```shell
lscpu
```

o, de forma más específica:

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

# C++ moderno y SIMD

Para aprender SIMD es útil trabajar con arreglos y punteros porque permiten visualizar directamente la relación entre memoria, direcciones y registros. Sin embargo, en C++ moderno es frecuente utilizar contenedores que administran automáticamente la memoria.

Por ejemplo:

```cpp
#include <vector>

std::vector<float> v1(N);
std::vector<float> v2(N);
std::vector<float> v3(N);
```

El acceso:

```cpp
v1[i]
```

mantiene la misma notación utilizada con arreglos tradicionales.

Para obtener un puntero al almacenamiento contiguo de un `std::vector` puede utilizarse:

```cpp
float *ptr = v1.data();
```

por lo que una intrínseca puede utilizarse, por ejemplo, como:

```cpp
__m256 a = _mm256_loadu_ps(v1.data() + i);
```

Esto permite combinar contenedores modernos de C++ con operaciones SIMD explícitas.

# Problemas para aplicar SIMD en C++

En los siguientes problemas se recomienda implementar primero una versión serial y luego una versión SIMD utilizando **intrínsecas SSE o AVX/AVX2**. Cuando se utilice AVX, recordar que un registro YMM procesa ocho valores `float` simultáneamente.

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
constexpr std::size_t N = 1ULL << 24;
constexpr float umbral = 1.0e8f;
```

> **C++ moderno:** `constexpr` indica que el valor puede conocerse en tiempo de compilación. Para tamaños e índices de arreglos también suele utilizarse `std::size_t` en lugar de tipos enteros con signo.

### Incisos

a) Implementar una función serial en C++ que reciba `A`, `B` y `N`, y retorne el producto punto.

b) Implementar una función utilizando intrínsecas SIMD que calcule el mismo producto punto procesando varios elementos por iteración.

c) Considerar el caso en que `N` no sea múltiplo exacto del número de elementos procesados por el registro SIMD. Implementar el tratamiento escalar de los elementos restantes.

d) Comparar el resultado de la versión serial y la versión SIMD. Considerar una tolerancia numérica debido al distinto orden de las operaciones de suma.

e) Medir el tiempo de ejecución de ambas versiones y calcular el *speedup*:

```cpp
speedup = tiempo_serial / tiempo_simd;
```

f) Repetir la implementación SIMD utilizando AVX, si el procesador empleado lo soporta, y comparar el tiempo obtenido con la versión SSE.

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
constexpr std::size_t N = 1ULL << 24;
```

### Incisos

a) Implementar una versión serial en C++ que calcule todos los valores de `y`.

b) Implementar una versión utilizando intrínsecas SIMD que calcule varios valores de `y` por iteración.

c) Inicializar la señal `x` con valores conocidos, por ejemplo:

```cpp
x[i] = static_cast<float>(i % 100);
```

En C podría escribirse de forma equivalente:

```c
x[i] = (float)(i % 100);
```

> **C++ moderno:** `static_cast<float>(...)` hace explícita la conversión de tipo y evita el estilo de *cast* heredado de C.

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
constexpr float x0 = 50.0f;
constexpr float y0 = 50.0f;
```

Se desea encontrar el índice del punto más cercano al punto de referencia. Para evitar calcular raíces cuadradas, utilizar la distancia al cuadrado:

```cpp
distancia[i] = (x[i] - x0)*(x[i] - x0)
             + (y[i] - y0)*(y[i] - y0);
```

> En C/C++, el operador `^` no representa potencia; corresponde a la operación XOR bit a bit. Por ello, el cuadrado debe escribirse mediante multiplicación o utilizando una función apropiada.

Usar:

```cpp
constexpr std::size_t N = 1ULL << 24;
```

### Incisos

a) Implementar una versión serial en C++ que recorra todos los puntos y encuentre la menor distancia.

b) Hacer que la función retorne tanto la menor distancia encontrada como el índice del punto correspondiente. En C++ moderno puede utilizarse, por ejemplo, `std::pair<float, std::size_t>` o una estructura definida por el programador.

c) Implementar una versión utilizando intrínsecas SIMD para calcular varias distancias al cuadrado por iteración.

d) En la versión SIMD, mantener mínimos parciales y posteriormente realizar una reducción para obtener el mínimo global.

e) Considerar el caso en que `N` no sea múltiplo exacto del número de elementos procesados por SIMD.

f) Comparar el índice y la distancia obtenidos por la versión serial y la versión SIMD.

g) Medir el tiempo de ejecución de ambas versiones y calcular el *speedup*.

h) Implementar una versión equivalente en Python y comparar sus resultados y tiempos de ejecución con las versiones codificadas en C++ serial y SIMD. Calcular el *speedup* correspondiente.
