# Simulador de algoritmos de planificación de procesos 🖥️

![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![PyQt6](https://img.shields.io/badge/UI-PyQt6-green.svg)
![License](https://img.shields.io/badge/license-MIT-important.svg)

**WinSched Simulator** es un simulador educativo de planificación de procesos que permite visualizar y comparar el comportamiento de varios algoritmos de CPU mediante una interfaz gráfica desarrollada en PyQt6.

## 🚀 Qué ofrece

- Simulación interactiva de procesos con visualización de estados: **Listo**, **Ejecutando**, **Bloqueado** y **Terminado**.
- Cálculo automático de métricas clave: **tiempo de espera**, **tiempo de retorno** y **uso de CPU**.
- Configuración de procesos manual o generación aleatoria para estudiar diferentes escenarios.
- Ejecución asíncrona con hilos para evitar que la interfaz quede bloqueada.

## 🧠 Algoritmos incluidos

- **FCFS (First-Come, First-Served)**: procesamiento en orden de llegada.
- **SJF (Shortest Job First)**: selecciona el proceso con la ráfaga de CPU más corta.
- **Round Robin (RR)**: tiempo compartido con quantum fijo.
- **Prioridad Preventiva**: cambia el proceso en ejecución si llega uno de mayor prioridad.
- **Prioridad No Preventiva**: ejecuta cada proceso hasta completarlo según prioridad.
- **Lottery Scheduling**: selección aleatoria mediante tickets.

## 🛠️ Tecnologías usadas

- **Python 3.10+**
- **PyQt6**
- **Qt Designer**
- **QThreadPool** y **QRunnable**
- **Programación Orientada a Objetos**

## 📥 Instalación

1. Abre una terminal y navega al directorio del proyecto:
   ```bash
   cd simulador
   ```
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

## ▶️ Ejecución

Ejecuta el simulador desde la carpeta `simulador`:

```bash
python main.py
```

## 📂 Estructura del proyecto

- `main.py`: punto de entrada y gestión de ventanas.
- `FCFS.py`: lógica del algoritmo FCFS.
- `SJF.py`: lógica del algoritmo SJF.
- `robRobin.py`: lógica de Round Robin.
- `ClaseUIForm.py`: interfaz para prioridad preventiva.
- `ClaseUIForm2.py`: interfaz para prioridad no preventiva.
- `Procesos.py`: modelo de procesos y utilidades de scheduling.
- `QRunnable.py`: implementación de hilos de trabajo.
- `utils.py`: funciones auxiliares y cálculos de métricas.
- `*.ui`: diseños de la interfaz creados con Qt Designer.

## 💡 Notas

- El simulador está diseñado como herramienta educativa para comparar cómo cambian los tiempos y orden de ejecución según la política de planificación.
- Si quieres ampliar el proyecto, puedes agregar más algoritmos o mejorar la visualización de la salida.
