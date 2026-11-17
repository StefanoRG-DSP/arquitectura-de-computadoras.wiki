# 1. Teoría

## 1.1 ¿Qué es I/O?

I/O significa **Input/Output**, es decir, entrada/salida.

Un programa realiza I/O cuando intercambia datos con algo externo a la CPU y a la memoria principal.

Ejemplos de entrada:

- teclado;
- mouse;
- cámara;
- micrófono;
- red;
- disco o SSD.

Ejemplos de salida:

- pantalla;
- parlantes;
- impresora;
- red;
- disco o SSD.

En una PC moderna, un programa no conversa directamente con el dispositivo físico. El flujo típico es:

```text
programa de usuario
    ↓
llamadas al sistema / librerías
    ↓
kernel del sistema operativo
    ↓
driver
    ↓
controlador
    ↓
dispositivo físico
```

Por ejemplo, un programa en Python no lee directamente señales eléctricas del teclado. El programa lee datos entregados por el sistema operativo.

---

## 1.2 Dispositivos como archivos en Linux

En Linux, muchos dispositivos se exponen como archivos especiales dentro de `/dev`.

Para dispositivos de entrada, se usa normalmente:

```text
/dev/input/
```

Dentro de esa carpeta pueden aparecer archivos como:

```text
event0
event1
event2
mouse0
mice
```

Los archivos `eventX` representan dispositivos de entrada gestionados por el kernel.

Por ejemplo:

```text
/dev/input/event0
/dev/input/event1
/dev/input/event2
```

Un teclado, mouse, touchpad, control remoto o botón físico pueden aparecer como dispositivos de eventos.

```text
leer de /dev/input/eventX permite recibir eventos reales generados por el dispositivo.
```

---

## 1.3 Eventos de entrada

Un teclado o un mouse no entrega simplemente “texto”. Entrega **eventos**.

Ejemplos de eventos:

```text
tecla presionada
tecla liberada
clic izquierdo presionado
clic izquierdo liberado
movimiento relativo en X
movimiento relativo en Y
```

En Linux, estos eventos suelen clasificarse con códigos como:

```text
EV_KEY  → tecla o botón
EV_REL  → movimiento relativo
EV_ABS  → posición absoluta
```

Por ejemplo:

```text
KEY_A down
KEY_A up
REL_X 5
REL_Y -2
BTN_LEFT down
BTN_LEFT up
```

Esto permite distinguir entre leer texto desde la terminal y leer eventos de bajo nivel desde el dispositivo

## 1.4 Polling

**Polling** significa que el programa revisa repetidamente si hay datos disponibles.

```python
while True:
    revisar_si_hay_datos()
```
Si el programa pregunta constantemente sin esperar, puede consumir CPU aunque no ocurra ningún evento.

Ventajas del polling:

- es simple;
- puede ser útil en sistemas embebidos;
- puede dar baja latencia si se consulta muy frecuentemente.

Desventajas del polling:

- puede desperdiciar CPU;
- puede aumentar consumo de energía;
- si se consulta con poca frecuencia, aumenta la latencia.

---

## 1.5 Espera bloqueante

En una espera bloqueante, el programa queda detenido hasta que el sistema operativo tenga datos disponibles. Desde el punto de vista del programador, una espera bloqueante es conveniente porque el proceso no necesita estar preguntando constantemente.

En Python, al usar `evdev`, una forma típica es:

```python
for event in dev.read_loop():
    print(event)
```

Mientras no haya eventos, el proceso espera.

Polling y espera bloqueante son estrategias visibles desde el programa.


## 1.6 Interrupciones

Una interrupción es un mecanismo por el cual un dispositivo o controlador avisa al procesador que requiere atención.

La idea es evitar que la CPU pregunte todo el tiempo.

```text
ocurre un evento en el dispositivo
    ↓
el controlador informa al procesador
    ↓
el kernel atiende la interrupción
    ↓
el driver procesa el evento
    ↓
el programa recibe datos mediante una interfaz del sistema operativo
```

Python no atiende interrupciones directamente. Las interrupciones las atiende el kernel.

## 1.7 USB y endpoints de tipo interrupt

En USB existe un tipo de endpoint llamado **interrupt endpoint**. Un endpoint USB de tipo interrupt no significa necesariamente que el dispositivo interrumpa directamente al CPU. En USB, el host controller administra la comunicación con los dispositivos USB.

Para un mouse USB, el flujo puede verse así:

```text
mouse USB
    ↓
endpoint de tipo interrupt
    ↓
controlador USB administra consultas periódicas
    ↓
controlador USB notifica al sistema
    ↓
kernel genera eventos en /dev/input/eventX
    ↓
Python lee eventos
```

## 1.8 DMA

DMA significa **Direct Memory Access**.

DMA permite que un controlador transfiera datos entre un dispositivo y la memoria RAM sin que la CPU copie cada byte individualmente.

Sin DMA:

```text
dispositivo → CPU → RAM
```

Con DMA:

```text
dispositivo → RAM
        ↑
     CPU configura la operación
```

La CPU todavía participa, pero no copia todos los bytes. Normalmente la CPU:

- configura la transferencia;
- indica direcciones;
- indica tamaño;
- coordina con el driver;
- recibe una notificación cuando termina.

DMA es importante en dispositivos con alto volumen de datos:

- SSD;
- tarjetas de red;
- cámaras;
- GPU;
- audio;
- adquisición de datos.

Interrupciones y DMA son mecanismos internos usados por el sistema para atender dispositivos.

## 1.9 DMA burst y robo de ciclo

### DMA burst

En modo burst, el controlador transfiere una ráfaga de datos usando el bus durante un intervalo.

```text
CPU usa el bus
CPU usa el bus
DMA toma el bus y transfiere una ráfaga
CPU vuelve a usar el bus
```

Ventaja:

```text
alta tasa de transferencia
```

Desventaja:

```text
la CPU puede quedar esperando mientras el DMA ocupa el bus
```

### DMA por robo de ciclo

En robo de ciclo, el controlador DMA toma ciclos aislados del bus.

```text
CPU usa bus
DMA usa bus
CPU usa bus
DMA usa bus
CPU usa bus
```

Ventaja:

```text
interfiere menos tiempo continuo con la CPU
```

Desventaja:

```text
la transferencia completa puede tardar más que en burst
```

# Identificación de mouse y teclado en Ubuntu

Este programa muestra fabricante, modelo, VID/PID y eventos de entrada en tiempo real.

## Instalación

```bash
sudo apt update
sudo apt install python3-evdev
```

## Código Python

```python
import selectors
import subprocess
from evdev import InputDevice, list_devices, ecodes


def propiedades_udev(ruta):
    r = subprocess.run(
        ["udevadm", "info", "--query=property", f"--name={ruta}"],
        capture_output=True,
        text=True,
        check=False
    )
    return dict(
        line.split("=", 1)
        for line in r.stdout.splitlines()
        if "=" in line
    )


def tipo_dispositivo(dev, props):
    teclas = dev.capabilities().get(ecodes.EV_KEY, [])

    teclado = props.get("ID_INPUT_KEYBOARD") == "1" or (
        ecodes.KEY_A in teclas and ecodes.KEY_SPACE in teclas
    )
    raton = (
        props.get("ID_INPUT_MOUSE") == "1"
        or props.get("ID_INPUT_TOUCHPAD") == "1"
        or ecodes.BTN_LEFT in teclas
    )

    if teclado and raton:
        return "TECLADO/MOUSE"
    if teclado:
        return "TECLADO"
    if raton:
        return "MOUSE/TOUCHPAD"
    return None


def nombre_codigo(ev):
    return ecodes.bytype.get(ev.type, {}).get(ev.code, str(ev.code))


def main():
    selector = selectors.DefaultSelector()
    dispositivos = []

    for ruta in list_devices():
        try:
            dev = InputDevice(ruta)
            props = propiedades_udev(ruta)
            tipo = tipo_dispositivo(dev, props)

            if not tipo:
                dev.close()
                continue

            fabricante = (
                props.get("ID_VENDOR_FROM_DATABASE")
                or props.get("ID_VENDOR", "No disponible")
            )
            modelo = (
                props.get("ID_MODEL_FROM_DATABASE")
                or props.get("ID_MODEL")
                or dev.name
            )

            print(f"\n[{tipo}] {dev.path}")
            print(f"Nombre: {dev.name}")
            print(f"Fabricante: {fabricante}")
            print(f"Modelo: {modelo}")
            print(f"VID: {dev.info.vendor:04x}")
            print(f"PID: {dev.info.product:04x}")
            print(f"Bus: {dev.info.bustype:04x}")

            selector.register(dev, selectors.EVENT_READ, tipo)
            dispositivos.append(dev)

        except OSError as exc:
            print(f"No se pudo abrir {ruta}: {exc}")

    if not dispositivos:
        print("No se encontraron dispositivos accesibles.")
        selector.close()
        return

    print("\n=== EVENTOS EN TIEMPO REAL ===")
    print("Presiona Ctrl+C para terminar.\n")

    try:
        while True:
            for key, _ in selector.select():
                dev = key.fileobj
                tipo = key.data

                try:
                    eventos = dev.read()
                except BlockingIOError:
                    continue

                for ev in eventos:
                    if ev.type == ecodes.EV_KEY:
                        accion = {
                            0: "RELEASE",
                            1: "PRESS",
                            2: "REPEAT"
                        }.get(ev.value, str(ev.value))
                        print(
                            f"[{dev.path}] [{tipo}] "
                            f"{accion} {nombre_codigo(ev)}",
                            flush=True
                        )

                    elif ev.type == ecodes.EV_REL:
                        print(
                            f"[{dev.path}] [{tipo}] "
                            f"REL {nombre_codigo(ev)} = {ev.value}",
                            flush=True
                        )

                    elif ev.type == ecodes.EV_ABS and ev.code in {
                        ecodes.ABS_X,
                        ecodes.ABS_Y,
                        ecodes.ABS_MT_POSITION_X,
                        ecodes.ABS_MT_POSITION_Y
                    }:
                        print(
                            f"[{dev.path}] [{tipo}] "
                            f"ABS {nombre_codigo(ev)} = {ev.value}",
                            flush=True
                        )

    except KeyboardInterrupt:
        print("\nFinalizado.")
    finally:
        selector.close()
        for dev in dispositivos:
            dev.close()


if __name__ == "__main__":
    main()
```

## Ejecución

Guarda el código Python como `dispositivos.py` y ejecuta:

```bash
sudo /usr/bin/python3 dispositivos.py
```


# 2. Ejercicios de cálculo

## 2.1 Fórmulas útiles

### Costo de CPU por polling

Si un programa realiza `N` consultas por segundo, cada consulta cuesta `C` ciclos, y el procesador trabaja a `f` ciclos por segundo:

```text
CPU% = (N · C / f) · 100
```

---

### Costo de CPU por interrupciones

Si un dispositivo genera `R` interrupciones por segundo y atender cada interrupción cuesta `T_int` segundos de CPU:

```text
CPU% = R · T_int · 100
```

---

### Latencia promedio de polling

Si el programa consulta cada `T_poll` segundos y los eventos llegan de forma no sincronizada con el programa:

```text
latencia máxima ≈ T_poll
latencia promedio ≈ T_poll / 2
```

---

### Transferencia por CPU

Si la CPU copia `B` bytes, cada byte cuesta `C_b` ciclos, y el procesador tiene frecuencia `f`:

```text
T_CPU = (B · C_b) / f
```

---

### Transferencia con DMA

Si una transferencia usa DMA, el tiempo total puede aproximarse como:

```text
T_total ≈ T_configuración + T_transferencia + T_interrupción_final
```

El punto importante es que no todo ese tiempo es CPU ocupada. La CPU puede quedar libre durante gran parte de la transferencia.

---

## 2.2 Ejemplo

Un programa revisa el teclado cada 1 ms. Cada revisión cuesta 1500 ciclos. La CPU trabaja a 3 GHz.

Calcular el porcentaje de CPU usado por el polling.

Datos:

```text
T_poll = 1 ms
N = 1000 consultas/s
C = 1500 ciclos/consulta
f = 3 · 10^9 ciclos/s
```

Cálculo:

```text
CPU% = (N · C / f) · 100
CPU% = (1000 · 1500 / 3·10^9) · 100
CPU% = 0.05 %
```

Resultado:

```text
El polling usa aproximadamente 0.05 % de CPU.
```

## 2.3 Ejemplo 

Ahora el programa revisa el dispositivo cada 10 µs. Cada revisión cuesta 1500 ciclos. La CPU trabaja a 3 GHz.

Datos:

```text
T_poll = 10 µs
N = 100000 consultas/s
C = 1500 ciclos/consulta
f = 3 · 10^9 ciclos/s
```

Cálculo:

```text
CPU% = (100000 · 1500 / 3·10^9) · 100
CPU% = 5 %
```

Resultado:

```text
El polling usa aproximadamente 5 % de CPU.
```

## 2.4 Ejemplo 

Un mouse genera 125 eventos por segundo. Atender cada evento cuesta 30 µs de CPU.

Calcular el porcentaje de CPU usado.

Datos:

```text
R = 125 eventos/s
T_int = 30 µs = 30 · 10^-6 s
```

Cálculo:

```text
CPU% = R · T_int · 100
CPU% = 125 · 30·10^-6 · 100
CPU% = 0.375 %
```

Resultado:

```text
El costo aproximado es 0.375 % de CPU.
```
## 2.5 Ejemplo 

Se quiere transferir 64 MiB desde un dispositivo hacia memoria. En este ejemplo se compara una transferencia realizada mediante copia por CPU contra una transferencia usando **DMA por bloques**, también asociada al modelo de **DMA en ráfaga**.

### Supuestos del problema

```text
B = 64 MiB = 64 · 1024 · 1024 bytes
costo por CPU = 4 ciclos/byte
frecuencia de CPU = 3 GHz
ancho de banda efectivo del bus = 8 GiB/s
tiempo de configuración DMA = 50 µs
tiempo de interrupción final = 20 µs
```

---

### 1. Transferencia copiando con CPU

Si la CPU copia directamente los datos, el tiempo de CPU se puede estimar como:

```text
T_CPU = (B · C_b) / f
```

Donde:

```text
B   = cantidad de bytes transferidos
C_b = ciclos por byte
f   = frecuencia del procesador
```

Reemplazando:

```text
T_CPU = (64 · 1024 · 1024 · 4) / (3 · 10^9)
```

```text
T_CPU = 268,435,456 / 3,000,000,000
```

```text
T_CPU ≈ 0.0895 s
```

```text
T_CPU ≈ 89.5 ms
```

Por tanto, si la CPU copia los datos byte por byte, se ocupan aproximadamente:

```text
89.5 ms de tiempo de CPU
```

---

### 2. Transferencia usando DMA por bloques

En DMA por bloques, el controlador transfiere un bloque grande de datos entre el dispositivo y la memoria.

Para este modelo, se usa el ancho de banda efectivo del bus:

```text
T_transferencia = B / ancho_de_banda
```

Como:

```text
B = 64 MiB
ancho de banda = 8 GiB/s
```

Entonces:

```text
T_transferencia = 64 MiB / 8 GiB/s
```

Como:

```text
8 GiB/s = 8192 MiB/s
```

Se obtiene:

```text
T_transferencia = 64 / 8192 s
```

```text
T_transferencia = 0.0078125 s
```

```text
T_transferencia ≈ 7.81 ms
```

Ahora se agregan los costos de configuración e interrupción final:

```text
T_total = T_configuración + T_transferencia + T_interrupción
```

```text
T_total = 50 µs + 7.81 ms + 20 µs
```

Convertimos los microsegundos a milisegundos:

```text
50 µs = 0.05 ms
20 µs = 0.02 ms
```

Entonces:

```text
T_total = 0.05 ms + 7.81 ms + 0.02 ms
```

```text
T_total ≈ 7.88 ms
```
| Método | Tiempo aproximado | CPU ocupada |
|---|---:|---:|
| Copia usando CPU | 89.5 ms | Alta |
| DMA por bloques | 7.88 ms | Baja |

## 2.6 Ejemplo

Una transferencia DMA mueve 4 MiB. El bus transfiere palabras de 4 bytes. Cada palabra transferida roba 1 ciclo de bus. Cada ciclo de bus dura 5 ns.

Calcular cuánto tiempo total de bus se roba.

Datos:

```text
B = 4 MiB = 4 · 1024 · 1024 bytes
tamaño de palabra = 4 bytes
tiempo por ciclo = 5 ns
```

Número de palabras:

```text
N_palabras = B / 4
N_palabras = 4·1024·1024 / 4
N_palabras = 1,048,576 palabras
```

Tiempo robado:

```text
T = 1,048,576 · 5 ns
T = 5,242,880 ns
T ≈ 5.24 ms
```

Resultado:

```text
El DMA roba aproximadamente 5.24 ms de tiempo de bus.
```

# 3. Herramientas

## 3.1 Instalación

Instalar herramientas necesarias:

```bash
sudo apt update
sudo apt install python3-evdev evtest procps pciutils usbutils
```

Herramientas usadas:

| Herramienta | Uso |
|---|---|
| `evdev` | leer eventos de `/dev/input/eventX` desde Python |
| `evtest` | verificar eventos de entrada desde terminal |
| `ps` | observar uso de CPU de procesos |
| `top` | monitorear procesos en vivo |
| `/proc/interrupts` | observar contadores de interrupciones |
| `lsusb` | listar dispositivos USB |
| `lsusb -v` | ver descriptores y endpoints USB |
| `lspci` | listar controladores PCI/PCIe |
| `lspci -vv` | ver capacidades como `BusMaster+`, MSI/MSI-X y driver |

---

## 3.2 Comandos de inspección rápida

Listar dispositivos de entrada:

```bash
ls /dev/input
```

Listar dispositivos USB:

```bash
lsusb
```

Ver información de entrada:

```bash
cat /proc/bus/input/devices
```

Ver interrupciones:

```bash
cat /proc/interrupts
```

Ver controladores PCI:

```bash
lspci
```

Ver detalles de controladores PCI:

```bash
sudo lspci -vv
```

---

# 4. Experimentos 

## 4.1 Experimento 1: listar dispositivos reales de entrada

Código:

```python
from evdev import InputDevice, list_devices

devices = [InputDevice(path) for path in list_devices()]

if not devices:
    print("No se encontraron dispositivos de entrada.")
    exit()

for dev in devices:
    print(f"Ruta      : {dev.path}")
    print(f"Nombre    : {dev.name}")
    print(f"Físico    : {dev.phys}")
    print(f"Info      : {dev.info}")
    print("-" * 60)
```

Ejecutar:

```bash
python3 listar_input.py
```

Si hay error de permisos:

```bash
sudo python3 listar_input.py
```

### Qué verificar

Identificar cuál ruta corresponde al teclado, mouse o touchpad.


## 4.2 Experimento 2: leer eventos reales de teclado o mouse

### Objetivo

Comprobar que el teclado y el mouse generan eventos reales.

```python
from evdev import InputDevice, categorize, ecodes

RUTA = "/dev/input/eventX"  # Cambiar por una ruta real

dev = InputDevice(RUTA)

print(f"Leyendo desde: {dev.path}")
print(f"Dispositivo : {dev.name}")
print("Presionar Ctrl + C para terminar.\n")

for event in dev.read_loop():
    if event.type == ecodes.EV_KEY:
        print("EV_KEY:", categorize(event))

    elif event.type == ecodes.EV_REL:
        print("EV_REL:", categorize(event))

    elif event.type == ecodes.EV_ABS:
        print("EV_ABS:", categorize(event))

    else:
        print("OTRO:", event)
```

Reemplazar:

```python
RUTA = "/dev/input/eventX"
```

por una ruta real obtenida en el experimento anterior.

Ejecutar:

```bash
sudo python3 leer_eventos.py
```

Observar eventos como:

```text
EV_KEY
EV_REL
EV_ABS
```

---

## 4.3 Experimento 3: verificar eventos con `evtest`

### Objetivo

Confirmar que los eventos no dependen del programa Python.

### Comando

Ejecutar:

```bash
sudo evtest
```

Seleccionar el mismo dispositivo usado en Python.

### Qué verificar

Mover el mouse o presionar teclas.

`evtest` debe mostrar eventos equivalentes a los observados con Python.

## 4.4 Experimento 4: Comparación


```python
import time
import select
from evdev import InputDevice

RUTA = "/dev/input/eventX"  # Cambiar según el dispositivo
DURACION = 5.0              # Duración de cada prueba en segundos


def limpiar_eventos(dev):
    """
    Vaciar eventos pendientes antes de iniciar una prueba.
    Esto evita contar eventos acumulados de una prueba anterior.
    """
    while True:
        ready, _, _ = select.select([dev.fd], [], [], 0)

        if not ready:
            break

        try:
            for _ in dev.read():
                pass
        except BlockingIOError:
            break


def prueba_polling_sin_pausa(dev):
    print("Prueba 1: polling sin pausa")

    limpiar_eventos(dev)

    inicio_real = time.perf_counter()
    inicio_cpu = time.process_time()

    vueltas = 0
    eventos = 0

    while time.perf_counter() - inicio_real < DURACION:
        ready, _, _ = select.select([dev.fd], [], [], 0)

        if ready:
            try:
                for _ in dev.read():
                    eventos += 1
            except BlockingIOError:
                pass

        vueltas += 1

    fin_real = time.perf_counter()
    fin_cpu = time.process_time()

    print(f"Vueltas        : {vueltas}")
    print(f"Eventos        : {eventos}")
    print(f"Tiempo real    : {fin_real - inicio_real:.4f} s")
    print(f"Tiempo CPU     : {fin_cpu - inicio_cpu:.4f} s\n")


def prueba_polling_con_pausa(dev):
    print("Prueba 2: polling con pausa de 10 ms")

    limpiar_eventos(dev)

    inicio_real = time.perf_counter()
    inicio_cpu = time.process_time()

    vueltas = 0
    eventos = 0

    while time.perf_counter() - inicio_real < DURACION:
        ready, _, _ = select.select([dev.fd], [], [], 0)

        if ready:
            try:
                for _ in dev.read():
                    eventos += 1
            except BlockingIOError:
                pass

        vueltas += 1
        time.sleep(0.01)

    fin_real = time.perf_counter()
    fin_cpu = time.process_time()

    print(f"Vueltas        : {vueltas}")
    print(f"Eventos        : {eventos}")
    print(f"Tiempo real    : {fin_real - inicio_real:.4f} s")
    print(f"Tiempo CPU     : {fin_cpu - inicio_cpu:.4f} s\n")


def prueba_espera_bloqueante(dev):
    print("Prueba 3: espera bloqueante durante 5 s")

    limpiar_eventos(dev)

    inicio_real = time.perf_counter()
    inicio_cpu = time.process_time()

    eventos = 0

    while time.perf_counter() - inicio_real < DURACION:
        tiempo_transcurrido = time.perf_counter() - inicio_real
        tiempo_restante = DURACION - tiempo_transcurrido

        if tiempo_restante <= 0:
            break

        ready, _, _ = select.select([dev.fd], [], [], tiempo_restante)

        if ready:
            try:
                for _ in dev.read():
                    eventos += 1
            except BlockingIOError:
                pass

    fin_real = time.perf_counter()
    fin_cpu = time.process_time()

    print(f"Eventos        : {eventos}")
    print(f"Tiempo real    : {fin_real - inicio_real:.4f} s")
    print(f"Tiempo CPU     : {fin_cpu - inicio_cpu:.4f} s\n")


 

if __name__ == "__main__":
    dev = InputDevice(RUTA)

    print(f"Dispositivo: {dev.name}")
    print(f"Ruta       : {RUTA}")
    print(f"Duración por prueba: {DURACION} s\n")

    prueba_polling_sin_pausa(dev)
    prueba_polling_con_pausa(dev)
    prueba_espera_bloqueante(dev)

```

Ejecutar:

```bash
sudo python3 comparar_polling_bloqueo.py
```

## 4.5 Experimento 7: observar interrupciones reales

### Objetivo

Verificar que los controladores reales generan interrupciones visibles para Linux.

### Comandos

Mostrar interrupciones:

```bash
cat /proc/interrupts
```

Filtrar controladores frecuentes:

```bash
cat /proc/interrupts | grep -i -E "usb|xhci"
```

Observar cambios en vivo:

```bash
watch -n 0.5 'cat /proc/interrupts | grep -i -E "usb|xhci"'
```

### Qué verificar

Mover el mouse, presionar teclas o conectar/desconectar un dispositivo USB.

Observar si aumentan contadores relacionados con:

```text
xhci_hcd
usb
```

Interpretación:

```text
xhci_hcd → controlador USB moderno
```

# 5. Ejercicios

### Ejercicio 1

Un programa consulta un mouse cada 2 ms. Cada consulta cuesta 2200 ciclos. La CPU trabaja a 2.5 GHz.

Calcular:

1. número de consultas por segundo;
2. porcentaje de CPU usado;
3. latencia máxima;
4. latencia promedio.

---

### Ejercicio 2

Un teclado genera 15 eventos por segundo durante escritura normal. Atender cada evento cuesta 25 µs de CPU.

Calcular:

1. porcentaje de CPU usado por interrupciones;
2. comparar con polling cada 1 ms si cada consulta cuesta 1000 ciclos en una CPU de 2 GHz;
3. indicar cuál método usa menos CPU en este caso;
4. indicar cuál método tiene mejor latencia máxima.

---

### Ejercicio 3

Una cámara transfiere 1920×1080 píxeles en escala de grises a 30 fps. Cada píxel ocupa 1 byte.

Calcular:

1. bytes por frame;
2. MiB por frame;
3. MiB/s;
4. explicar por qué DMA es más relevante aquí que en un teclado.

---

### Ejercicio 4

Un SSD transfiere 256 MiB hacia memoria. El bus efectivo es de 4 GiB/s. Configurar DMA cuesta 80 µs y la interrupción final cuesta 30 µs.

Calcular:

1. tiempo de transferencia por bus;
2. tiempo total aproximado;
3. tiempo de CPU asociado solo a configuración e interrupción;
4. explicar por qué el programa Python no controla directamente esa transferencia.

---

### Ejercicio 5

Una transferencia DMA por robo de ciclo mueve 16 MiB usando palabras de 8 bytes. Cada palabra roba 1 ciclo de bus de 4 ns.

Calcular:

1. número de palabras;
2. tiempo total de bus robado;
3. expresarlo en ms;
4. explicar la diferencia con una transferencia en burst.

# 6. Referencias

- Linux Kernel Documentation, Input subsystem.
  URL: https://docs.kernel.org/input/input.html

- Python evdev documentation.
  URL: https://python-evdev.readthedocs.io/

- USB-IF, USB Common Class Specification.
  URL: https://www.usb.org/sites/default/files/usbccs10.pdf

- Linux Kernel Documentation, Dynamic DMA mapping Guide.
  URL: https://docs.kernel.org/core-api/dma-api-howto.html

- Linux Kernel Documentation, DMA Engine API Guide.
  URL: https://docs.kernel.org/driver-api/dmaengine/client.html
