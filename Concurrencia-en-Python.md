Threads en Python

En Python se pueden crear threads usando el módulo `threading`.

Un thread permite que una función se ejecute de forma concurrente con otras partes del programa. Esto es útil cuando el programa pasa mucho tiempo esperando, por ejemplo:

- leer archivos;
- esperar una respuesta de red;
- consultar una base de datos;
- esperar una operación de entrada/salida.

Ejemplo:

```python
import threading


def tarea(nombre):
    print(f"Inicio de {nombre}")
    print(f"Fin de {nombre}")


hilo1 = threading.Thread(target=tarea, args=("hilo 1",))
hilo2 = threading.Thread(target=tarea, args=("hilo 2",))

hilo1.start()
hilo2.start()

hilo1.join()
hilo2.join()

print("Programa principal terminado")
```

`start()` inicia la ejecución del thread.

`join()` hace que el programa principal espere a que el thread termine.

---

## 2. El GIL: Global Interpreter Lock

En CPython, que es la implementación más usada de Python, existe el **GIL** (*Global Interpreter Lock*).

El GIL es un bloqueo interno que permite que solo un thread ejecute bytecode de Python a la vez dentro de un mismo proceso.

Esto tiene una consecuencia importante:

> En Python, usar varios threads no significa necesariamente usar varios núcleos para acelerar código CPU-bound.

Por ejemplo, si una función realiza mucho cálculo puro en Python, como sumar millones de números o buscar primos, varios threads no suelen mejorar el tiempo de ejecución. Incluso pueden empeorarlo por el costo de crear threads y cambiar entre ellos.

En cambio, si el programa espera operaciones de entrada/salida, el GIL no suele ser un problema porque mientras un thread espera, otro puede avanzar.

---

## 3. Ejemplo: procesamiento serial vs threads

Primero se crea una función que simula una operación de espera. En un caso real podría ser una lectura de archivo, una consulta a red o una espera de disco.

```python
import time
import threading


def tarea_io(nombre):
    print(f"Inicio {nombre}")
    time.sleep(2)
    print(f"Fin {nombre}")
```

### Versión serial

```python
import time

inicio = time.perf_counter()

tarea_io("A")
tarea_io("B")
tarea_io("C")

fin = time.perf_counter()

print(f"Tiempo serial: {fin - inicio:.2f} segundos")
```

En esta versión, cada tarea espera 2 segundos. Como se ejecutan una después de otra, el tiempo total será aproximadamente 6 segundos.

### Versión con threads

```python
import time
import threading

inicio = time.perf_counter()

hilos = []

for nombre in ["A", "B", "C"]:
    hilo = threading.Thread(target=tarea_io, args=(nombre,))
    hilos.append(hilo)
    hilo.start()

for hilo in hilos:
    hilo.join()

fin = time.perf_counter()

print(f"Tiempo con threads: {fin - inicio:.2f} segundos")
```

En esta versión, las tres tareas esperan al mismo tiempo. El tiempo total será aproximadamente 2 segundos.

### Ventaja frente al procesamiento serial

Los threads son ventajosos cuando las tareas pasan mucho tiempo esperando. En ese caso, el programa no queda bloqueado haciendo una sola espera a la vez.

Por ejemplo, si tres tareas esperan 2 segundos cada una, la versión serial tarda alrededor de 6 segundos, mientras que la versión con threads puede tardar alrededor de 2 segundos.

### Desventaja frente al procesamiento serial

Los threads agregan complejidad:

- hay que crear y sincronizar threads;
- pueden aparecer condiciones de carrera;
- puede ser necesario proteger datos compartidos con locks;
- no aceleran bien código CPU-bound escrito en Python puro debido al GIL.

Por eso, para cálculos intensivos conviene usar `multiprocessing`, extensiones en C/C++, NumPy u otra estrategia que sí pueda aprovechar varios núcleos.

---

## 4. Problema típico: datos compartidos entre threads

Cuando varios threads modifican una misma variable, puede aparecer una condición de carrera.

```python
import threading

contador = 0


def incrementar():
    global contador
    for _ in range(100_000):
        contador += 1


hilo1 = threading.Thread(target=incrementar)
hilo2 = threading.Thread(target=incrementar)

hilo1.start()
hilo2.start()

hilo1.join()
hilo2.join()

print(contador)
```

Aunque uno podría esperar `200000`, no es buena práctica confiar en ese resultado cuando varios threads escriben sobre la misma variable.

Una forma de proteger la sección crítica es usar un `Lock`.

```python
import threading

contador = 0
lock = threading.Lock()


def incrementar():
    global contador
    for _ in range(100_000):
        with lock:
            contador += 1


hilo1 = threading.Thread(target=incrementar)
hilo2 = threading.Thread(target=incrementar)

hilo1.start()
hilo2.start()

hilo1.join()
hilo2.join()

print(contador)
```

El `Lock` evita que dos threads modifiquen la variable compartida al mismo tiempo. La desventaja es que demasiadas secciones protegidas pueden reducir la concurrencia.

---

## 5. `asyncio`

`asyncio` permite escribir programas concurrentes usando una sola hebra principal de ejecución y un **event loop**.

A diferencia de `threading`, `asyncio` no crea varios threads por defecto. En lugar de eso, organiza tareas que cooperan entre sí.

Una función asíncrona se define con `async def`.

Dentro de ella, `await` indica un punto donde la tarea puede ceder el control para que otra tarea avance.

Ejemplo mínimo:

```python
import asyncio


async def tarea(nombre):
    print(f"Inicio {nombre}")
    await asyncio.sleep(2)
    print(f"Fin {nombre}")


async def main():
    await asyncio.gather(
        tarea("A"),
        tarea("B"),
        tarea("C")
    )


asyncio.run(main())
```

Aunque parece que hay varias tareas al mismo tiempo, normalmente todo ocurre en un solo thread. La concurrencia aparece porque cada tarea cede el control cuando llega a un `await`.

---

## 6. Ejemplo: procesamiento serial vs `asyncio`

### Versión serial

```python
import time


def tarea_io(nombre):
    print(f"Inicio {nombre}")
    time.sleep(2)
    print(f"Fin {nombre}")


inicio = time.perf_counter()

tarea_io("A")
tarea_io("B")
tarea_io("C")

fin = time.perf_counter()

print(f"Tiempo serial: {fin - inicio:.2f} segundos")
```

El tiempo total será aproximadamente 6 segundos.

### Versión con `asyncio`

```python
import time
import asyncio


async def tarea_io(nombre):
    print(f"Inicio {nombre}")
    await asyncio.sleep(2)
    print(f"Fin {nombre}")


async def main():
    inicio = time.perf_counter()

    await asyncio.gather(
        tarea_io("A"),
        tarea_io("B"),
        tarea_io("C")
    )

    fin = time.perf_counter()

    print(f"Tiempo con asyncio: {fin - inicio:.2f} segundos")


asyncio.run(main())
```

El tiempo total será aproximadamente 2 segundos.

### Ventaja frente al procesamiento serial

`asyncio` permite manejar muchas tareas de espera sin crear un thread por cada tarea.

Esto es útil cuando se tienen muchas conexiones, muchas solicitudes de red o muchas operaciones que pueden esperar sin bloquear todo el programa.

### Desventaja frente al procesamiento serial

`asyncio` requiere que el código esté escrito en estilo asíncrono. No basta con poner `async` a una función si dentro se usan operaciones bloqueantes.

Por ejemplo, esto es un error conceptual:

```python
import time
import asyncio


async def tarea_mal(nombre):
    print(f"Inicio {nombre}")
    time.sleep(2)
    print(f"Fin {nombre}")
```

Aunque la función sea `async`, `time.sleep(2)` bloquea el thread completo. En código asíncrono debe usarse una operación compatible con `await`, como `asyncio.sleep(2)`.

---

## 7. Threads vs `asyncio`

Tanto `threading` como `asyncio` pueden mejorar el rendimiento cuando hay mucha espera. Sin embargo, se usan en situaciones distintas.

| Criterio | `threading` | `asyncio` |
|---|---|---|
| Modelo | Varios threads | Un event loop, normalmente en un thread |
| Paralelismo real en CPU-bound Python | Limitado por el GIL | No está diseñado para CPU-bound |
| Mejor caso de uso | I/O bloqueante o librerías no asíncronas | I/O masivo con librerías asíncronas |
| Complejidad principal | Sincronización, locks, condiciones de carrera | Estructura `async`, `await`, event loop |
| Escalabilidad con muchas tareas | Puede ser costoso si hay miles de threads | Suele escalar mejor con muchas tareas de espera |
| Datos compartidos | Requieren cuidado | Menos problemas si todo corre en un mismo event loop |

---

## 8. Cuándo conviene usar threads

Conviene usar `threading` cuando se tiene código bloqueante que no se puede convertir fácilmente a `asyncio`.

Ejemplos:

- usar una librería que hace llamadas bloqueantes;
- leer varios archivos usando funciones tradicionales;
- ejecutar varias operaciones de red con una API que no soporta `async`;
- mantener una interfaz gráfica activa mientras otra tarea espera;
- lanzar tareas de fondo simples sin reescribir todo el programa en estilo asíncrono.

Ejemplo donde `threading` puede ser más práctico que `asyncio`:

```python
import threading
import requests


def descargar(url):
    respuesta = requests.get(url)
    print(url, respuesta.status_code)


urls = [
    "https://example.com",
    "https://www.python.org",
    "https://www.wikipedia.org"
]

hilos = []

for url in urls:
    hilo = threading.Thread(target=descargar, args=(url,))
    hilos.append(hilo)
    hilo.start()

for hilo in hilos:
    hilo.join()
```

En este caso, `requests.get()` es bloqueante. Se puede usar con threads sin reescribir el programa completo en estilo asíncrono.

---

## 9. Cuándo conviene usar `asyncio`

Conviene usar `asyncio` cuando muchas tareas esperan operaciones de entrada/salida y se usan librerías compatibles con `async`.

Ejemplos:

- servidores web asíncronos;
- clientes que hacen muchas solicitudes de red;
- websockets;
- bots;
- sistemas que atienden muchas conexiones concurrentes;
- pipelines de I/O donde las operaciones soportan `await`.

## 9. Comparación concreta

### Caso donde threads son mejores que `asyncio`

Si se tiene una librería bloqueante ya existente, como `requests`, `threading` puede ser más simple.

```python
# Enfoque práctico:
# usar threads para ejecutar varias llamadas bloqueantes en paralelo.
```

Esto evita reescribir el código usando librerías asíncronas.

También es útil cuando el programa tiene pocas tareas concurrentes. Por ejemplo, 3, 5 o 10 tareas de espera no justifican necesariamente cambiar toda la arquitectura del programa a `asyncio`.

### Caso donde `asyncio` es mejor que threads

Si se deben manejar cientos o miles de conexiones de red concurrentes, `asyncio` suele ser una mejor opción.

```python
# Enfoque práctico:
# usar async/await con librerías no bloqueantes.
```

Crear miles de threads puede consumir mucha memoria y aumentar el costo de planificación. Con `asyncio`, muchas tareas pueden compartir un solo event loop.

## Problema: procesamiento de eventos esporádicos

Se desea simular un sistema con varios dispositivos conectados a una computadora. Cada dispositivo puede generar lecturas en ciertos instantes, pero la mayoría del tiempo no produce datos. 

Implementar cuatro versiones del sistema:

1. Una versión secuencial con polling.
2. Una versión usando `threading` con polling.
3. Una versión usando `multiprocessing` con polling.
4. Una versión usando `asyncIO` orientada a eventos.

En las tres primeras versiones, cada dispositivo debe revisar todos los instantes posibles para detectar si existe una lectura disponible. En la versión con `asyncIO`, cada dispositivo debe procesar directamente sus lecturas reales, evitando revisar instantes vacíos.

## 10. Regla práctica

Usa esta regla para decidir:

| Situación | Herramienta recomendada |
|---|---|
| Cálculo intensivo en Python puro | `multiprocessing` |
| Cálculo intensivo en C/C++ o NumPy | Depende de la librería; puede usar paralelismo interno |
| Pocas tareas bloqueantes | `threading` |
| Muchas tareas de red compatibles con `async` | `asyncio` |
| Código existente con librerías bloqueantes | `threading` |
| Servidor o cliente con muchas conexiones simultáneas | `asyncio` |

# Ejercicios

## Ejercicio 1
Implemente un programa que realice lo siguiente:

1. Definir una función llamada `trabajo_cpu(n)` que reciba un entero `n`.

2. Dentro de `trabajo_cpu(n)`, crear una variable acumuladora `acc = 0`.

3. Ejecutar un bucle desde `i = 0` hasta `i = n - 1`.

4. En cada iteración, actualizar `acc` usando operaciones aritméticas e instrucciones bit a bit. Por ejemplo:

   ```python
   acc = acc + ((i * i + 3 * i + 7) % 97)
   acc = acc ^ ((acc << 3) & 0xFFFFFFFF)
   acc = acc & 0xFFFFFFFF

5. Hacer que la función trabajo_cpu(n) retorne el valor final de acc.

El programa debe comparar cuatro versiones:

Ejecución serial.
Ejecución usando multiprocessing.
Ejecución usando threading.
Ejecución usando asyncio.

Para cada versión, mida el tiempo de ejecución y verifique que todas produzcan los mismos resultados.

## EJercicio 2

Implementar un programa que genere varios bloques grandes de datos y calcule un resultado para cada bloque usando una función de procesamiento intensivo implementada en una librería de Python escrita en C. Para ello, considerar que La tarea principal consistirá en calcular el hash SHA-256 de varios bloques de bytes.

## Función principal a implementar

Implemente una función llamada `calcular_hash(datos)` que reciba un bloque de bytes y retorne su hash SHA-256.

La función debe usar `hashlib.sha256`.

## Datos de entrada

El programa debe crear una lista de bloques grandes de datos en memoria.

Use, por ejemplo:

```python
cantidad = 16
tamano = 8 * 1024 * 1024
El programa debe comparar cuatro versiones:

Ejecución serial.
Ejecución usando multiprocessing.
Ejecución usando threading.
Ejecución usando asyncio.

Para cada versión, mida el tiempo de ejecución y verifique que todas produzcan los mismos resultados.
