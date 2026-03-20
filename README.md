# Mental Health Analysis - Laboratorio

Este repositorio contiene el notebook del laboratorio de Programacion Cientifica para analisis de conversaciones en salud mental.

## Requisitos

- Conda (Anaconda o Miniconda)
- Sistema operativo macOS, Linux o Windows

## 1. Crear el entorno virtual

Desde la raiz del proyecto, crea el entorno con:

```bash
conda env create -f enviroment.yml
```

Si el entorno ya existe y quieres actualizarlo:

```bash
conda env update -f enviroment.yml --prune
```

## 2. Activar el entorno

```bash
conda activate programacion-cientifica
```

Luego abre:

- `notebooks/lab1.ipynb`

Selecciona el kernel `Python (programacion-cientifica)` y ejecuta las celdas en orden.

## 5. Nota sobre carga de datos

El notebook intenta cargar el dataset desde Hugging Face (`heliosbrahma/mental_health_chatbot_dataset`).
Si falla por conectividad, usa el CSV local disponible en el proyecto (ruta esperada por el notebook).
