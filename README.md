# Fuga de Memoria

Simulación distribuida de un sistema operativo, escrita en C. Seis procesos independientes se comunican por sockets TCP para planificar procesos, administrar memoria y ejecutar instrucciones.

Trabajo práctico cuatrimestral de Sistemas Operativos (UTN FRBA, 1C 2026), aprobado. Grupo "Plug & Pray", 5 personas. Este repo es un fork del [repo original](https://github.com/valenbisio/sistemas-operativos-plug-n-pray).

<!-- ![Diagrama de módulos](docs/modulos.png) -->

## Qué hice yo

**Kernel Memory, en conjunto con Valentín Bisio** (programamos juntos, por lo que muchos de esos commits figuran a su nombre):

- Administración de memoria con segmentación pura.
- Compactación, incluido el movimiento de datos entre Memory Sticks.
- Suspensión y des-suspensión de procesos, moviendo segmentos entre la memoria principal y SWAP.
- Sincronización con pthreads para atender en simultáneo al planificador, las CPU y los demás módulos.

**Además:**

- **Módulo IO:** primera versión y operaciones `SLEEP`, `STDIN` y `STDOUT`.
- **Herencia de prioridades en los mutex:** si un proceso prioritario espera un recurso tomado por otro de menor prioridad, el dueño hereda esa prioridad hasta liberarlo.
- **Planificación:** correcciones y pruebas de FIFO y Round Robin.

## Módulos

| Módulo | Responsabilidad |
|---|---|
| `kernel_scheduler` | Ciclo de vida de los procesos (7 estados), planificación y mutex |
| `kernel_memory` | Segmentación, asignación Best Fit o Worst Fit y compactación |
| `cpu` | Ciclo de instrucción e interrupciones |
| `memory_stick` | Memoria física simulada |
| `swap` | Almacenamiento de procesos suspendidos |
| `io` | Dispositivos de entrada y salida |

**Conceptos aplicados:** hilos con pthreads, sincronización, sockets TCP, colas multinivel con desalojo, control de memoria con Valgrind.

## Cómo compilarlo

En Linux, con la [biblioteca de la cátedra](https://github.com/sisoputnfrba/so-commons-library) instalada, cada módulo se compila por separado:

```bash
cd kernel_scheduler
make
```

La configuración de cada módulo está en su carpeta `config/`.

## Equipo

Valentín Bisio, Lara Anush Eriakian, Denise Ayelen Paliza, Abril Micaela Salort y Máximo Sarba.
