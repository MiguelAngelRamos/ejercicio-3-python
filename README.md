# Análisis exploratorio (EDA) — BancoNova S.A.

Notebook de análisis de datos con Python que reproduce, en 1–2 líneas por gráfico, los estadísticos y visualizaciones de un EDA clásico: dispersión por grupo, correlación y detección de outliers sobre la dotación de 20 empleados de BancoNova.

- `analisis_banconova.ipynb` — el análisis paso a paso.
- `banconova_empleados.csv` — dataset (20 filas, 6 columnas).
- `requirements.txt` — dependencias.

## Requisitos previos

- **Python 3.11+** (este proyecto se creó con Python 3.14). Compruébalo con:
  ```powershell
  python --version
  ```
- VS Code con la extensión de **Python** y **Jupyter** (recomendado), o Jupyter Notebook.

## 1 · Crear el entorno virtual

Un entorno virtual (`.venv`) aísla las dependencias de este proyecto del resto del sistema.

### Windows (PowerShell)

```powershell
# Desde la carpeta del proyecto: c:\Users\Miguel\Desktop\CLASE-ESTADISTICA
python -m venv .venv
```

### macOS / Linux

```bash
python3 -m venv .venv
```

## 2 · Activar el entorno

### Windows (PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

> Si PowerShell bloquea el script con un error de *ExecutionPolicy*, habilita los scripts para tu usuario una sola vez:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```

### Windows (CMD)

```cmd
.\.venv\Scripts\activate.bat
```

### macOS / Linux

```bash
source .venv/bin/activate
```

Cuando el entorno está activo, el prompt muestra `(.venv)` al inicio.

## 3 · Instalar las dependencias

Con el entorno activado:

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Esto instala lo necesario para el notebook:

| Librería | Para qué se usa |
|---|---|
| **pandas** | Cargar, limpiar, agrupar y resumir los datos. |
| **numpy** | Cálculo numérico de base (percentiles, vectores). |
| **matplotlib** | Motor de gráficos de bajo nivel. |
| **seaborn** | Gráficos estadísticos en una línea (histplot, boxplot, heatmap, regplot). |
| **scipy** | Asimetría (`skew`), curtosis y pruebas estadísticas. |
| **ipykernel / notebook** | Ejecutar el `.ipynb` en VS Code o Jupyter. |

### Opcional — EDA automática (sección 6)

La sección 6 usa `ydata-profiling` para generar un reporte HTML completo. No viene activada por defecto. Para usarla:

```powershell
pip install ydata-profiling
```

(o descomenta la línea `ydata-profiling` en `requirements.txt` antes de instalar).

## 4 · Ejecutar el notebook

### Opción A — VS Code (recomendado)

1. Abre la carpeta del proyecto en VS Code.
2. Abre `analisis_banconova.ipynb`.
3. Arriba a la derecha, en **Select Kernel**, elige el intérprete del entorno: `.venv` (Python 3.14).
4. Ejecuta las celdas con `Shift + Enter`.

### Opción B — Jupyter en el navegador

Con el entorno activado:

```powershell
jupyter notebook
```

Se abrirá el navegador; haz clic en `analisis_banconova.ipynb`.

## 5 · Desactivar el entorno

Cuando termines:

```powershell
deactivate
```

---

### Resumen rápido (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```
