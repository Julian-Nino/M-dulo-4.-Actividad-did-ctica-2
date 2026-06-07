# Laboratorio Final - Simulación del Sistema de Pago

Este proyecto contiene un notebook de Python para simular el comportamiento de un sistema de pagos con varios cajeros usando conceptos de teoría de colas (modelo M/M/1 y mezcla de usuarios).

## Descripción del proyecto

El notebook `actividad4.ipynb` simula un entorno de atención en un centro comercial donde:

- existen 3 cajeros de pago,
- llegan usuarios con distintos perfiles de velocidad,
- el tiempo entre llegadas y el tiempo de servicio siguen distribuciones exponenciales,
- se analiza el estado estable del sistema para eliminar el periodo transitorio,
- se calculan métricas como tiempo promedio en el sistema y distribución de usuarios.

## Objetivo

Evaluar si el sistema actual de 3 cajeros es suficiente para la demanda y analizar el desempeño del proceso de atención mediante simulación.

## Requisitos

Asegúrate de tener instalado:

- Python 3.9 o superior
- Jupyter Notebook o VS Code con soporte para notebooks

Instala las dependencias con:

```bash
pip install numpy matplotlib scipy notebook
```

## Cómo ejecutar

1. Abre la carpeta del proyecto.
2. Ejecuta el notebook con:

```bash
jupyter notebook actividad4.ipynb
```

O abre directamente el archivo `actividad4.ipynb` en VS Code y ejecuta las celdas.

## Contenido principal

El notebook incluye:

- importación de librerías,
- definición de parámetros del sistema,
- simulación de usuarios y tiempos de servicio,
- análisis del estado estable,
- métricas estadísticas por cajero,
- visualización de resultados con gráficos.

## Notas importantes

- La simulación usa una semilla fija (`np.random.seed(42)`) para que los resultados sean reproducibles.
- El tiempo de simulación está configurado en 5000 minutos para obtener una aproximación estable.
- Los gráficos generados ayudan a interpretar el comportamiento del sistema y el punto de corte del estado transitorio.

## Archivos del proyecto

- `actividad4.ipynb` — notebook principal con la simulación y análisis.
- `README.md` — documentación del proyecto.
