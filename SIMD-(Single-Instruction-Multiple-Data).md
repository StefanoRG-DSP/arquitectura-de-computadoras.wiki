# Unidad SIMD

Anteriormente, se hizo un comentario breve de la unidad **SIMD** y del uso de los registros **XMM** para operaciones con números en punto flotante. En esta guía se presentará una extensión del conjunto de instrucciones SSE para operaciones vectoriales con números en punto flotante. 

# Registros SIMD

Como ya se mencionó, hay un conjunto dedicado de registros, referidos como registros **XMM**, empleados para dar soporte a las instrucciones en punto flotante. Estos mismos registros dan soporte a las instrucciones en vectoriales y dependiendo del tipo de dato podrán almacenar una cantidad diferente de elementos. Por ejemplo, el registro **xmm0** por ser de 128 bits puede contener **4 floats**, o **2 doubles**. 

# Instrucciones SIMD

La presentación de las instrucciones para operaciones vectoriales será breve. Solo serán cubiertas las más básicas y serán presentadas en el siguiente orden:

* Instrucciones de transferencia para vectores de elementos en punto flotante.
* Instrucciones aritméticas para vectores de elementos en punto flotante.
* Intrucciones de comparación para vectores de elementos en Punto flotante.
* Intrucciones para chocolatear vectores de elementos en punto flotante.
* Intrucciones lógicas para vectores de elementos en punto flotante.

Para una lista completa de las instrucciones se puede revisar el siguiente [enlace](https://www.felixcloutier.com/x86/index.html). Como observación se menciona que para hacer uso de estas instrucciones se recomienda que los datos en memoria tengan un alineamiento de 16 bits. 

## Instrucciones de transferencia para vectores de elementos en punto flotante

Estas instrucciones permiten transferir múltiples datos de una posición de memoria a un registro, y de un registro a una posición de memoria y de un registro a otro registro. La cantidad de datos que se transfieren dependen del tipo de dato.

```asm
    movaps xmm0, [a]    ; mover 4 floats desde a al registro xmm0
    movapd [b], xmm1    ; mover 2 doubles del registro xmm1 a b
    movaps xmm2, xmm0   ; mover 4 floats en xmm0 a xmm2
```

## Instrucciones aritméticas para vectores de elementos en punto flotante

Estas instrucciones permiten realizar las operaciones aritméticas básicas sobre múltiples datos.

```asm
    movapd xmm0, [a]    ; mover 2 doubles desde a al registro xmm0
    movapd xmm1, [b]    ; mover 2 doubles desde b al registro xmm1
    addpd  xmm1, xmm0   ; suma a[0] con b[0], y a[1] con b[1]
```

Se pueden realizar ejemplos análogos para las siguientes instrucciones:

```asm
    ; addps : suma de vectores de floats
    ; addpd : suma de vectores de doubles
    ; subps : resta de vectores de floats
    ; subpd : resta de vectores de doubles
    ; mulps : producto de vectores de floats
    ; mulpd : producto de vectores de doubles
    ; divps : division de vectores de floats
    ; divpd : division de vectores de doubles
```

## Intrucciones de comparación para vectores de elementos en punto flotante

Se realizan comparaciones elemento a elemento. [↑](#contenidos)

```asm
    ; cmpps : compara vectores de floats elemento a elemento.
    ; cmppd : compara vectores de doubles elemento a elemento.
```

## Intrucciones para chocolatear vectores de elementos en punto flotante

Son instrucciones que permiten reordenar los elementos del primer y segundo operando de acuerdo a los valores de un tercer operando que es llamado máscara. [↑](#contenidos)

```asm
    ; shufps : para vectores de floats
    ; shufpd : para vectores de doubles
```

Ejemplos:

Solo se hará ejemplo gráfico para este primer caso:

![shufps_ejemplo](https://github.com/alexandrojim/iee240-learning-material/blob/master/imgsWiki/simd/reg_xmm.jpeg)

A partir de este se podrán comprender todos los demás ejemplos.

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 tiene el valor de u y xmm2 el valor de v
    shufps xmm1, xmm2, 11001100b 
    ; en u el valor resultante es:
    ; u: {5.0, 8.0, 1.0, 4.0}
```

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 tiene el valor de u y xmm2 el valor de v
    shufps xmm1, xmm2, 01111001b 
    ; en u el valor resultante es:
    ; u: {7.0, 5.0, 2.0, 3.0}
```

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 tiene el valor de u y xmm2 el valor de v
    shufps xmm2, xmm1, 01111001b
    ; en u el valor resultante es:
    ; u: {3.0, 1.0, 6.0, 7.0}
```

```asm
    ; Dados dos vectores u y v de floats
    ; u: {1.0, 2.0, 3.0, 4.0}
    ; v: {5.0, 6.0, 7.0, 8.0}
    ; Asumiendo que xmm1 tiene el valor de u y xmm2 el valor de v
    shufps xmm1, xmm1, 10001100b 
    ; en u el valor resultante es:
    ; u: {2.0, 4.0, 1.0, 4.0}
```

## Intrucciones Lógicas para vectores de elementos en punto flotante

Son instrucciones que permiten ejecutar operaciones booleanas bit a bit en vectores de elementos en punto flotante. [↑](#contenidos)
 
```asm
    ; andps : AND bit a bit para vectores de floats
    ; andpd : AND bit a bit para vectores de doubles
    ; orps  : OR bit a bit para vectores de floats
    ; orpd  : OR bit a bit para vectores de doubles
    ; xorps : XOR bit a bit para vectores de floats
    ; xorpd : XOR bit a bit para vectores de doubles
```

# Ejemplo

Código en ensamblador que suma vectores de _floats_ usando SIMD.

```asm
	global asmVecSum
	section .text
asmVecSum:
	xorpd	xmm0, xmm0
	xorpd	xmm1, xmm1
	cmp	rcx, 0
	je 	done
next:
	movaps	xmm0, [rdi]
	movaps	xmm1, [rsi]
	addps	xmm0, xmm1
	movaps  [rdx], xmm0
	add	rdi, 16
	add	rsi, 16
	add	rdx, 16
	sub	rcx, 4
	jnz 	next
done:
	ret
```

Para ensamblar:

```shell
nasm -f elf64 asmVecSum.asm -o asmVecSum.o
```

Código principal en C++ que llama a la función en ensamblador:

```c
#include <iostream>
#include <cstdlib>
#include <cmath>
#include <iomanip>

extern "C" void asmVecSum(float *v1, float *v2, float *v3, long N);

void cVecSum(float *v1, float *v2, float *v3, long N);

int main()
{
    long N = 1024; // debe ser múltiplo de 4 para este ASM

    float *v1   = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));
    float *v2   = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));
    float *vC   = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));
    float *vAsm = static_cast<float *>(std::aligned_alloc(16, N * sizeof(float)));

    if (v1 == nullptr || v2 == nullptr || vC == nullptr || vAsm == nullptr)
    {
        std::cerr << "Error reservando memoria\n";
        return 1;
    }

    for (long i = 0; i < N; i++)
    {
        v1[i] = static_cast<float>(i);
        v2[i] = static_cast<float>(2 * i);
        vC[i] = 0.0f;
        vAsm[i] = 0.0f;
    }

    cVecSum(v1, v2, vC, N);
    asmVecSum(v1, v2, vAsm, N);

    bool correcto = true;

    for (long i = 0; i < N; i++)
    {
        if (std::fabs(vC[i] - vAsm[i]) > 1e-5f)
        {
            correcto = false;

            std::cout << "Diferencia en i = " << i << "\n";
            std::cout << "C++: " << vC[i] << "\n";
            std::cout << "ASM: " << vAsm[i] << "\n";
            break;
        }
    }

    std::cout << std::fixed << std::setprecision(2);

    std::cout << "Primeros resultados:\n";
    for (int i = 0; i < 8; i++)
    {
        std::cout << "i = " << i
                  << " | C++ = " << vC[i]
                  << " | ASM = " << vAsm[i]
                  << "\n";
    }

    if (correcto)
        std::cout << "\nLos resultados coinciden.\n";
    else
        std::cout << "\nLos resultados NO coinciden.\n";

    std::free(v1);
    std::free(v2);
    std::free(vC);
    std::free(vAsm);

    return 0;
}

void cVecSum(float *v1, float *v2, float *v3, long N)
{
    for (long i = 0; i < N; i++)
    {
        v3[i] = v1[i] + v2[i];
    }
}
```

Para generar el ejecutable:

```shell
g++ asmVecsum.o example.cpp -o example -lm
```
# Extensiones SIMD de la arquitectura x86-64

La ISA x86-64 ha sido ampliada progresivamente mediante extensiones que incorporan nuevas instrucciones sin abandonar la compatibilidad con instrucciones anteriores.

Entre las principales extensiones SIMD se encuentran:

| Extensión | Registros principales | Ancho |
|---|---|---:|
| SSE | XMM | 128 bits |
| AVX | YMM | 256 bits |
| AVX2 | YMM | 256 bits |
| AVX-512 | ZMM | 512 bits |

Estas extensiones permiten realizar una misma operación sobre múltiples datos utilizando una sola instrucción.

# Problemas para aplicar SIMD en C++

## Problema 1: Producto punto y decisión por umbral

Se tienen dos arreglos `A` y `B` de tipo `float`, ambos de tamaño `N`. Se desea calcular el producto punto entre ambos vectores y decidir si el resultado supera un umbral dado.

```cpp
resultado = A[0]*B[0] + A[1]*B[1] + ... + A[N-1]*B[N-1]
```

Usar:

```cpp
N = 1 << 24;
umbral = 1.0e8f;
```

### Incisos

a) Implementar una función en C++ serial que reciba `A`, `B` y `N`, y retorne el producto punto.

b) Implementar una función usando SIMD que calcule el mismo producto punto procesando varios elementos por iteración.

c) Considerar el caso en que `N` no sea múltiplo exacto del número de elementos procesados por SIMD. Implementar el tratamiento de los elementos restantes.

d) Comparar el resultado de la versión serial y la versión SIMD. Aceptar una pequeña diferencia numérica por el orden distinto de las sumas.

e) Medir el tiempo de ejecución de ambas versiones y calcular el speedup:

```cpp
speedup = tiempo_serial / tiempo_simd;
```

g) Usar el resultado para decidir si:

```cpp
resultado >= umbral
```

h) Implementar un programa en Python y realizar las comparaciones con las funciones codificadas en C++ y SIMD. Calcular los tiempos de ejecución y speedUP.

---

## Problema 2

Se tiene una señal discreta almacenada en un arreglo `x` de tipo `float` y tamaño `N`. Se desea aplicar un filtro de promedio móvil de 4 muestras:

```cpp
y[i] = 0.25f*x[i] + 0.25f*x[i+1] + 0.25f*x[i+2] + 0.25f*x[i+3]
```

La salida `y` tendrá tamaño `N - 3`.

Usar:

```cpp
N = 1 << 24;
```

### Incisos

a) Implementar una versión en C++ serial que calcule todos los valores de `y`.

b) Implementar una versión usando SIMD que calcule varios valores de `y` por iteración.

c) Inicializar la señal `x` con valores conocidos, por ejemplo:

```cpp
x[i] = i % 100;
```

d) Verificar que ambas versiones produzcan resultados equivalentes.

e) Medir el tiempo de ejecución de la versión en C++ y de la versión SIMD y calcular el speedup obtenido.

g) Modificar el tamaño de la ventana a 8 muestras:

```cpp
y[i] = (x[i] + x[i+1] + ... + x[i+7]) / 8.0f;
```

h) Analizar si al aumentar el tamaño de la ventana mejora, empeora o se mantiene el beneficio de SIMD.

i) Implementar un programa en Python y realizar las comparaciones con las funciones codificadas en C++ y SIMD. Calcular los tiempos de ejecución y speedUP.

## Problema 3

Se tiene un conjunto de `N` puntos en 2D almacenados en dos arreglos separados:

```cpp
x[i]
y[i]
```

También se tiene un punto de referencia:

```cpp
x0 = 50.0f;
y0 = 50.0f;
```

Se desea encontrar el índice del punto más cercano al punto de referencia. Para evitar calcular raíces cuadradas, usar la distancia al cuadrado:

```cpp
distancia[i] = (x[i] - x0)^2 + (y[i] - y0)^2
```

Usar:

```cpp
N = 1 << 24;
```

### Incisos

a) Implementar una versión en C++ serial que recorra todos los puntos y encuentre la menor distancia.

b) La función debe retornar tanto la menor distancia encontrada como el índice del punto correspondiente.

c) Implementar una versión usando SIMD para calcular varias distancias al cuadrado por iteración.

d) En la versión SIMD, mantener un conjunto de mínimos parciales y luego reducirlos para obtener el mínimo global.

e) Considerar el caso en que `N` no sea múltiplo exacto del tamaño del vector SIMD.

f) Comparar el índice y la distancia obtenidos por la versión serial y la versión SIMD.

g) Medir el tiempo de ejecución de ambas versiones y calcular el speedup.

h) Implementar un programa en Python y realizar las comparaciones con las funciones codificadas en C++ y SIMD. Calcular los tiempos de ejecución y speedUP.