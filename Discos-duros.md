# Wiki: discos, SSD y medición de lectura/escritura desde Python

## 1. Por qué importa el disco

El disco es el dispositivo donde se almacenan archivos de forma persistente. A diferencia de la RAM, los datos no desaparecen al apagar la computadora.

Desde el punto de vista del programador, el disco importa porque muchas veces el programa no es lento por el procesador, sino porque espera a que los datos se lean o escriban.

Ejemplos comunes:

```text
Guardar un archivo grande.
Leer una base de datos.
Cargar imágenes o videos.
Procesar logs.
Copiar muchos archivos pequeños.
Entrenar modelos leyendo datos desde disco.
```

Cuando el programa pasa mucho tiempo esperando al almacenamiento, se dice que está limitado por E/S o que es I/O-bound.

---

## 2. HDD vs SSD

Un disco duro tradicional, o HDD, guarda información en platos magnéticos que giran. Tiene partes mecánicas.

Un SSD guarda información en memoria flash. No tiene partes móviles.

La diferencia práctica es importante:

```text
HDD:
- Tiene latencia mecánica.
- Es más lento al acceder a muchos archivos pequeños.
- La posición física de los datos importa más.
- Puede hacer ruido y vibrar.

SSD:
- Tiene menor latencia.
- Accede mejor a datos aleatorios.
- Suele ser mucho más rápido en lectura/escritura.
- No tiene partes móviles.
```

En una PC moderna con SSD, muchas diferencias clásicas del HDD ya no se observan con tanta claridad, pero los conceptos siguen siendo útiles.

---

## 3. Latencia y ancho de banda

Hay dos ideas básicas:

```text
Latencia:
Tiempo que tarda en empezar una operación.

Ancho de banda:
Cantidad de datos que se pueden transferir por segundo.
```

Ejemplo:

```text
Leer 1 byte puede tardar casi lo mismo que leer 4 KiB.
Leer 1 GiB tarda más, pero permite medir mejor el ancho de banda.
```

Por eso, muchos archivos pequeños pueden ser más problemáticos que un solo archivo grande.

---

## 4. Lectura secuencial y lectura aleatoria

La lectura secuencial ocurre cuando se leen datos uno tras otro.

```text
Archivo grande leído desde el inicio hasta el final.
```

La lectura aleatoria ocurre cuando se saltan posiciones.

```text
Leer una parte del archivo, luego otra muy lejos, luego otra.
```

En HDD, la lectura aleatoria es mucho más costosa porque el cabezal debe moverse físicamente.

En SSD, también existe diferencia, pero suele ser menor.

---

## 5. Escritura secuencial y escritura en bloques pequeños

Escribir un archivo grande en bloques grandes suele ser más eficiente que escribir byte por byte.

No es lo mismo esto:

```python
f.write(b"a")
```

que esto:

```python
f.write(b"a" * 1024 * 1024)
```

Aunque el total escrito sea el mismo, la cantidad de llamadas al sistema operativo cambia.

---

## 6. Caché del sistema operativo

Cuando un programa escribe en un archivo, no siempre significa que los datos ya llegaron físicamente al disco.

El sistema operativo puede guardar temporalmente los datos en caché y escribirlos después.

Por eso, medir escritura en disco no es tan directo.

Para acercarse más a una escritura real, se puede usar:

```python
f.flush()
os.fsync(f.fileno())
```

`flush()` fuerza a Python a enviar los datos pendientes al sistema operativo.

`fsync()` pide al sistema operativo que escriba los datos al dispositivo de almacenamiento.

Esto no hace que el experimento sea perfecto, pero lo hace más realista.

---

## 7. Qué se va a medir

Se harán experimentos con Python para observar:

```text
1. Tiempo de escritura secuencial.
2. Efecto del tamaño de bloque al escribir.
3. Tiempo de lectura secuencial.
4. Diferencia entre escribir un archivo grande y muchos archivos pequeños.
5. Lectura aleatoria dentro de un archivo.
```

Antes de ejecutar, cerrar programas pesados y evitar usar carpetas sincronizadas como Google Drive, OneDrive o Dropbox.

Usar una carpeta local.

En Linux o Raspberry Pi, usar una carpeta como:

```bash
mkdir -p pruebas_disco
cd pruebas_disco
```

En Windows, usar una carpeta local, por ejemplo:

```text
C:\pruebas_disco
```

---

## 8. Experimento base: escritura secuencial

Este programa escribe un archivo grande y mide el tiempo.

```python
import os
import time

ARCHIVO = "prueba_escritura.bin"
TAM_TOTAL_MB = 512
BLOQUE_MB = 4

bloque = b"0" * (BLOQUE_MB * 1024 * 1024)
repeticiones = TAM_TOTAL_MB // BLOQUE_MB

inicio = time.perf_counter()

with open(ARCHIVO, "wb") as f:
    for _ in range(repeticiones):
        f.write(bloque)

    f.flush()
    os.fsync(f.fileno())

fin = time.perf_counter()
tiempo = fin - inicio
velocidad = TAM_TOTAL_MB / tiempo

print(f"Tamaño escrito : {TAM_TOTAL_MB} MB")
print(f"Tiempo         : {tiempo:.4f} s")
print(f"Velocidad      : {velocidad:.2f} MB/s")
```

Qué observar:

```text
Si el tiempo es pequeño, repetir con un tamaño mayor.
Si se ejecuta varias veces, puede haber diferencias por caché, temperatura o carga del sistema.
```

---

## 9. Cambiar el tamaño del bloque

Ahora se evalúa si conviene escribir en bloques pequeños o grandes.

```python
import os
import time

ARCHIVO = "prueba_bloques.bin"
TAM_TOTAL_MB = 512
BLOQUES_KB = [4, 16, 64, 256, 1024, 4096]

for bloque_kb in BLOQUES_KB:
    bloque = b"1" * (bloque_kb * 1024)
    total_bytes = TAM_TOTAL_MB * 1024 * 1024
    repeticiones = total_bytes // len(bloque)

    inicio = time.perf_counter()

    with open(ARCHIVO, "wb") as f:
        for _ in range(repeticiones):
            f.write(bloque)

        f.flush()
        os.fsync(f.fileno())

    fin = time.perf_counter()
    tiempo = fin - inicio
    velocidad = TAM_TOTAL_MB / tiempo

    print(f"Bloque: {bloque_kb:5d} KiB | Tiempo: {tiempo:8.4f} s | Velocidad: {velocidad:8.2f} MB/s")
```

Qué debería pasar:

```text
Con bloques muy pequeños, suele haber más sobrecarga.
Con bloques medianos o grandes, la escritura suele mejorar.
Después de cierto punto, aumentar el bloque ya no mejora mucho.
```

---

## 10. Lectura secuencial

Primero se crea un archivo si no existe.

```python
import os

ARCHIVO = "archivo_lectura.bin"
TAM_TOTAL_MB = 512
BLOQUE_MB = 4

if not os.path.exists(ARCHIVO):
    bloque = b"2" * (BLOQUE_MB * 1024 * 1024)
    repeticiones = TAM_TOTAL_MB // BLOQUE_MB

    with open(ARCHIVO, "wb") as f:
        for _ in range(repeticiones):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())

print("Archivo listo")
```

Luego se mide la lectura.

```python
import time

ARCHIVO = "archivo_lectura.bin"
BLOQUE_MB = 4
TAM_TOTAL_MB = 512

inicio = time.perf_counter()

bytes_leidos = 0
with open(ARCHIVO, "rb") as f:
    while True:
        datos = f.read(BLOQUE_MB * 1024 * 1024)
        if not datos:
            break
        bytes_leidos += len(datos)

fin = time.perf_counter()
tiempo = fin - inicio
mb_leidos = bytes_leidos / (1024 * 1024)
velocidad = mb_leidos / tiempo

print(f"Tamaño leído : {mb_leidos:.0f} MB")
print(f"Tiempo       : {tiempo:.4f} s")
print(f"Velocidad    : {velocidad:.2f} MB/s")
```

Cuidado:

```text
Si se ejecuta varias veces, la segunda lectura puede salir más rápida por caché del sistema operativo.
Eso no necesariamente significa que el disco físico sea más rápido.
```

---

## 11. Un archivo grande vs muchos archivos pequeños

Este experimento muestra que el costo no depende solo de los bytes totales.

Primero, escribir un archivo grande.

```python
import os
import time

TAM_TOTAL_MB = 256
ARCHIVO = "un_archivo_grande.bin"
bloque = b"3" * (1024 * 1024)

inicio = time.perf_counter()

with open(ARCHIVO, "wb") as f:
    for _ in range(TAM_TOTAL_MB):
        f.write(bloque)
    f.flush()
    os.fsync(f.fileno())

fin = time.perf_counter()
print(f"Un archivo grande: {fin - inicio:.4f} s")
```

Ahora, escribir muchos archivos pequeños.

```python
import os
import time

CARPETA = "muchos_archivos"
os.makedirs(CARPETA, exist_ok=True)

N = 4096
TAM_KB = 64
contenido = b"4" * (TAM_KB * 1024)

inicio = time.perf_counter()

for i in range(N):
    ruta = os.path.join(CARPETA, f"archivo_{i:05d}.bin")
    with open(ruta, "wb") as f:
        f.write(contenido)
        f.flush()
        os.fsync(f.fileno())

fin = time.perf_counter()
total_mb = N * TAM_KB / 1024

print(f"Archivos creados : {N}")
print(f"Total escrito    : {total_mb:.0f} MB")
print(f"Tiempo           : {fin - inicio:.4f} s")
print(f"Velocidad        : {total_mb / (fin - inicio):.2f} MB/s")
```

Qué observar:

```text
Aunque el total sea parecido, muchos archivos pequeños suelen ser más lentos.
Hay sobrecarga por abrir, crear, cerrar y sincronizar cada archivo.
También interviene el sistema de archivos.
```

---

## 12. Lectura aleatoria dentro de un archivo

Este experimento lee partes pequeñas de un archivo grande saltando posiciones.

```python
import os
import time
import random

ARCHIVO = "archivo_aleatorio.bin"
TAM_TOTAL_MB = 512
BLOQUE_MB = 4

if not os.path.exists(ARCHIVO):
    bloque = b"5" * (BLOQUE_MB * 1024 * 1024)
    with open(ARCHIVO, "wb") as f:
        for _ in range(TAM_TOTAL_MB // BLOQUE_MB):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())

TAM_LECTURA = 4096
N_LECTURAS = 50000
archivo_bytes = os.path.getsize(ARCHIVO)

posiciones = [random.randrange(0, archivo_bytes - TAM_LECTURA) for _ in range(N_LECTURAS)]

inicio = time.perf_counter()

with open(ARCHIVO, "rb") as f:
    total = 0
    for pos in posiciones:
        f.seek(pos)
        datos = f.read(TAM_LECTURA)
        total += len(datos)

fin = time.perf_counter()
tiempo = fin - inicio
mb_leidos = total / (1024 * 1024)

print(f"Lecturas aleatorias : {N_LECTURAS}")
print(f"Total leído         : {mb_leidos:.2f} MB")
print(f"Tiempo              : {tiempo:.4f} s")
print(f"Velocidad efectiva  : {mb_leidos / tiempo:.2f} MB/s")
```

Qué observar:

```text
La velocidad efectiva puede ser mucho menor que en lectura secuencial.
Esto es normal porque se hacen muchos saltos.
En SSD el efecto puede ser menor que en HDD.
```

---

## 13. Medición repetida

Una sola medición puede engañar. Es mejor repetir y observar la variabilidad.

```python
import os
import time
import statistics

ARCHIVO = "repeticiones.bin"
TAM_TOTAL_MB = 256
BLOQUE_MB = 4
REPETICIONES = 5

bloque = b"6" * (BLOQUE_MB * 1024 * 1024)
resultados = []

for intento in range(REPETICIONES):
    inicio = time.perf_counter()

    with open(ARCHIVO, "wb") as f:
        for _ in range(TAM_TOTAL_MB // BLOQUE_MB):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())

    fin = time.perf_counter()
    tiempo = fin - inicio
    velocidad = TAM_TOTAL_MB / tiempo
    resultados.append(velocidad)

    print(f"Intento {intento + 1}: {velocidad:.2f} MB/s")

print()
print(f"Promedio : {statistics.mean(resultados):.2f} MB/s")
print(f"Mínimo   : {min(resultados):.2f} MB/s")
print(f"Máximo   : {max(resultados):.2f} MB/s")
```

Qué observar:

```text
Si hay mucha diferencia entre intentos, el sistema no estaba en condiciones estables.
También puede influir la caché, antivirus, indexación, temperatura o procesos en segundo plano.
```

---

## 14. Limpieza de archivos de prueba

En Linux:

```bash
rm -f *.bin
rm -rf muchos_archivos
```


## 15. Mini ejercicios

### Ejercicio 1

Modificar el tamaño total escrito usando 128 MB, 512 MB y 1024 MB. Comparar las velocidades obtenidas.

### Ejercicio 2

Cambiar el tamaño del bloque de escritura y determinar desde qué tamaño ya no se observa una mejora clara.

### Ejercicio 3

Comparar lectura secuencial y lectura aleatoria usando el mismo archivo.

### Ejercicio 4

Ejecutar el experimento de muchos archivos pequeños con `fsync()` y luego sin `fsync()`. Explicar la diferencia.

### Ejercicio 5

Identificar si el programa está limitado por CPU, memoria o disco. Justificar usando los tiempos medidos.

