## 1. Referencias útiles para syscalls

Para programar syscalls directamente en ASM x86-64 Linux, conviene usar dos tipos de referencias:

1. Una tabla rápida para consultar números de syscall y registros.
2. Las páginas del manual de Linux para revisar el comportamiento formal de cada syscall.

### Tabla rápida de syscalls

- [Searchable Linux Syscall Table for x86_64](https://filippo.io/linux-syscall-table/)

Esta tabla permite buscar syscalls por nombre y muestra:

- el número de syscall que debe colocarse en `rax`;
- el nombre de la syscall;
- los registros usados para sus argumentos;
- enlaces al manual;
- enlaces a la implementación en el kernel.

Ejemplo de consulta:

```text
write   -> rax = 1
open    -> rax = 2
close   -> rax = 3
exit    -> rax = 60
chmod   -> rax = 90
```

### Documentación formal

Para consultar detalles de cada syscall o herramienta, se recomienda revisar las páginas del manual de Linux:

- [`syscall(2)`](https://man7.org/linux/man-pages/man2/syscall.2.html)
- [`intro(2)`](https://man7.org/linux/man-pages/man2/intro.2.html)
- [`open(2)`](https://man7.org/linux/man-pages/man2/open.2.html)
- [`close(2)`](https://man7.org/linux/man-pages/man2/close.2.html)
- [`write(2)`](https://man7.org/linux/man-pages/man2/write.2.html)
- [`chmod(2)`](https://man7.org/linux/man-pages/man2/chmod.2.html)
- [`strace(1)`](https://man7.org/linux/man-pages/man1/strace.1.html)

También pueden consultarse desde Linux con:

```bash
man 2 syscall
man 2 open
man 2 close
man 2 write
man 2 chmod
man 1 strace
```

---

## 2. Convención de registros para syscalls en x86-64 Linux

En Linux x86-64, antes de ejecutar `syscall`, se colocan los valores en los siguientes registros:

| Elemento | Registro |
|---|---|
| Número de syscall | `rax` |
| Argumento 1 | `rdi` |
| Argumento 2 | `rsi` |
| Argumento 3 | `rdx` |
| Argumento 4 | `r10` |
| Argumento 5 | `r8` |
| Argumento 6 | `r9` |
| Valor de retorno | `rax` |

Ejemplo general:

```asm
mov rax, NUMERO_SYSCALL
mov rdi, ARGUMENTO_1
mov rsi, ARGUMENTO_2
mov rdx, ARGUMENTO_3
syscall
```

Ejemplo con `write`:

```asm
mov rax, 1          ; syscall: write
mov rdi, 1          ; fd = stdout
mov rsi, mensaje    ; dirección del mensaje
mov rdx, len        ; cantidad de bytes
syscall
```

El resultado de una syscall queda en `rax`.

Si la syscall falla, normalmente `rax` contiene un valor negativo.

---

## 3. File descriptors

Un **file descriptor** es un número entero que identifica un recurso abierto por un proceso.

Ese recurso puede ser un archivo, la terminal, otro dispositivo, etc.

Todo proceso en Linux inicia normalmente con tres file descriptors abiertos:

| File descriptor | Nombre | Significado |
|---:|---|---|
| `0` | `stdin` | entrada estándar |
| `1` | `stdout` | salida estándar |
| `2` | `stderr` | salida de errores |

Por ejemplo, cuando se usa `write` con:

```asm
mov rdi, 1
```

se está indicando que se quiere escribir en el file descriptor `1`, es decir, en la salida estándar.

Ejemplo de escritura en `stdout`:

```asm
section .data
mensaje db "Usando stdout", 10
len equ $ - mensaje

section .text
global _start

_start:
    mov rax, 1          ; write
    mov rdi, 1          ; fd = stdout
    mov rsi, mensaje
    mov rdx, len
    syscall

    mov rax, 60         ; exit
    mov rdi, 0
    syscall
```

Compilación:

```bash
nasm -f elf64 stdout.asm -o stdout.o
ld stdout.o -o stdout
./stdout
```


Cuando se abre un archivo con `open`, el kernel devuelve un nuevo **file descriptor** en `rax`.

Por ejemplo, si `open` funciona correctamente, `rax` podría contener:

```text
3
```

Esto ocurre porque los file descriptors `0`, `1` y `2` ya suelen estar ocupados:

| File descriptor | Uso |
|---:|---|
| `0` | `stdin` |
| `1` | `stdout` |
| `2` | `stderr` |

Entonces, el primer archivo abierto por el programa normalmente recibe el file descriptor `3`.

Ejemplo:
Creamos el archivo **archivo.txt**
```bash
touch archivo.txt
```
Touch solo crea un archivo en blanco, se pudo usar nano pero nos queremos ahorrar el guardar y cerrar.

```asm
%define O_RDONLY 0

section .data
filename db "archivo.txt", 0

section .text
global _start

_start:
    ; open("archivo.txt", O_RDONLY, 0)

    mov rax, 2              ; syscall: open
    mov rdi, filename       ; nombre del archivo
    mov rsi, O_RDONLY       ; abrir solo lectura
    mov rdx, 0              ; mode no se usa en solo lectura
    syscall

    ; Si open funciona, rax contiene el file descriptor.
    ; Por ejemplo, rax podría ser 3.

    mov rbx, rax            ; guardar fd en rbx

    ; close(fd)

    mov rax, 3              ; syscall: close
    mov rdi, rbx            ; fd devuelto por open
    syscall

    ; exit(0)

    mov rax, 60             ; syscall: exit
    mov rdi, 0
    syscall
```

Compilación:

```bash
nasm -f elf64 ejemplo_fd.asm -o ejemplo_fd.o
ld ejemplo_fd.o -o ejemplo_fd
./ejemplo_fd
```

Para observar el file descriptor devuelto por `open`, usamos `strace`:

```bash
strace -e trace=open,close,exit ./ejemplo_fd
```

Salida esperada aproximada:

```text
open("archivo.txt", O_RDONLY) = 3
close(3)                      = 0
exit(0)                       = ?
+++ exited with 0 +++
```

La línea importante es:

```text
open("archivo.txt", O_RDONLY) = 3
```

Esto significa que `open` abrió correctamente el archivo y devolvió el file descriptor `3`.

Luego aparece:

```text
close(3) = 0
```

Esto confirma que el programa cerró el mismo file descriptor que recibió de `open`.

La relación importante es:

```text
open(...) = 3
close(3)
```

El file descriptor no se inventa: lo devuelve el kernel en `rax`.


## 4. Process stack y argumentos del programa

Cuando un programa empieza, el sistema operativo prepara una pila inicial para ese proceso. Esta pila se conoce como **process stack** o **pila del proceso**.

En Linux x86-64, al iniciar en `_start`, el registro `rsp` apunta al inicio de esa pila.

En esa pila se encuentran los argumentos del programa:

```text
[rsp]      = argc
[rsp + 8]  = argv[0]
[rsp + 16] = argv[1]
[rsp + 24] = argv[2]
[rsp + 32] = argv[3]
...
```

Donde:

- `argc` indica cuántos argumentos recibió el programa;
- `argv[0]` contiene el nombre del programa;
- `argv[1]` contiene el primer argumento real;
- `argv[2]` contiene el segundo argumento real;
- y así sucesivamente.

Por ejemplo, si ejecutamos:

```bash
./programa archivo.txt 777
```

entonces conceptualmente tenemos:

```text
argc    = 3
argv[0] = "./programa"
argv[1] = "archivo.txt"
argv[2] = "777"
```

Es importante diferenciar dos ideas:

```text
Los argumentos de una syscall se pasan por registros.

Los argumentos escritos al ejecutar un programa se encuentran inicialmente en la pila del proceso.
```

Ejemplo de lectura desde la pila:

```asm
mov rax, [rsp]       ; rax = argc
mov rdi, [rsp + 16]  ; rdi = argv[1]
mov rsi, [rsp + 24]  ; rsi = argv[2]
```

---

## 5. Leer `argv[1]` desde la pila del proceso

El siguiente programa obtiene `argv[1]` desde la pila del proceso.

Aunque se usa `write` para mostrar el resultado, el objetivo principal es leer argumentos desde la pila inicial.

Uso esperado:

```bash
./leer_arg hola
```

Salida esperada:

```text
hola
```

Código:

```asm
section .data
newline db 10

section .text
global _start

_start:
    ; Al iniciar el programa:
    ; [rsp]      = argc
    ; [rsp + 8]  = argv[0]
    ; [rsp + 16] = argv[1]

    mov rax, [rsp]          ; rax = argc
    cmp rax, 2              ; verificar si existe argv[1]
    jl salir_error

    mov rsi, [rsp + 16]     ; rsi = argv[1]

    ; calcular longitud de argv[1]
    xor rdx, rdx            ; rdx = contador

contar:
    cmp byte [rsi + rdx], 0
    je imprimir
    inc rdx
    jmp contar

imprimir:
    ; write(1, argv[1], longitud)

    mov rax, 1              ; syscall: write
    mov rdi, 1              ; fd = stdout
    syscall

    ; imprimir salto de línea

    mov rax, 1              ; syscall: write
    mov rdi, 1              ; fd = stdout
    mov rsi, newline
    mov rdx, 1
    syscall

    ; exit(0)

    mov rax, 60             ; syscall: exit
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)

    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 leer_arg.asm -o leer_arg.o
ld leer_arg.o -o leer_arg
./leer_arg hola
```

Verificación con `strace`:

```bash
strace -e trace=write,exit ./leer_arg hola
```

Salida esperada aproximada:

```text
write(1, "hola", 4) = 4
write(1, "\n", 1)   = 1
exit(0)             = ?
+++ exited with 0 +++
```

---

## 6. Imitar comandos de Linux

Una forma práctica de aprender syscalls es crear programas pequeños que imiten comandos de Linux.

Por ejemplo:

| Comando real | Programa que podemos crear |
|---|---|
| `echo hola` | imprimir un argumento |
| `touch archivo.txt` | crear un archivo vacío |
| `chmod 777 archivo.txt` | cambiar permisos de un archivo |
| redirección simple | crear un archivo y escribir contenido |

Esto permite practicar:

- lectura de argumentos desde la pila del proceso;
- uso de `argv`;
- apertura de archivos;
- creación de archivos;
- escritura;
- cierre de archivos;
- manejo de permisos.

Ejemplo de uso esperado de programas propios:

```bash
./leer_arg hola
./mi_touch archivo.txt
./crear_hola salida.txt
./mi_chmod755 programa.sh
```

Estos programas no implementan todos los detalles de los comandos reales, pero permiten entender cómo un programa interactúa con el sistema operativo.

---

## 7. Syscalls `open` y `close`

En Linux, las syscalls `open` y `close` suelen usarse juntas.

- `open` abre o crea un archivo.
- `close` cierra el file descriptor que fue devuelto por `open`.

Por eso no conviene estudiar `open` de manera aislada: si un programa abre un archivo, también debe cerrarlo cuando ya no lo necesita.

Documentación:

- [`open(2)`](https://man7.org/linux/man-pages/man2/open.2.html)
- [`close(2)`](https://man7.org/linux/man-pages/man2/close.2.html)

---

### Números de syscall

| Syscall | Número |
|---|---:|
| `open` | `2` |
| `close` | `3` |

---

### Firma en C

```c
int open(const char *pathname, int flags, mode_t mode);
int close(int fd);
```

---

### Argumentos de `open` en x86-64 Linux

| Argumento | Registro | Significado |
|---|---|---|
| `pathname` | `rdi` | dirección del nombre del archivo |
| `flags` | `rsi` | forma de apertura |
| `mode` | `rdx` | permisos si se crea el archivo |

El valor de retorno queda en `rax`.

- Si `open` funciona correctamente, `rax` contiene un file descriptor.
- Si `open` falla, `rax` contiene un valor negativo.

---

### Argumentos de `close` en x86-64 Linux

| Argumento | Registro | Significado |
|---|---|---|
| `fd` | `rdi` | file descriptor a cerrar |

`close` devuelve su resultado en `rax`.

- Si `close` funciona correctamente, devuelve `0`.
- Si `close` falla, devuelve un valor negativo.

---

### Relación entre `open` y `close`

Cuando se abre un archivo con `open`, el kernel devuelve un file descriptor en `rax`.

Ese file descriptor debe guardarse si se quiere usar después con `write`, `read` o `close`.

Ejemplo:

```asm
mov rax, 2          ; syscall: open
mov rdi, filename   ; pathname
mov rsi, O_RDONLY   ; flags
mov rdx, 0          ; mode
syscall

mov rbx, rax        ; guardar fd devuelto por open

mov rax, 3          ; syscall: close
mov rdi, rbx        ; cerrar el fd devuelto por open
syscall
```

La idea central es:

```text
open(...) devuelve un fd en rax.
Ese fd se guarda.
Ese mismo fd se usa con close(fd).
```

---

### Flags comunes de `open`

| Flag | Valor octal | Significado |
|---|---:|---|
| `O_RDONLY` | `0` | abrir solo lectura |
| `O_WRONLY` | `1` | abrir solo escritura |
| `O_RDWR` | `2` | abrir lectura y escritura |
| `O_CREAT` | `0100` | crear si no existe |
| `O_TRUNC` | `01000` | borrar contenido previo |
| `O_APPEND` | `02000` | escribir al final |

Los flags se pueden combinar con OR.

Por ejemplo:

```asm
O_WRONLY | O_CREAT | O_TRUNC
```

significa:

```text
Abrir para escritura.
Crear si no existe.
Borrar el contenido previo si ya existe.
```

En NASM podemos definir constantes:

```asm
%define O_RDONLY 0
%define O_WRONLY 1
%define O_CREAT  100o
%define O_TRUNC  1000o
%define O_APPEND 2000o
```

Los valores numéricos de estos flags pueden consultarse en los headers del sistema, por ejemplo:

```bash
grep -R "# *define O_APPEND" /usr/include 2>/dev/null | head
```

---

### Sobre `mode`

El argumento `mode` indica los permisos con los que se crea el archivo cuando se usa `O_CREAT`.

Por ejemplo:

```asm
mov rdx, 644o
```

indica permisos:

```text
rw-r--r--
```

El valor `644o` se interpreta en octal:

| Dígito | Usuario afectado | Permiso |
|---:|---|---|
| `6` | dueño | lectura + escritura |
| `4` | grupo | lectura |
| `4` | otros | lectura |

Si no se usa `O_CREAT`, el argumento `mode` no tiene efecto práctico.

---

## Ejemplo 1: abrir y cerrar un archivo existente

Primero creamos el archivo necesario:

```bash
echo "Archivo de prueba" > archivo.txt
cat archivo.txt
```

Salida esperada:

```text
Archivo de prueba
```

Ahora el programa abrirá `archivo.txt` en modo solo lectura y luego lo cerrará.

Código:

```asm
%define O_RDONLY 0

section .data
filename db "archivo.txt", 0

section .text
global _start

_start:
    mov rax, 2
    mov rdi, filename
    mov rsi, O_RDONLY
    mov rdx, 0
    syscall

    cmp rax, 0
    jl salir_error

    mov rbx, rax

    mov rax, 3
    mov rdi, rbx
    syscall

    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 open_close.asm -o open_close.o
ld open_close.o -o open_close
```

Ejecución:

```bash
./open_close
echo $?
```

Salida esperada:

```text
0
```

Verificación con `strace`:

```bash
strace -e trace=open,close,exit ./open_close
```

Salida esperada aproximada:

```text
open("archivo.txt", O_RDONLY) = 3
close(3)                      = 0
exit(0)                       = ?
+++ exited with 0 +++
```

La relación importante es:

```text
open("archivo.txt", O_RDONLY) = 3
close(3)                      = 0
```

Esto significa que `open` devolvió el file descriptor `3`, y luego `close` cerró ese mismo file descriptor.

---

## Ejemplo 2: crear o truncar un archivo con `O_WRONLY | O_CREAT | O_TRUNC`

La syscall `open` también puede crear un archivo, abrirlo en modo escritura y borrar su contenido previo si ya existía.

Para eso se combinan estos flags:

```asm
O_WRONLY | O_CREAT | O_TRUNC
```

Primero preparamos un archivo con contenido previo:

```bash
echo "Contenido anterior" > salida.txt
cat salida.txt
```

Salida esperada:

```text
Contenido anterior
```

Luego ejecutaremos un programa en ASM que abre `salida.txt` con:

```asm
O_WRONLY | O_CREAT | O_TRUNC
```

Esto significa:

```text
Abrir para escritura.
Crear si no existe.
Borrar el contenido anterior si ya existe.
```

Código:

```asm
%define O_WRONLY 1
%define O_CREAT  100o
%define O_TRUNC  1000o

section .data
filename db "salida.txt", 0
mensaje db "Nuevo contenido desde ASM", 10
len equ $ - mensaje

section .text
global _start

_start:
    mov rax, 2
    mov rdi, filename
    mov rsi, O_WRONLY | O_CREAT | O_TRUNC
    mov rdx, 644o
    syscall

    cmp rax, 0
    jl salir_error

    mov rbx, rax

    mov rax, 1
    mov rdi, rbx
    mov rsi, mensaje
    mov rdx, len
    syscall

    mov rax, 3
    mov rdi, rbx
    syscall

    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 open_flags.asm -o open_flags.o
ld open_flags.o -o open_flags
```

Ejecución:

```bash
./open_flags
cat salida.txt
```

Salida esperada:

```text
Nuevo contenido desde ASM
```

La salida anterior:

```text
Contenido anterior
```

desaparece porque se usó el flag:

```asm
O_TRUNC
```

Verificación con `strace`:

```bash
strace -e trace=open,write,close,exit ./open_flags
```

Salida esperada aproximada:

```text
open("salida.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(3, "Nuevo contenido desde ASM\n", 26) = 26
close(3)                                = 0
exit(0)                                 = ?
+++ exited with 0 +++
```

Interpretación:

| Línea | Significado |
|---|---|
| `open(...) = 3` | el archivo se abrió y el kernel devolvió el file descriptor `3` |
| `write(3, ..., 26) = 26` | se escribieron `26` bytes en el archivo asociado al fd `3` |
| `close(3) = 0` | se cerró correctamente el fd `3` |
| `exit(0)` | el programa terminó correctamente |

La idea central es:

```text
open devuelve un file descriptor en rax.
Ese fd debe guardarse.
Ese mismo fd se usa luego con write y close.
```

---

## Ejemplo 3: agregar contenido con `O_WRONLY | O_CREAT | O_APPEND`

Si queremos escribir al final del archivo sin borrar su contenido anterior, podemos usar:

```asm
O_WRONLY | O_CREAT | O_APPEND
```

En ese caso, el contenido nuevo se agrega al final del archivo.

Primero preparamos el archivo necesario:

```bash
echo "Primera línea" > log.txt
cat log.txt
```

Salida esperada:

```text
Primera línea
```

Código:

```asm
%define O_WRONLY 1
%define O_CREAT  100o
%define O_APPEND 2000o

section .data
filename db "log.txt", 0
mensaje db "Línea agregada desde ASM", 10
len equ $ - mensaje

section .text
global _start

_start:
    mov rax, 2
    mov rdi, filename
    mov rsi, O_WRONLY | O_CREAT | O_APPEND
    mov rdx, 644o
    syscall

    cmp rax, 0
    jl salir_error

    mov rbx, rax

    mov rax, 1
    mov rdi, rbx
    mov rsi, mensaje
    mov rdx, len
    syscall

    mov rax, 3
    mov rdi, rbx
    syscall

    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 open_append.asm -o open_append.o
ld open_append.o -o open_append
```

Ejecución:

```bash
./open_append
cat log.txt
```

Salida esperada:

```text
Primera línea
Línea agregada desde ASM
```

Verificación con `strace`:

```bash
strace -e trace=open,write,close,exit ./open_append
```

Salida esperada aproximada:

```text
open("log.txt", O_WRONLY|O_CREAT|O_APPEND, 0644) = 3
write(3, "Línea agregada desde ASM\n", 25) = 25
close(3)                                = 0
exit(0)                                 = ?
+++ exited with 0 +++
```

## 9. Abrir y cerrar un archivo con nombre fijo

Este programa abre un archivo llamado `archivo.txt` en modo solo lectura y luego lo cierra.

Primero creamos el archivo desde la terminal:

```bash
touch archivo.txt
```

Código:

```asm
%define O_RDONLY 0

section .data
filename db "archivo.txt", 0

section .text
global _start

_start:
    ; fd = open("archivo.txt", O_RDONLY, 0)

    mov rax, 2              ; syscall: open
    mov rdi, filename       ; pathname
    mov rsi, O_RDONLY       ; flags
    mov rdx, 0              ; mode no se usa si no se crea
    syscall

    ; verificar si open falló
    cmp rax, 0
    jl salir_error

    ; guardar file descriptor
    mov rbx, rax

    ; close(fd)
    mov rax, 3              ; syscall: close
    mov rdi, rbx            ; fd
    syscall

    ; exit(0)
    mov rax, 60             ; syscall: exit
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 open_close_fijo.asm -o open_close_fijo.o
ld open_close_fijo.o -o open_close_fijo
```

Prueba:

```bash
touch archivo.txt
./open_close_fijo
echo $?
```

Salida esperada:

```text
0
```

Verificación con `strace`:

```bash
strace -e trace=open,close,exit ./open_close_fijo
```

Salida esperada aproximada:

```text
open("archivo.txt", O_RDONLY) = 3
close(3)                      = 0
exit(0)                       = ?
+++ exited with 0 +++
```

---

## 10. Abrir y cerrar un archivo usando `argv[1]`

Ahora el nombre del archivo no estará escrito en `.data`, sino que se leerá desde la pila del proceso.

Uso esperado:

```bash
./abrir archivo.txt
```

Código:

```asm
%define O_RDONLY 0

section .text
global _start

_start:
    ; verificar argc >= 2

    mov rax, [rsp]          ; rax = argc
    cmp rax, 2
    jl salir_error

    ; open(argv[1], O_RDONLY, 0)

    mov rax, 2              ; syscall: open
    mov rdi, [rsp + 16]     ; argv[1]
    mov rsi, O_RDONLY       ; flags
    mov rdx, 0
    syscall

    ; verificar si open falló
    cmp rax, 0
    jl salir_error

    ; guardar file descriptor
    mov rbx, rax

    ; close(fd)
    mov rax, 3              ; syscall: close
    mov rdi, rbx
    syscall

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 abrir.asm -o abrir.o
ld abrir.o -o abrir
```

Prueba:

```bash
touch archivo.txt
./abrir archivo.txt
echo $?
```

Salida esperada:

```text
0
```

Verificación con `strace`:

```bash
strace -e trace=open,close,exit ./abrir archivo.txt
```

Salida esperada aproximada:

```text
open("archivo.txt", O_RDONLY) = 3
close(3)                      = 0
exit(0)                       = ?
+++ exited with 0 +++
```

Prueba con error:

```bash
strace -e trace=open,close,exit ./abrir no_existe.txt
```

Salida esperada aproximada:

```text
open("no_existe.txt", O_RDONLY) = -1 ENOENT (No such file or directory)
exit(1)                         = ?
+++ exited with 1 +++
```

En este caso, el programa no intenta ejecutar `close`, porque `open` falló.

---

## 11. Crear un archivo vacío tipo `touch`

El comando `touch` puede crear un archivo vacío si este no existe.

Aquí haremos una versión simple.

Uso esperado:

```bash
./mi_touch nuevo.txt
```

El programa debe:

1. leer `argv[1]`;
2. crear el archivo si no existe;
3. cerrarlo;
4. terminar.

Código:

```asm
%define O_WRONLY 1
%define O_CREAT  100o
%define MODE_0644 644o

section .text
global _start

_start:
    ; verificar argc >= 2

    mov rax, [rsp]          ; argc
    cmp rax, 2
    jl salir_error

    ; open(argv[1], O_WRONLY | O_CREAT, 0644)

    mov rax, 2
    mov rdi, [rsp + 16]     ; argv[1]
    mov rsi, O_WRONLY | O_CREAT
    mov rdx, MODE_0644
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; guardar fd
    mov rbx, rax

    ; close(fd)
    mov rax, 3
    mov rdi, rbx
    syscall

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 mi_touch.asm -o mi_touch.o
ld mi_touch.o -o mi_touch
```

Prueba:

```bash
./mi_touch nuevo.txt
ls -l nuevo.txt
```

Resultado esperado aproximado:

```text
-rw-r--r--
```

Verificación con `strace`:

```bash
strace -e trace=open,close,exit ./mi_touch nuevo.txt
```

Salida esperada aproximada:

```text
open("nuevo.txt", O_WRONLY|O_CREAT, 0644) = 3
close(3)                                  = 0
exit(0)                                   = ?
+++ exited with 0 +++
```

---

## 12. Syscall `write`

La syscall `write` escribe datos en un file descriptor.

Documentación:

- [`write(2)`](https://man7.org/linux/man-pages/man2/write.2.html)

Número de syscall en x86-64 Linux:

| Syscall | Número |
|---|---:|
| `write` | `1` |

Firma en C:

```c
ssize_t write(int fd, const void *buf, size_t count);
```

Argumentos en x86-64 Linux:

| Argumento | Registro | Significado |
|---|---|---|
| `fd` | `rdi` | file descriptor |
| `buf` | `rsi` | dirección del buffer |
| `count` | `rdx` | cantidad de bytes |

Aunque `write` suele usarse para imprimir en pantalla con `fd = 1`, también puede escribir en archivos abiertos con `open`.

Ejemplo de `write` hacia un archivo cuyo file descriptor está guardado en `rbx`:

```asm
mov rax, 1          ; syscall: write
mov rdi, rbx        ; fd
mov rsi, mensaje    ; buffer
mov rdx, len        ; cantidad de bytes
syscall
```

---

## 13. Crear un archivo fijo y escribir "Hola mundo"

Este programa crea un archivo llamado `salida.txt` y escribe dentro de él el mensaje `Hola mundo`.

Usa:

- `open`;
- `write`;
- `close`;
- `exit`.

Código:

```asm
%define O_WRONLY 1
%define O_CREAT  100o
%define O_TRUNC  1000o
%define MODE_0644 644o

section .data
filename db "salida.txt", 0
mensaje db "Hola mundo", 10
len equ $ - mensaje

section .text
global _start

_start:
    ; open("salida.txt", O_WRONLY | O_CREAT | O_TRUNC, 0644)

    mov rax, 2
    mov rdi, filename
    mov rsi, O_WRONLY | O_CREAT | O_TRUNC
    mov rdx, MODE_0644
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; guardar fd
    mov rbx, rax

    ; write(fd, mensaje, len)
    mov rax, 1
    mov rdi, rbx
    mov rsi, mensaje
    mov rdx, len
    syscall

    ; close(fd)
    mov rax, 3
    mov rdi, rbx
    syscall

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 crear_hola_fijo.asm -o crear_hola_fijo.o
ld crear_hola_fijo.o -o crear_hola_fijo
```

Prueba:

```bash
./crear_hola_fijo
cat salida.txt
```

Salida esperada:

```text
Hola mundo
```

Verificación con `strace`:

```bash
strace -e trace=open,write,close,exit ./crear_hola_fijo
```

Salida esperada aproximada:

```text
open("salida.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(3, "Hola mundo\n", 11)                         = 11
close(3)                                            = 0
exit(0)                                             = ?
+++ exited with 0 +++
```

---

## 14. Crear archivo usando `argv[1]` y escribir "Hola mundo"

Ahora el nombre del archivo se pasa por consola.

Uso esperado:

```bash
./crear_hola salida.txt
```

El programa debe:

1. leer `argv[1]` desde la pila del proceso;
2. crear o truncar el archivo;
3. escribir `Hola mundo`;
4. cerrar el archivo;
5. terminar.

Código:

```asm
%define O_WRONLY 1
%define O_CREAT  100o
%define O_TRUNC  1000o
%define MODE_0644 644o

section .data
mensaje db "Hola mundo", 10
len equ $ - mensaje

section .text
global _start

_start:
    ; verificar argc >= 2

    mov rax, [rsp]          ; argc
    cmp rax, 2
    jl salir_error

    ; open(argv[1], O_WRONLY | O_CREAT | O_TRUNC, 0644)

    mov rax, 2
    mov rdi, [rsp + 16]     ; argv[1]
    mov rsi, O_WRONLY | O_CREAT | O_TRUNC
    mov rdx, MODE_0644
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; guardar fd
    mov rbx, rax

    ; write(fd, mensaje, len)
    mov rax, 1
    mov rdi, rbx
    mov rsi, mensaje
    mov rdx, len
    syscall

    ; close(fd)
    mov rax, 3
    mov rdi, rbx
    syscall

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 crear_hola.asm -o crear_hola.o
ld crear_hola.o -o crear_hola
```

Prueba:

```bash
./crear_hola salida.txt
cat salida.txt
```

Salida esperada:

```text
Hola mundo
```

Verificación con `strace`:

```bash
strace -e trace=open,write,close,exit ./crear_hola salida.txt
```

Salida esperada aproximada:

```text
open("salida.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(3, "Hola mundo\n", 11)                         = 11
close(3)                                            = 0
exit(0)                                             = ?
+++ exited with 0 +++
```

---

## 15. Uso de `strace`

`strace` permite observar las syscalls que ejecuta un programa.

Documentación:

- [`strace(1)`](https://man7.org/linux/man-pages/man1/strace.1.html)

Esto es útil para responder preguntas como:

```text
¿Qué syscalls ejecutó mi programa?
¿Qué argumentos recibió cada syscall?
¿Qué valor devolvió cada syscall?
¿Falló alguna syscall?
¿Qué error devolvió?
```

Ejemplo general:

```bash
strace ./crear_hola salida.txt
```

Para filtrar solo algunas syscalls:

```bash
strace -e trace=open,write,close,exit ./crear_hola salida.txt
```

Para guardar la salida en un archivo:

```bash
strace -o traza.txt ./crear_hola salida.txt
```

Para guardar solo algunas syscalls:

```bash
strace -o traza.txt -e trace=open,write,close,exit ./crear_hola salida.txt
```

Luego se puede revisar con:

```bash
cat traza.txt
```

---

## 16. Interpretar una salida de `strace`

Ejemplo:

```text
open("salida.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(3, "Hola mundo\n", 11)                         = 11
close(3)                                            = 0
exit(0)                                             = ?
+++ exited with 0 +++
```

Interpretación:

| Línea | Significado |
|---|---|
| `open(...) = 3` | se abrió o creó el archivo y se devolvió el file descriptor `3` |
| `write(3, ..., 11) = 11` | se escribieron `11` bytes en el file descriptor `3` |
| `close(3) = 0` | se cerró correctamente el file descriptor |
| `exit(0)` | el programa terminó correctamente |

Si ocurre un error:

```text
open("no_existe.txt", O_RDONLY) = -1 ENOENT (No such file or directory)
exit(1)                         = ?
+++ exited with 1 +++
```

Interpretación:

| Parte | Significado |
|---|---|
| `-1` | la syscall falló |
| `ENOENT` | el archivo o directorio no existe |
| `exit(1)` | el programa terminó con código de error |

Ejemplo de comparación con comandos reales:

```bash
strace -e trace=open,close,exit touch archivo.txt
strace -e trace=chmod,exit chmod 777 archivo.txt
```

Esto ayuda a comparar un comando real con nuestro programa en ensamblador.

---

## 17. Syscall `chmod`

La syscall `chmod` cambia los permisos de un archivo.

Documentación:

- [`chmod(2)`](https://man7.org/linux/man-pages/man2/chmod.2.html)

Número de syscall en x86-64 Linux:

| Syscall | Número |
|---|---:|
| `chmod` | `90` |

Firma en C:

```c
int chmod(const char *pathname, mode_t mode);
```

Argumentos en x86-64 Linux:

| Argumento | Registro | Significado |
|---|---|---|
| `pathname` | `rdi` | dirección del nombre del archivo |
| `mode` | `rsi` | permisos |

El valor de retorno queda en `rax`.

Si `chmod` termina correctamente, devuelve `0`.

Permisos octales comunes:

| Permiso | Valor octal | Significado |
|---|---:|---|
| `0644` | `644o` | `rw-r--r--` |
| `0755` | `755o` | `rwxr-xr-x` |
| `0777` | `777o` | `rwxrwxrwx` |

Ejemplo de preparación de la syscall:

```asm
mov rax, 90         ; chmod
mov rdi, filename   ; pathname
mov rsi, 777o       ; permisos rwxrwxrwx
syscall
```

---

## 18. Programa tipo `chmod` con nombre fijo

Este programa cambia los permisos de `archivo.txt` a `0777`.

Equivale aproximadamente a:

```bash
chmod 777 archivo.txt
```

Código:

```asm
%define MODE_0777 777o

section .data
filename db "archivo.txt", 0

section .text
global _start

_start:
    ; chmod("archivo.txt", 0777)

    mov rax, 90             ; syscall: chmod
    mov rdi, filename       ; pathname
    mov rsi, MODE_0777      ; rwxrwxrwx
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 chmod_fijo.asm -o chmod_fijo.o
ld chmod_fijo.o -o chmod_fijo
```

Prueba:

```bash
touch archivo.txt
ls -l archivo.txt

./chmod_fijo
ls -l archivo.txt
```

Antes de ejecutar el programa podríamos ver algo como:

```text
-rw-r--r--
```

Después de ejecutar el programa deberíamos ver algo como:

```text
-rwxrwxrwx
```

Verificación con `strace`:

```bash
strace -e trace=chmod,exit ./chmod_fijo
```

Salida esperada aproximada:

```text
chmod("archivo.txt", 0777) = 0
exit(0)                    = ?
+++ exited with 0 +++
```

---

## 19. Programa tipo `chmod` usando `argv[1]`

Ahora haremos una versión más parecida a un comando real.

Uso esperado:

```bash
./mi_chmod archivo.txt
```

El programa tomará el nombre del archivo desde `argv[1]`, ubicado en la pila del proceso.

Código:

```asm
%define MODE_0777 777o

section .text
global _start

_start:
    ; verificar argc >= 2

    mov rax, [rsp]          ; argc
    cmp rax, 2
    jl salir_error

    ; chmod(argv[1], 0777)

    mov rax, 90             ; syscall: chmod
    mov rdi, [rsp + 16]     ; argv[1]
    mov rsi, MODE_0777      ; rwxrwxrwx
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 mi_chmod.asm -o mi_chmod.o
ld mi_chmod.o -o mi_chmod
```

Prueba:

```bash
touch prueba.txt
ls -l prueba.txt

./mi_chmod prueba.txt
ls -l prueba.txt
```

Salida esperada después del cambio:

```text
-rwxrwxrwx
```

Verificación con `strace`:

```bash
strace -e trace=chmod,exit ./mi_chmod prueba.txt
```

Salida esperada aproximada:

```text
chmod("prueba.txt", 0777) = 0
exit(0)                   = ?
+++ exited with 0 +++
```

---

## 20. Programa tipo `chmod 755` usando `argv[1]`

También podemos hacer una versión que aplique permisos `0755`.

Uso esperado:

```bash
./mi_chmod755 archivo.txt
```

Código:

```asm
%define MODE_0755 755o

section .text
global _start

_start:
    ; verificar argc >= 2

    mov rax, [rsp]          ; argc
    cmp rax, 2
    jl salir_error

    ; chmod(argv[1], 0755)

    mov rax, 90             ; syscall: chmod
    mov rdi, [rsp + 16]     ; argv[1]
    mov rsi, MODE_0755      ; rwxr-xr-x
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; exit(0)
    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)
    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 mi_chmod755.asm -o mi_chmod755.o
ld mi_chmod755.o -o mi_chmod755
```

Prueba:

```bash
touch programa.sh
ls -l programa.sh

./mi_chmod755 programa.sh
ls -l programa.sh
```

Salida esperada después del cambio:

```text
-rwxr-xr-x
```

Verificación con `strace`:

```bash
strace -e trace=chmod,exit ./mi_chmod755 programa.sh
```

Salida esperada aproximada:

```text
chmod("programa.sh", 0755) = 0
exit(0)                    = ?
+++ exited with 0 +++
```

---

## 21. Programa integrador: crear archivo y hacerlo ejecutable

Este programa recibe un nombre de archivo, lo crea vacío y luego cambia sus permisos a `0755`.

Uso esperado:

```bash
./crear_ejecutable script.sh
```

Código:

```asm
%define O_WRONLY 1
%define O_CREAT  100o
%define MODE_0644 644o
%define MODE_0755 755o

section .text
global _start

_start:
    ; verificar argc >= 2

    mov rax, [rsp]          ; argc
    cmp rax, 2
    jl salir_error

    ; guardar argv[1] en r12 para reutilizarlo
    mov r12, [rsp + 16]

    ; open(argv[1], O_WRONLY | O_CREAT, 0644)

    mov rax, 2              ; syscall: open
    mov rdi, r12            ; pathname
    mov rsi, O_WRONLY | O_CREAT
    mov rdx, MODE_0644
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; guardar fd
    mov rbx, rax

    ; close(fd)

    mov rax, 3              ; syscall: close
    mov rdi, rbx
    syscall

    ; chmod(argv[1], 0755)

    mov rax, 90             ; syscall: chmod
    mov rdi, r12            ; pathname
    mov rsi, MODE_0755
    syscall

    ; verificar error
    cmp rax, 0
    jl salir_error

    ; exit(0)

    mov rax, 60
    mov rdi, 0
    syscall

salir_error:
    ; exit(1)

    mov rax, 60
    mov rdi, 1
    syscall
```

Compilación:

```bash
nasm -f elf64 crear_ejecutable.asm -o crear_ejecutable.o
ld crear_ejecutable.o -o crear_ejecutable
```

Prueba:

```bash
./crear_ejecutable script.sh
ls -l script.sh
```

Salida esperada aproximada:

```text
-rwxr-xr-x
```

Verificación con `strace`:

```bash
strace -e trace=open,close,chmod,exit ./crear_ejecutable script.sh
```

Salida esperada aproximada:

```text
open("script.sh", O_WRONLY|O_CREAT, 0644) = 3
close(3)                                  = 0
chmod("script.sh", 0755)                  = 0
exit(0)                                   = ?
+++ exited with 0 +++
```
