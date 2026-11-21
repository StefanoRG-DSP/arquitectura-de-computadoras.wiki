# Lectura y escritura de discos

Esta práctica introduce los principales factores que afectan el rendimiento de entrada/salida (E/S): latencia, velocidad de transferencia, tamaño de bloque, acceso secuencial o aleatorio, caché y sincronización. Los programas utilizan Python 3 y no necesitan bibliotecas externas.

> **Importante:** las mediciones corresponden al sistema completo (programa, sistema operativo, sistema de archivos y dispositivo de almacenamiento). No deben interpretarse automáticamente como la velocidad física de un HDD o SSD. En máquinas virtuales, contenedores o carpetas de red, los resultados pueden estar muy influidos por la virtualización y la caché.

## 1. Por qué importa el disco

El almacenamiento persistente conserva los archivos cuando se apaga una computadora, a diferencia de la memoria RAM. Muchos programas no están limitados por la capacidad de cálculo del procesador, sino por el tiempo que necesitan para leer o escribir datos.

Algunos ejemplos son:

- Guardar archivos grandes.
- Consultar una base de datos.
- Cargar imágenes, audio o video.
- Procesar registros (*logs*).
- Copiar muchos archivos pequeños.
- Entrenar modelos que leen continuamente datos almacenados.

Si el rendimiento de un programa está dominado por estas operaciones, se dice que está **limitado por E/S** (*I/O-bound*).

## 2. HDD frente a SSD

Un **HDD** utiliza platos magnéticos y cabezales móviles. Un **SSD** almacena datos en memoria no volátil y no requiere partes móviles para realizar las lecturas y escrituras.

| Característica | HDD | SSD |
|---|---|---|
| Acceso aleatorio | Penalizado por movimientos mecánicos y latencia rotacional | Generalmente mucho más rápido |
| Acceso secuencial | Puede alcanzar buenas velocidades sostenidas | Habitualmente más rápido, según interfaz y tecnología |
| Partes móviles | Sí | No |
| Sensibilidad a la posición de los datos | Alta | Menor, aunque la organización interna sigue importando |

El rendimiento de un SSD también depende de la interfaz (SATA, NVMe), el controlador, la cola de solicitudes, la capacidad disponible, la temperatura y la caché interna.

## 3. Latencia, velocidad de transferencia e IOPS

Conviene distinguir tres métricas:

- **Latencia:** tiempo empleado en completar una operación de E/S, por ejemplo, una lectura de 4 KiB. Se expresa habitualmente en microsegundos o milisegundos.
- **Velocidad de transferencia:** cantidad de datos transferidos por unidad de tiempo; por ejemplo, MiB/s.
- **IOPS:** número de operaciones de E/S completadas por segundo. Es especialmente útil para accesos pequeños y aleatorios.

Si se realizan `N` lecturas, cada una de `B` bytes, en un tiempo `t`:

```text
Velocidad (MiB/s) = (N × B) / (t × 1024²)
IOPS = N / t
Latencia media aproximada (ms/operación) = 1000 × t / N
```

La última expresión representa el tiempo promedio observado por operación **cuando las lecturas se realizan secuencialmente, una detrás de otra, sin concurrencia**. Incluye el costo del programa y del sistema operativo; no es necesariamente la latencia interna del dispositivo.

### MB, MiB, KB y KiB

Se utilizarán **unidades binarias**, para que las etiquetas coincidan con las operaciones de Python:

```text
1 KiB = 1024 bytes
1 MiB = 1024 KiB = 1 048 576 bytes
1 KB  = 1000 bytes
1 MB  = 1000 KB = 1 000 000 bytes
```

Por ejemplo, dividir una cantidad de bytes entre `1024 ** 2` produce un resultado en **MiB**, no en MB. Por eso, las velocidades de todos los experimentos estarán expresadas en **MiB/s**.

## 4. Acceso secuencial y acceso aleatorio

Un acceso **secuencial** procesa posiciones consecutivas de un archivo. Un acceso **aleatorio** salta entre distintas posiciones.

En un HDD, los saltos pueden requerir movimientos del cabezal y esperas por la rotación de los platos. En un SSD no existe ese costo mecánico, pero todavía pueden influir la granularidad de acceso, el controlador y la organización interna.

Para comparar ambos patrones correctamente, es importante mantener constantes el tamaño de cada lectura, el número de operaciones y, en lo posible, las condiciones de caché.

## 5. Escritura y tamaño de bloque

Escribir un archivo en bloques grandes suele reducir el número de llamadas necesarias para transferir una cantidad fija de datos:

```python
f.write(b"a")
```

frente a:

```python
f.write(b"a" * (1024 * 1024))
```

No obstante, usar bloques cada vez más grandes no garantiza una mejora indefinida: también intervienen los búferes de Python, la caché del sistema operativo, las características del dispositivo y otros costos.

## 6. Caché del sistema operativo y `fsync()`

En las operaciones de archivo convencionales intervienen diferentes niveles de almacenamiento temporal:

1. **Búfer de Python:** puede acumular datos antes de pasarlos al sistema operativo.
2. **Caché de páginas del sistema operativo (*page cache*):** puede mantener datos recientes en RAM, tanto al leer como al escribir.
3. **Cachés del dispositivo:** dependen del hardware y de su configuración.

Al escribir, estas instrucciones tienen funciones distintas:

```python
f.flush()                   # Envía los datos del búfer de Python al sistema operativo.
os.fsync(f.fileno())         # Solicita sincronizar los datos del archivo.
```

`fsync()` **no desactiva la caché de lectura**, no convierte la operación en E/S directa y no garantiza, por sí solo, la persistencia de los nombres de archivo ni la supervivencia de los datos frente a cualquier fallo de alimentación o hardware. Sí permite medir una modalidad de escritura que solicita sincronización antes de considerar terminado el ensayo.

En una lectura, obtener una velocidad extraordinariamente alta puede indicar que parte o la totalidad de los datos ya estaban en la memoria RAM. Por eso se distinguirán:

- **Lectura con caché potencialmente fría:** se solicita al sistema operativo descartar páginas del archivo antes de medir. En Linux se puede usar `os.posix_fadvise(..., POSIX_FADV_DONTNEED)`, cuando está disponible. **Es una sugerencia, no una garantía**.
- **Lectura con caché potencialmente caliente:** se vuelve a leer el mismo archivo inmediatamente después. Es más probable que las páginas estén en RAM.

No se usará `sudo`, no se modificará `/proc/sys/vm/drop_caches` y no se asumirán permisos especiales.

## 7. Preparación y reglas de las pruebas

### Requisitos

- Python 3.8 o posterior (recomendado: una versión reciente).
- Una carpeta **local** de pruebas, no sincronizada con Google Drive, OneDrive o Dropbox.
- Al menos **4 GiB de espacio libre** para ejecutar todas las secciones sin borrar los archivos entre pruebas.
- Cerrar programas que generen mucha E/S y, cuando corresponda, comprobar si se está trabajando sobre HDD, SSD, almacenamiento de red o un entorno virtualizado.

En Linux (Ubuntu), crear una carpeta exclusiva:

```bash
mkdir -p pruebas_disco
cd pruebas_disco
python3 --version
```

Guardar cada bloque de código de las secciones 8 a 13 en un archivo `.py` con el nombre sugerido y ejecutarlo desde esta carpeta con `python3 nombre.py`.

> **Seguridad:** estos programas generan o sobrescriben archivos con nombres que comienzan con `prueba_` o `archivo_`. Ejecutarlos únicamente dentro de la carpeta de trabajo. La sección 11 utiliza un directorio temporal que se elimina automáticamente al finalizar.

### Criterios para interpretar los resultados

1. El **volumen total** debe ser el mismo al comparar dos configuraciones.
2. Los valores expresados en MiB/s deben calcularse a partir de los **bytes realmente procesados**.
3. Al estudiar el tamaño de bloque, repetir las medidas y variar el orden de ensayo para reducir sesgos.
4. Al estudiar archivos grandes y pequeños, separar las pruebas **sin `fsync()`** de las pruebas **con `fsync()` por archivo**.
5. En las lecturas secuenciales y aleatorias, informar el efecto potencial de la caché; no afirmar que los resultados corresponden al dispositivo físico si no se ha verificado.
6. Registrar el tipo de almacenamiento, el sistema de archivos, la versión de Python y, de ser posible, la memoria RAM.

---

## 8. Experimento base: escritura secuencial

**Objetivo:** escribir 512 MiB en bloques de 4 MiB y medir el tiempo incluyendo `flush()` y `fsync()`.

Guardar como `08_escritura_secuencial.py`:

```python
import os
import time

ARCHIVO = "prueba_escritura.bin"
MIB = 1024 ** 2
TAM_TOTAL_MIB = 512
BLOQUE_MIB = 4

bloque = b"0" * (BLOQUE_MIB * MIB)
repeticiones = TAM_TOTAL_MIB // BLOQUE_MIB

inicio = time.perf_counter()

with open(ARCHIVO, "wb") as f:
    for _ in range(repeticiones):
        f.write(bloque)
    f.flush()
    os.fsync(f.fileno())

tiempo = time.perf_counter() - inicio
bytes_escritos = os.path.getsize(ARCHIVO)
velocidad = (bytes_escritos / MIB) / tiempo

print(f"Tamaño escrito : {bytes_escritos / MIB:.0f} MiB")
print(f"Tiempo         : {tiempo:.4f} s")
print(f"Velocidad      : {velocidad:.2f} MiB/s")
```

Ejecutar:

```bash
python3 08_escritura_secuencial.py
```

**Interpretación:** la métrica describe el rendimiento de esta secuencia de escritura y sincronización, no exclusivamente el ancho de banda físico del dispositivo. En sistemas de archivos comprimidos o con deduplicación, el contenido repetido puede alterar los resultados.

## 9. Efecto del tamaño de bloque

**Objetivo:** escribir 512 MiB con bloques de 4, 16, 64, 256, 1024 y 4096 KiB. Cada configuración se evalúa tres veces; el orden se mezcla en cada ronda y se informa la **mediana** de la velocidad.

Guardar como `09_tamano_bloque.py`:

```python
import os
import random
import statistics
import time

ARCHIVO = "prueba_bloques.bin"
KIB = 1024
MIB = 1024 ** 2
TAM_TOTAL_MIB = 512
BLOQUES_KIB = [4, 16, 64, 256, 1024, 4096]
RONDAS = 3

resultados = {b: [] for b in BLOQUES_KIB}
rng = random.Random(2026)

def medir_escritura(bloque_kib):
    bloque = b"1" * (bloque_kib * KIB)
    total_bytes = TAM_TOTAL_MIB * MIB
    assert total_bytes % len(bloque) == 0
    repeticiones = total_bytes // len(bloque)

    inicio = time.perf_counter()
    with open(ARCHIVO, "wb") as f:
        for _ in range(repeticiones):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())
    tiempo = time.perf_counter() - inicio

    assert os.path.getsize(ARCHIVO) == total_bytes
    return (total_bytes / MIB) / tiempo

for ronda in range(RONDAS):
    orden = BLOQUES_KIB.copy()
    rng.shuffle(orden)
    for bloque_kib in orden:
        velocidad = medir_escritura(bloque_kib)
        resultados[bloque_kib].append(velocidad)
        print(f"Ronda {ronda + 1} | Bloque {bloque_kib:4d} KiB | "
              f"{velocidad:9.2f} MiB/s")

print("\nResumen (mediana, mínimo y máximo):")
for bloque_kib in BLOQUES_KIB:
    valores = resultados[bloque_kib]
    print(f"{bloque_kib:4d} KiB | "
          f"mediana={statistics.median(valores):9.2f} MiB/s | "
          f"mín={min(valores):9.2f} | máx={max(valores):9.2f}")
```

Ejecutar:

```bash
python3 09_tamano_bloque.py
```

**Preguntas:** ¿mejora el rendimiento al pasar de 4 a 64 KiB? ¿Se mantiene la mejora con bloques de 1 o 4 MiB? ¿Qué tan distintos son los resultados entre rondas?

> No debe concluirse que el bloque con la mayor velocidad en una prueba es el óptimo universal: los resultados dependen del sistema y presentan variabilidad. La mezcla del orden reduce un sesgo, pero no elimina los efectos de caché, temperatura ni escritura diferida.

## 10. Lectura secuencial: efecto de la caché

**Objetivo:** leer un archivo de 512 MiB con bloques de 4 MiB y comparar dos lecturas consecutivas. En Linux se intentará descartar previamente las páginas del archivo de la caché mediante una **sugerencia** (`POSIX_FADV_DONTNEED`).

Guardar como `10_lectura_secuencial.py`:

```python
import os
import time

ARCHIVO = "archivo_lectura.bin"
MIB = 1024 ** 2
TAM_TOTAL_MIB = 512
BLOQUE_MIB = 4
TOTAL_BYTES = TAM_TOTAL_MIB * MIB

# Crear el archivo si no existe o si tiene un tamaño distinto.
if not os.path.exists(ARCHIVO) or os.path.getsize(ARCHIVO) != TOTAL_BYTES:
    bloque = b"2" * (BLOQUE_MIB * MIB)
    with open(ARCHIVO, "wb") as f:
        for _ in range(TAM_TOTAL_MIB // BLOQUE_MIB):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())
    print("Archivo de lectura preparado.")

def leer_archivo():
    bytes_leidos = 0
    inicio = time.perf_counter()
    with open(ARCHIVO, "rb") as f:
        while True:
            datos = f.read(BLOQUE_MIB * MIB)
            if not datos:
                break
            bytes_leidos += len(datos)
    tiempo = time.perf_counter() - inicio
    assert bytes_leidos == TOTAL_BYTES
    return tiempo, (bytes_leidos / MIB) / tiempo

# Se solicita descartar páginas limpias del archivo (Linux/POSIX).
# No se asegura que el sistema operativo cumpla la sugerencia.
if hasattr(os, "posix_fadvise") and hasattr(os, "POSIX_FADV_DONTNEED"):
    try:
        with open(ARCHIVO, "rb", buffering=0) as f:
            os.posix_fadvise(f.fileno(), 0, 0, os.POSIX_FADV_DONTNEED)
        print("Se solicitó descartar el archivo de la caché de páginas.")
    except OSError as e:
        print(f"No se pudo solicitar el descarte de caché: {e}")
else:
    print("POSIX_FADV_DONTNEED no está disponible en este sistema.")

for intento in range(1, 3):
    tiempo, velocidad = leer_archivo()
    print(f"Lectura {intento}: {tiempo:.4f} s | {velocidad:.2f} MiB/s")
```

Ejecutar:

```bash
python3 10_lectura_secuencial.py
```

**Interpretación:** una segunda lectura más rápida es compatible con una mayor presencia de datos en la caché de páginas. Sin embargo, la primera lectura **no está garantizada como fría**, incluso si se aceptó `POSIX_FADV_DONTNEED`. Tampoco se puede deducir el rendimiento físico del SSD o HDD exclusivamente a partir de estos tiempos.

## 11. Un archivo grande frente a muchos archivos pequeños

**Objetivo:** comparar dos formas de escribir **exactamente 256 MiB**:

- Un archivo de 256 MiB, en 256 bloques de 1 MiB.
- 4096 archivos de 64 KiB, también 256 MiB en total.

Se realizarán dos comparaciones **separadas**:

1. **Sin `fsync()`:** muestra el costo observable de crear, abrir, escribir y cerrar un archivo frente a muchos archivos. En este modo el sistema operativo puede diferir parte de la escritura al dispositivo.
2. **Con `fsync()` por archivo:** solicita sincronizar cada archivo antes de cerrarlo; así, el caso pequeño realiza **4096 llamadas a `fsync()`** y el grande, **una**. La diferencia medida incluye deliberadamente el costo de sincronización.

> Estas dos comparaciones no miden lo mismo. En particular, no se debe atribuir a la cantidad de archivos toda la diferencia de la segunda comparación.

Guardar como `11_archivo_grande_vs_pequenos.py`:

```python
import os
import tempfile
import time
from pathlib import Path

MIB = 1024 ** 2
KIB = 1024
N_ARCHIVOS = 4096
TAM_ARCHIVO_KIB = 64
TOTAL_MIB = 256
assert N_ARCHIVOS * TAM_ARCHIVO_KIB * KIB == TOTAL_MIB * MIB

bloque_grande = b"3" * MIB
contenido_pequeno = b"4" * (TAM_ARCHIVO_KIB * KIB)

def escribir_grande(carpeta, sincronizar):
    ruta = carpeta / "grande.bin"
    inicio = time.perf_counter()
    with open(ruta, "wb") as f:
        for _ in range(TOTAL_MIB):
            f.write(bloque_grande)
        if sincronizar:
            f.flush()
            os.fsync(f.fileno())
    tiempo = time.perf_counter() - inicio
    assert ruta.stat().st_size == TOTAL_MIB * MIB
    return tiempo

def escribir_pequenos(carpeta, sincronizar):
    carpeta.mkdir()
    inicio = time.perf_counter()
    for i in range(N_ARCHIVOS):
        ruta = carpeta / f"archivo_{i:05d}.bin"
        with open(ruta, "wb") as f:
            f.write(contenido_pequeno)
            if sincronizar:
                f.flush()
                os.fsync(f.fileno())
    tiempo = time.perf_counter() - inicio
    assert len(list(carpeta.iterdir())) == N_ARCHIVOS
    return tiempo

# Cada modalidad usa datos nuevos en su propia carpeta temporal.
# La limpieza ocurre después de medir ambos casos.
for sincronizar in (False, True):
    nombre = "CON fsync por archivo" if sincronizar else "SIN fsync"
    with tempfile.TemporaryDirectory(prefix="prueba_disco_11_", dir=".") as tmp:
        base = Path(tmp)
        tiempo_grande = escribir_grande(base, sincronizar)
        tiempo_pequenos = escribir_pequenos(base / "pequenos", sincronizar)

    print(f"\nModalidad: {nombre}")
    print(f"Archivo grande  : {tiempo_grande:.4f} s | "
          f"{TOTAL_MIB / tiempo_grande:.2f} MiB/s")
    print(f"Archivos pequeños: {tiempo_pequenos:.4f} s | "
          f"{TOTAL_MIB / tiempo_pequenos:.2f} MiB/s")
    print(f"Relación de tiempos (pequeños/grande): "
          f"{tiempo_pequenos / tiempo_grande:.2f}x")
```

Ejecutar:

```bash
python3 11_archivo_grande_vs_pequenos.py
```

**Interpretación:** la primera comparación permite observar los costos de operaciones de archivos y metadatos, aunque sigue estando influida por la caché. En la segunda, el trabajo incluye 4096 sincronizaciones frente a una, por lo que el costo adicional de `fsync()` forma parte del fenómeno estudiado. Para un análisis estadístico más completo, repetir y alternar el orden de los dos casos.

## 12. Lectura secuencial frente a lectura aleatoria de bloques pequeños

**Objetivo:** realizar **50 000 lecturas de 4096 bytes** (195.3125 MiB lógicos) sobre un archivo de 512 MiB y comparar dos patrones:

- **Secuencial:** posiciones `0, 4096, 8192, ...`.
- **Aleatorio:** posiciones alineadas a 4096 bytes, elegidas con semilla fija.

La cantidad de operaciones, el tamaño por operación y la función de lectura son iguales. Se utiliza `buffering=0` para evitar el búfer de Python; **la caché de páginas del sistema operativo sigue activa**. Antes de cada comparación se recorre el archivo completo para favorecer una condición de caché caliente, sin garantizarla.

Guardar como `12_lectura_aleatoria.py`:

```python
import os
import random
import time

ARCHIVO = "archivo_aleatorio.bin"
KIB = 1024
MIB = 1024 ** 2
TAM_TOTAL_MIB = 512
BLOQUE_MIB = 4
TAM_LECTURA = 4 * KIB
N_LECTURAS = 50_000
TOTAL_BYTES = TAM_TOTAL_MIB * MIB

if not os.path.exists(ARCHIVO) or os.path.getsize(ARCHIVO) != TOTAL_BYTES:
    bloque = b"5" * (BLOQUE_MIB * MIB)
    with open(ARCHIVO, "wb") as f:
        for _ in range(TAM_TOTAL_MIB // BLOQUE_MIB):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())
    print("Archivo aleatorio preparado.")

bloques_disponibles = TOTAL_BYTES // TAM_LECTURA
assert N_LECTURAS <= bloques_disponibles
secuenciales = [i * TAM_LECTURA for i in range(N_LECTURAS)]
rng = random.Random(2026)
aleatorias = [rng.randrange(bloques_disponibles) * TAM_LECTURA
              for _ in range(N_LECTURAS)]

def lectura_previa():
    # Se intenta calentar la caché antes de cada prueba.
    with open(ARCHIVO, "rb") as f:
        while f.read(4 * MIB):
            pass

def medir(posiciones):
    total = 0
    inicio = time.perf_counter()
    with open(ARCHIVO, "rb", buffering=0) as f:
        for pos in posiciones:
            f.seek(pos)
            datos = f.read(TAM_LECTURA)
            if len(datos) != TAM_LECTURA:
                raise OSError("Lectura incompleta")
            total += len(datos)
    tiempo = time.perf_counter() - inicio
    velocidad = (total / MIB) / tiempo
    iops = len(posiciones) / tiempo
    latencia_ms = tiempo * 1000 / len(posiciones)
    return tiempo, velocidad, iops, latencia_ms

for nombre, posiciones in (("Secuencial", secuenciales),
                          ("Aleatoria", aleatorias)):
    lectura_previa()
    tiempo, velocidad, iops, latencia = medir(posiciones)
    print(f"{nombre:10s} | tiempo={tiempo:.4f} s | "
          f"{velocidad:.2f} MiB/s | {iops:.0f} IOPS | "
          f"{latencia:.4f} ms/operación")

print(f"Datos solicitados por patrón: "
      f"{N_LECTURAS * TAM_LECTURA / MIB:.4f} MiB")
```

Ejecutar:

```bash
python3 12_lectura_aleatoria.py
```

**Interpretación:** el valor de MiB/s es **velocidad efectiva de la aplicación** y el de IOPS se basa en las llamadas de lectura que ejecuta Python; no son IOPS físicas verificadas en el disco. La diferencia entre patrones puede ser pequeña cuando ambos se atienden principalmente desde RAM. Además, las posiciones aleatorias pueden repetirse; por tanto, los 195.3125 MiB son bytes **solicitados**, no necesariamente bytes distintos del archivo. Para comparar rendimiento de disco sin caché se necesitan técnicas adicionales (por ejemplo, E/S directa con restricciones de alineación y medición del dispositivo), que quedan fuera de esta introducción.

## 13. Medición repetida y variabilidad

**Objetivo:** escribir 256 MiB cinco veces, incluyendo `fsync()` en cada intento. Se registran la media, la mediana, el mínimo, el máximo y la desviación estándar muestral.

Guardar como `13_medicion_repetida.py`:

```python
import os
import statistics
import time

ARCHIVO = "prueba_repeticiones.bin"
MIB = 1024 ** 2
TAM_TOTAL_MIB = 256
BLOQUE_MIB = 4
REPETICIONES = 5

bloque = b"6" * (BLOQUE_MIB * MIB)
velocidades = []

for intento in range(REPETICIONES):
    inicio = time.perf_counter()
    with open(ARCHIVO, "wb") as f:
        for _ in range(TAM_TOTAL_MIB // BLOQUE_MIB):
            f.write(bloque)
        f.flush()
        os.fsync(f.fileno())
    tiempo = time.perf_counter() - inicio
    bytes_escritos = os.path.getsize(ARCHIVO)
    assert bytes_escritos == TAM_TOTAL_MIB * MIB
    velocidad = (bytes_escritos / MIB) / tiempo
    velocidades.append(velocidad)
    print(f"Intento {intento + 1}: {tiempo:.4f} s | "
          f"{velocidad:.2f} MiB/s")

print("\nResumen:")
print(f"Media           : {statistics.mean(velocidades):.2f} MiB/s")
print(f"Mediana         : {statistics.median(velocidades):.2f} MiB/s")
print(f"Mínimo          : {min(velocidades):.2f} MiB/s")
print(f"Máximo          : {max(velocidades):.2f} MiB/s")
print(f"Desv. estándar  : {statistics.stdev(velocidades):.2f} MiB/s")
```

Ejecutar:

```bash
python3 13_medicion_repetida.py
```

## 14. Análisis de resultados

Registrar los resultados en una tabla y responder:

1. **Escritura secuencial:** ¿qué tiempo y velocidad se obtuvieron para 512 MiB? ¿Se incluyó `fsync()`?
2. **Tamaño de bloque:** ¿cómo evolucionó la mediana de la velocidad desde 4 KiB hasta 4096 KiB? ¿Hubo un punto a partir del cual dejó de mejorar?
3. **Lectura secuencial:** ¿cuánto cambiaron los tiempos entre la primera y la segunda lectura? ¿Qué sugiere eso sobre la caché?
4. **Archivos grandes y pequeños:** ¿cuál fue la relación de tiempos **sin `fsync()`**? ¿Cómo cambió al sincronizar cada archivo? Explicar por qué no se debe confundir ambos resultados.
5. **Patrón de lectura:** para 50 000 lecturas de 4 KiB, ¿cuáles fueron los MiB/s, las IOPS y la latencia media observada en cada patrón? ¿Es válido llamarlas IOPS del dispositivo físico?
6. **Repeticiones:** ¿en qué medida difirieron la media y la mediana? ¿Qué causas podrían explicar la variabilidad?

### Información mínima que debe acompañar el informe

| Campo | Ejemplo de registro |
|---|---|
| Sistema operativo | Ubuntu, versión y kernel |
| Python | Versión obtenida con `python3 --version` |
| Almacenamiento | HDD, SSD SATA, SSD NVMe o virtualizado |
| Sistema de archivos | ext4, NTFS, overlayfs, etc. |
| Memoria RAM | Capacidad del equipo |
| Condición de caché | Primera/segunda lectura; sugerencia de descarte o calentamiento |
| Sincronización | Con o sin `fsync()` |
| Repeticiones | Número de rondas o intentos |

En Linux se puede obtener información orientativa mediante:

```bash
python3 --version
uname -a
df -Th .
lsblk -o NAME,ROTA,TYPE,SIZE,MODEL,MOUNTPOINTS
```

El atributo `ROTA` identifica si un dispositivo de bloques se anuncia como rotacional, pero no siempre permite conocer el hardware real en máquinas virtuales o contenedores.
